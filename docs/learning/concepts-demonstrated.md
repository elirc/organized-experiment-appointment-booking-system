# Concepts Demonstrated

## Service layer
Where to look: `src/services/appointmentService.ts` - `bookAppointment()` and `cancelAppointment()` own booking rules and state changes.
Also see: `src/services/availabilityService.ts` for staff setup and derived availability.
Risk if wrong: route handlers or components start duplicating product rules and drift apart.

## Repository pattern
Where to look: `src/repositories/appointmentRepository.ts` - the Prisma read/write methods own database access.
Also see: `src/repositories/userRepository.ts` and `src/repositories/sessionRepository.ts` for auth persistence.
Risk if wrong: data access becomes scattered and hard to audit for leaks.

## Zod validation boundary
Where to look: `src/lib/validation/appointmentSchemas.ts` - `createWorkingHoursRuleSchema` and the booking/cancel schemas validate request shape before services run.
Also see: `src/app/api/admin/time-off/route.ts` for an inline validation example.
Risk if wrong: bad input reaches the service layer and creates partial or invalid records.

## Auth/session flow
Where to look: `src/services/authService.ts` - `login()` and `getActorFromRequest()` create and resolve sessions.
Also see: `src/lib/auth/session.ts` for token hashing and cookie policy.
Risk if wrong: anonymous requests can be treated as authenticated or expired sessions can keep working.

## Role-based access control
Where to look: `src/lib/auth/with-role.ts` - the `requireRole()` call rejects non-admin actors before admin handlers run.
Also see: `src/lib/auth/permissions.ts` for the reusable role checks.
Risk if wrong: clients or staff can mutate admin-only data.

## State transition validation
Where to look: `src/services/appointmentService.ts` - `cancelAppointment()` prevents cancelling a cancelled appointment.
Also see: `src/lib/errors.ts` - `InvalidTransitionAppError` maps that invalid state into a 409 response.
Risk if wrong: the system accepts impossible states and downstream UI logic becomes unreliable.

## Availability calendar derivation
Where to look: `src/lib/availability/schedule.ts` - `isSlotOpen()` and `buildAvailabilitySlots()` calculate calendar slots from rules and blocked windows.
Also see: `src/services/availabilityService.ts` for the orchestration that feeds the helper.
Risk if wrong: the calendar UI lies about what can actually be booked.

## Data scoping / ownership filters
Where to look: `src/lib/data/appointmentScopes.ts` - `buildAppointmentListWhere()` keeps appointment list queries owner-aware. (`buildAppointmentAccessWhere()` and `buildStaffAvailabilityWhere()` are defined there too, but nothing calls them; `grep -rlw` finds only the defining file.)
Also see: `src/repositories/appointmentRepository.ts` for the actual Prisma reads. `listAppointmentsForActor()` (lines 61-84) and `findScopedAppointmentById()` (lines 34-59) apply the filter. `findAppointmentById()` (lines 10-32), which the cancel flow uses, does not.
Risk if wrong: one user can read another user’s appointments.

## Multi-tenancy
Where to look: not implemented in this codebase.
Also see: `docs/architecture/auth-and-permissions.md` for the exact files that would need `tenantId` changes.
Risk if wrong: adding tenancy later without centralizing the scope would cause a widespread data leak.

## Audit logging
Where to look: not implemented in this codebase.
Also see: `src/services/appointmentService.ts` and `src/services/availabilityService.ts` would be the natural insertion points for a future activity log.
Risk if wrong: admin and booking changes become hard to investigate after the fact.

## Background jobs
Where to look: not implemented in this codebase.
Also see: `src/services/appointmentService.ts` for the synchronous workflow that would be the first candidate for async follow-up work later.
Risk if wrong: the app would promise reminders or sync jobs without an actual queue boundary.

---

# Concepts in the code: snippets and exercise ladders

Each concept below quotes the real code (copied exactly) and ends with a Goal + **Check** ladder. "Run" means the check was executed in the scratch `node:test` suite described in `testing-rationale.md`. "Not run: needs deps" means the code imports zod, Prisma, Next or Vitest, none of which are installed in this checkout.

## 1. Typed application errors as an HTTP contract

`src/lib/errors.ts:6-16`:

```ts
export class AppError extends Error {
  readonly status: number;
  readonly code: string;

  constructor(message: string, status: number, code: string) {
    super(message);
    this.name = new.target.name;
    this.status = status;
    this.code = code;
  }
}
```

`new.target.name` gives each subclass its own `name` (`"ForbiddenAppError"` and so on) without repeating it in every constructor. Six subclasses carry fixed statuses: Validation 400, Unauthorized 401, Forbidden 403, NotFound 404, Conflict 409, InvalidTransition 409 (lines 18-52). Services throw them, and three wrappers convert them: `withAuth`, `withRole` and `apiRoute`, all through `errorResponse()` in `src/lib/http.ts:13-16`.

The weakness is everything that is *not* an `AppError`, `ZodError` included, which collapses to 500 (`errors.ts:62-65`).

- **Junior. Goal:** list the HTTP status of every `AppError` subclass. **Check:** run. `auth.test.ts` asserts 400, 404 and `INVALID_TRANSITION`, and `new ForbiddenAppError().name === "ForbiddenAppError"`.
- **Mid. Goal:** make Zod failures return 400. **Check:** run. A `ZodError`-like `Error` currently maps to 500 (the scratch test "any non-AppError ... maps to 500"); after the fix, the real `ZodError` path should map to 400. Not run: needs zod.
- **Senior. Goal:** decide whether `InvalidTransitionAppError` and `ConflictAppError` should share 409 when their codes differ. **Check:** the client only branches on `status` in `BookingDashboard.tsx:52` (for 401), so the codes are informational today. Write down the rule.

## 2. Pure domain logic kept free of I/O

`src/lib/availability/schedule.ts` header, lines 1-4:

```ts
// Time-slot evaluation for staff calendars and booking checks.
// What calls this file: availabilityService and appointmentService.
// What it calls: nothing; it stays pure so the rules are easy to test.
```

That promise holds: the file has no imports. (The header says "appointmentService" calls it, but the call actually goes through `availabilityService.canBookSlot`; `appointmentService.ts` does not import `schedule.ts`.) Because the file is pure, it was copied unchanged into the scratch folder and given 14 tests without a database, including the midnight bug in `docs/learning/flow-traces.md`, Deep trace B.

- **Junior. Goal:** predict how many 30-minute slots a 50-minute window produces. **Check:** run. One, because the trailing partial slot is dropped at lines 104-106.
- **Mid. Goal:** fix the midnight wrap. **Check:** run. In the scratch suite the two `BUG:` tests should flip to `false`, and the full-Monday test should report 16 open slots. One approach: compare `slot.endsAt - slot.startsAt` against `rule.endMinute - localStart`, rather than reading the end's minute-of-day.
- **Senior. Goal:** remove the per-call `Intl.DateTimeFormat` construction (`schedule.ts:28-38`). **Check:** run. The one-year timing test in `schedule.test.ts`, about 32 s before the fix, drops by an order of magnitude after the formatter is cached per timezone. Results stay identical.

## 3. Owner scoping as data, not as `if` statements

`src/lib/data/appointmentScopes.ts:8-19`:

```ts
export function buildAppointmentListWhere(actor: RequestActor) {
  if (actor.role === "ADMIN") {
    return {};
  }

  if (actor.role === "STAFF") {
    // SENIOR NOTE: if staffProfileId is missing, this query must not broaden access; keep it impossible to match.
    return { staffProfileId: actor.staffProfileId ?? "__missing_staff_profile__" };
  }

  return { clientId: actor.userId };
}
```

The sentinel string matters. `{ staffProfileId: undefined }` in Prisma means "no filter on this field", which would turn a profile-less staff user into an admin-equivalent reader. The sentinel fails closed.

- **Junior. Goal:** state what each role's filter is. **Check:** run. The scratch scope tests assert `{}`, `{ staffProfileId: "sp_1" }` and `{ clientId: "u_client" }`.
- **Mid. Goal:** prove the fail-closed branch. **Check:** run. The test "staff with no profile gets an impossible-to-match sentinel, never {}" passes.
- **Senior. Goal:** route the cancel flow through a scoped lookup. **Check:** `cancelAppointment` calls `findScopedAppointmentById(actor, id)` and returns 404 for no match. The unused `buildAppointmentAccessWhere` either gets used or deleted.

## 4. Session tokens: store the hash, send the secret

`src/lib/auth/session.ts:11-17`:

```ts
export function createSessionToken() {
  return crypto.randomBytes(32).toString("hex");
}

export function hashSessionToken(token: string) {
  return crypto.createHash("sha256").update(token).digest("hex");
}
```

A leaked `Session` table holds no usable cookies. SHA-256 without salt is fine here because the input is 256 bits of randomness, not a guessable password.

- **Junior. Goal:** say why the session token uses plain SHA-256 but the password uses PBKDF2. **Check:** the session input is 32 random bytes (run: matches `/^[0-9a-f]{64}$/`), while passwords are low-entropy and need a slow hash.
- **Mid. Goal:** confirm the cookie policy. **Check:** run. `httpOnly: true`, `sameSite: "lax"`, `maxAge: 604800`.

## 5. Database-enforced invariants

The overlap rule lives in three places: the pure `overlaps()` (`schedule.ts:61-63`), the Prisma predicate (`appointmentRepository.ts:97-98`) and the SQL exclusion constraint (`migration.sql:98-104`). All three use half-open intervals. Only the third is atomic. See `docs/architecture/domain-model.md`.

- **Mid. Goal:** prove the half-open semantics in the pure layer. **Check:** run. 09:00-09:30 does not overlap a 09:30-10:00 block, but 09:15-09:45 does.
- **Senior. Goal:** demonstrate the race. **Check:** fire two concurrent `POST /api/appointments` for the same slot against a real PostgreSQL instance. Exactly one 201 and one 409 should come back. Not run: needs a database.

## 6. Server-state UI with React Query

`src/hooks/useAppointments.ts:26-29`:

```ts
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: ["appointments"] });
      await queryClient.invalidateQueries({ queryKey: ["availability"] });
    },
```

Booking invalidates both the list and every availability query (prefix match on `["availability"]`), so the slot greys out after a refetch rather than through hand-edited local state. `AppProviders` (`src/components/AppProviders.tsx:12-22`) creates the `QueryClient` once with `useState(() => ...)` and sets `staleTime: 30s` and `refetchOnWindowFocus: false`.

- **Junior. Goal:** explain why `QueryClient` sits inside `useState`. **Check:** a `new QueryClient()` in the render body would discard the cache on every render.
- **Mid. Goal:** surface booking errors. **Check:** `BookingDashboard.tsx:138-141` gains error handling, and a 409 shows its message. Not run: needs a browser and deps.

## 7. Timezones

Working hours are stored as local minutes in the staff member's `timezone` (`schema.prisma:56`, `:70-71`). `getZonedParts` converts each absolute instant into that zone with `Intl.DateTimeFormat`. The calendar renders in the staff zone too (`AvailabilityCalendar.tsx:19-23`, `timeZone` passed from `BookingDashboard.tsx:113`). The admin time-off form is the exception: it converts in the *browser* zone (`AdminAvailabilityForms.tsx:72-73`).

- **Junior. Goal:** say what local time `2026-04-13T16:00:00Z` is in Los Angeles. **Check:** run. 09:00 (PDT); `getSlotWindowLabel` returns `"2026-04-13 09:00 - 09:30"`.
- **Mid. Goal:** explain why `2026-04-14T02:00Z` is closed for a Monday 9-17 rule in Los Angeles. **Check:** run. It is still Monday locally, but 19:00.
