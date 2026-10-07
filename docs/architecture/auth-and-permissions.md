# Auth and Permissions

Session creation starts in `src/app/api/auth/login/route.ts`, which validates the payload with `loginSchema` from `src/lib/validation/authSchemas.ts` and then calls `login()` in `src/services/authService.ts`. That service re-derives a PBKDF2 hash of the supplied password with `verifyPassword()` in `src/lib/auth/password.ts` and compares it to the stored one, creates a session token in `src/lib/auth/session.ts`, stores the hashed token through `src/repositories/sessionRepository.ts`, and returns the user payload for the cookie-setting response.

Session lookup happens in `src/services/authService.ts` inside `getActorFromRequest()`. It reads `appointment_session` from the request cookie, hashes the token, and loads the active session from `src/repositories/sessionRepository.ts`. If the session is missing, revoked, or expired, the request never reaches the handler body because `src/lib/auth/with-auth.ts` converts that into a 401 response.

Role checks are centralized in `src/lib/auth/permissions.ts` and enforced in the route guards:

- `src/lib/auth/with-role.ts` calls `requireRole()` before an admin route handler runs.
- `src/lib/auth/with-auth.ts` blocks anonymous requests before a protected handler runs.
- `src/app/api/admin/staff/route.ts`, `src/app/api/admin/working-hours/route.ts`, and `src/app/api/admin/time-off/route.ts` use `withRole(["ADMIN"], ...)`.

Ownership checks are not scattered through React components. Instead:

- `src/lib/data/appointmentScopes.ts` builds the Prisma `where` filters for admin, staff, and client views.
- `src/repositories/appointmentRepository.ts` uses those filters in `listAppointmentsForActor()` and `findScopedAppointmentById()`.
- `src/services/appointmentService.ts` performs its own explicit cancellation check, `ensureCancelable()` (lines 13-29), so ownership and the state transition are enforced before the update is written. Note that the cancel path loads the row with the **unscoped** `findAppointmentById()` (`src/repositories/appointmentRepository.ts:10-32`), not with the scope helpers. Only `listAppointmentsForActor()` actually applies a scope at runtime. `findScopedAppointmentById()` is reachable only through `getAppointment()`, and no route calls that.

Current role model:

- `ADMIN` can manage staff, working hours, and time off through the admin routes, sees every appointment (`buildAppointmentListWhere` returns `{}` at `src/lib/data/appointmentScopes.ts:9-11`), and can cancel any appointment.
- `CLIENT` can book (the only role allowed by `requireRole(actor, ["CLIENT"])` at `src/services/appointmentService.ts:42`) and can cancel their own appointments.
- `STAFF` sees the appointments on their own staff profile and can cancel those, but the booking endpoint rejects them.
- **Correction:** an earlier version said STAFF can view "their scoped calendars". In fact *any* authenticated user, whatever the role, can read *any* staff member's availability. `getStaffAvailability()` ignores its actor (`_actor` at `src/services/availabilityService.ts:108`), and the route only applies `withAuth`. The `buildStaffAvailabilityWhere()` helper (`src/lib/data/appointmentScopes.ts:28-41`) that looks as if it would scope this is never called.

No multi-tenancy is included. If the product later needs org boundaries, the changes would be:

- Add `tenantId` to `User`, `Session`, `StaffProfile`, `WorkingHoursRule`, `TimeOffBlock`, and `Appointment` in `prisma/schema.prisma`.
- Load `tenantId` in `src/services/authService.ts` and include it in the `RequestActor`.
- Add tenant filters to `src/lib/data/appointmentScopes.ts`.
- Update every repository query in `src/repositories/*.ts` to include `tenantId` alongside the ownership filter.
- Add tenant-aware tests for a cross-tenant leak.

## Login, line by line

`src/app/api/auth/login/route.ts:13-23` is wrapped by `apiRoute` rather than `withAuth`, which is correct because nobody has a session yet:

```ts
export const POST = apiRoute(async (request, _context) => {
  const body = loginSchema.parse(await readJsonBody(request));
  const result = await login(body);
```

`login()` in `src/services/authService.ts:20-53` runs these steps:

1. Line 21: `findUserByEmail(input.email)`. This includes `staffProfile` (`src/repositories/userRepository.ts:9-16`), so the response can carry `staffProfileId`.
2. Lines 23-25: if there is no user, it throws `UnauthorizedAppError("Invalid email or password")` straight away.
3. Lines 27-30: `verifyPassword()` runs. On a mismatch it throws the *same* message, so the response body does not reveal which half failed.
4. Lines 32-34: `createSessionToken()` makes 32 random bytes as hex (`src/lib/auth/session.ts:11-13`). `hashSessionToken()` is SHA-256 (`session.ts:15-17`). The expiry is `Date.now() + SESSION_TTL_MS`, which is 7 days (`session.ts:9`).
5. Lines 36-40: only the **hash** is stored, via `createSession()` (`src/repositories/sessionRepository.ts:8-16`).
6. Back in the route, line 21: the raw token is set as the `appointment_session` cookie using `getSessionCookieOptions()`, which is `httpOnly: true`, `sameSite: "lax"`, `secure` only in production, `path: "/"`, `maxAge: 604800` (`session.ts:19-27`).

Password storage (`src/lib/auth/password.ts`):

```ts
const ITERATIONS = 210_000;
const KEY_LENGTH = 32;
const DIGEST = "sha256";
```

`hashPassword()` (lines 12-16) stores `pbkdf2_<iterations>$<salt>$<hash>`. `verifyPassword()` (lines 18-27) parses the iteration count out of the stored string (line 24), so the cost can be raised later without breaking existing hashes, and compares with `crypto.timingSafeEqual` (line 26). The scratch run confirmed the format matches `/^pbkdf2_210000\$[0-9a-f]{32}\$[0-9a-f]{64}$/` and that a round trip verifies.

## Session resolution, line by line

`withAuth()` (`src/lib/auth/with-auth.ts:18-33`) wraps every protected handler:

```ts
      const actor = await getActorFromRequest(request);
      if (!actor) {
        throw new UnauthorizedAppError();
      }

      return await handler(request, context, actor);
```

`getActorFromRequest()` (`src/services/authService.ts:86-89`) reads the cookie, defaulting to `""`. `getActorFromSessionToken()` (lines 65-84) returns `null` for an empty token, hashes it otherwise, and calls `findActiveSessionByTokenHash()`. That query (`src/repositories/sessionRepository.ts:18-33`) has three conditions:

```ts
    where: {
      tokenHash,
      revokedAt: null,
      expiresAt: { gt: new Date() },
    },
```

So revocation and expiry are both enforced in the database query, not in application code. The resulting `RequestActor` (`src/types/domain.ts:10-17`) is built **fresh from the database on every request**. A role change therefore takes effect on the user's next request, with no re-login needed.

`withRole()` (`src/lib/auth/with-role.ts:18-30`) is `withAuth` plus `requireRole()`. Both wrappers have their own `try/catch` that calls `errorResponse()`, so a `ForbiddenAppError` thrown by `requireRole` becomes a 403 inside the inner catch (lines 26-28) and never reaches the outer one.

Logout (`src/app/api/auth/logout/route.ts:11-25`) revokes the server-side row with `updateMany` where `revokedAt: null` (`sessionRepository.ts:35-45`), then overwrites the cookie with `maxAge: 0`. Logout always answers `{ ok: true }`, even with no cookie, because `logout("")` returns `{ revoked: false }` (`authService.ts:56-58`) and the route ignores that result.

## Permission matrix (what the code enforces, not what the UI shows)

| Action | ADMIN | STAFF | CLIENT | Enforced at |
| --- | --- | --- | --- | --- |
| List appointments | all | own `staffProfileId` | own `clientId` | `src/lib/data/appointmentScopes.ts:8-19` |
| Book | 403 | 403 | allowed | `src/services/appointmentService.ts:42` |
| Cancel | any | own staff profile | own booking | `src/services/appointmentService.ts:22-28` |
| Read any staff availability | yes | yes | yes | no check (`availabilityService.ts:108`) |
| List all staff, including their **email** | yes | yes | yes | `withAuth` only; `staffRepository.ts:51-66` selects `email` |
| Create staff / working hours / time off | allowed | 403 | 403 | `withRole(["ADMIN"])` and again `requireRole` in the service (`availabilityService.ts:35`, `:78`, `:97`) |

The admin endpoints check the role twice, once in the route wrapper and once in the service, which is defence in depth. The booking endpoint checks it only in the service.

## Verified findings (auth and permissions)

1. **Account-existence timing oracle.** For an unknown email, `login()` throws at `src/services/authService.ts:23-25` without running PBKDF2. For a known email, it pays the PBKDF2 cost at line 27 (210,000 iterations, `password.ts:8`). *Verified:* the scratch run measured one `verifyPassword` at about 955 ms on this machine, which is a large and easily measured gap. *Fix shape:* verify against a dummy hash when the user is missing.
2. **Cancel endpoint is an existence and state oracle.** `cancelAppointment()` loads the row unscoped (`appointmentService.ts:100`), then `ensureCancelable()` checks in this order: missing gives 404 (line 15), `CANCELLED` gives 409 (line 19), not yours gives 403 (line 27). *Verified:* a verbatim copy of `ensureCancelable` in the scratch suite returns 403 for a foreign id and 404 for an unknown id, and throws `InvalidTransitionAppError` (409) for a stranger's cancelled appointment. *Fix shape:* load with `findScopedAppointmentById` and return 404 when nothing matches.
3. **Corrupt stored hash gives a 500 instead of 401.** `crypto.timingSafeEqual` throws `RangeError` when the buffers differ in length (`password.ts:26`), and `toErrorResponse` maps anything that is not an `AppError` to 500. *Verified:* the scratch test truncated a real hash by two hex characters and `verifyPassword` rejected with `RangeError`.
4. **Short passwords at login give a 500.** `loginSchema` requires `password.min(8)` (`src/lib/validation/authSchemas.ts:10`). A 7-character attempt throws a `ZodError`, which becomes a 500, not a 401 (see `request-lifecycle.md`). Not run: needs zod.
5. **CSRF posture relies on `SameSite=lax` alone.** `readJsonBody()` (`src/lib/http/request.ts:9-15`) calls `request.json()` without checking `Content-Type`, so a `text/plain` cross-site form post with a JSON-shaped body would parse. `SameSite=lax` keeps the cookie off cross-site POSTs in browsers that enforce it, so this is a defence-in-depth gap, not a demonstrated exploit. Read only.
6. **Session hygiene gaps.** Login neither revokes nor rotates the user's other sessions, and nothing deletes expired or revoked rows. `Session` grows forever (`schema.prisma:39-50`). Read only.
7. **Staff email exposure.** `GET /api/staff` returns `user.email` for every staff member to any logged-in client (`staffRepository.ts:54-61`). That may be intended for a private workspace, but it is a data-minimisation choice worth making deliberately.

## Exercise ladder

- **Junior. Goal:** explain why the database never sees the raw session token. **Check:** point to `src/services/authService.ts:33` and `:70`, and to `src/repositories/sessionRepository.ts:21`, where only `tokenHash` is used.
- **Junior. Goal:** predict the status for a CLIENT calling `POST /api/admin/time-off`. **Check:** 403 `FORBIDDEN`, from `with-role.ts:24`. `tests/auth-permissions.test.ts` asserts the same shape for an empty `withRole(["ADMIN"])` handler.
- **Mid. Goal:** close the timing oracle (finding 1) without changing the response body. **Check:** with the scratch suite's timing harness, an unknown-email login takes the same order of time as a wrong-password login.
- **Mid. Goal:** scope the availability endpoint by role, or decide explicitly not to. **Check:** either `getStaffAvailability` uses `buildStaffAvailabilityWhere`, or that unused helper is deleted and the "anyone may view" rule is written down here.
- **Senior. Goal:** make cancel return 404 for anything the actor cannot see, and make the update conditional on `status: "BOOKED"`. **Check:** the scratch `cancel.test.ts` expectations flip (foreign id gives 404), and a second concurrent cancel matches zero rows (needs a database: not run).
- **Senior. Goal:** add "log out everywhere" and expired-session cleanup. **Check:** `revokeSessionByTokenHash` gains a sibling that filters by `userId`, and a test proves that a second session for the same user is rejected after the call.
