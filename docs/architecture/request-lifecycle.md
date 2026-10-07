# Request Lifecycle

> Correction applied: earlier versions listed body parsing *before* `withAuth`. The guard wraps the handler (`withAuth(async (request, context, actor) => { ... })`), so the session is resolved first and an anonymous request is rejected before its body is read. The traces below use the real order. A second correction concerns the status returned for schema failures: it is 500, not 400 (see "What status codes actually come back").

Request: client books an appointment
1. `src/components/BookingDashboard.tsx` - the user clicks the booking button after selecting a slot.
2. `src/hooks/useAppointments.ts` - `useBookAppointmentMutation()` posts the slot to `/api/appointments`.
3. `src/lib/auth/with-auth.ts` - the session cookie is resolved into a `RequestActor`, and anonymous users are rejected with 401.
4. `src/lib/http/request.ts` - `readJsonBody()` parses the JSON payload (invalid JSON gives 400 `VALIDATION_ERROR`).
5. `src/app/api/appointments/route.ts` - `POST` parses the body with `bookAppointmentSchema`.
6. `src/services/appointmentService.ts` - `bookAppointment()` checks role, future time, and slot availability.
7. `src/lib/availability/schedule.ts` - `isSlotOpen()` checks working hours plus time-off and booked windows.
8. `src/repositories/appointmentRepository.ts` - `findConflictingAppointment()` and `createAppointment()` issue the Prisma queries.
9. Returns `201` with `{ appointment }`.

Request: client cancels their own appointment
1. `src/components/AppointmentList.tsx` - the user clicks the cancel button on a booked item.
2. `src/hooks/useAppointments.ts` - `useCancelAppointmentMutation()` posts to `/api/appointments/:id/cancel`.
3. `src/lib/auth/with-auth.ts` - the session is checked before any update logic runs.
4. `src/lib/http/request.ts` - `readJsonBody()` parses the JSON payload.
5. `src/app/api/appointments/[appointmentId]/cancel/route.ts` - `POST` validates the cancellation payload.
6. `src/services/appointmentService.ts` - `cancelAppointment()` loads the appointment (unscoped) and checks ownership plus the transition.
7. `src/repositories/appointmentRepository.ts` - `findAppointmentById()` and `cancelAppointment()` perform the read/update.
8. Returns `200` with `{ appointment }`.

Request: admin creates a staff member
1. `src/components/BookingDashboard.tsx` - the admin submits the staff form.
2. `src/hooks/useStaff.ts` - `useCreateStaffMutation()` posts to `/api/admin/staff`.
3. `src/lib/auth/with-role.ts` - the request is rejected here if the actor is not `ADMIN`.
4. `src/lib/http/request.ts` - `readJsonBody()` parses the JSON payload.
5. `src/app/api/admin/staff/route.ts` - `POST` parses with `createStaffMemberSchema` and hashes the password with `hashPassword()` before calling the service.
6. `src/services/availabilityService.ts` - `createStaffMember()` creates the user and staff profile.
7. `src/repositories/userRepository.ts` and `src/repositories/staffRepository.ts` - the database rows are created.
8. Returns `201` with `{ staff }`.

Request: unauthorized role hits an admin route
1. `src/hooks/useStaff.ts` - a client or staff user still posts to `/api/admin/staff` if they try the UI or call the endpoint directly.
2. `src/app/api/admin/staff/route.ts` - the handler is wrapped by `withRole(["ADMIN"], ...)`.
3. `src/lib/auth/with-role.ts` - `requireRole()` throws `ForbiddenAppError`.
4. `src/lib/http.ts` - `errorResponse()` maps the thrown error into JSON.
5. Returns `403` with `{ error: { code: "FORBIDDEN", message: ... } }`.

Request: invalid working-hours payload
1. `src/components/AdminAvailabilityForms.tsx` - an admin enters a broken schedule range.
2. `src/hooks/useStaff.ts` - `useCreateWorkingHoursMutation()` posts to `/api/admin/working-hours`.
3. `src/lib/auth/with-role.ts` - the admin role is checked first.
4. `src/lib/http/request.ts` - `readJsonBody()` parses the JSON payload.
5. `src/app/api/admin/working-hours/route.ts:13` - the body is parsed with `createWorkingHoursRuleSchema.parse(...)`.
6. `src/lib/validation/appointmentSchemas.ts:35-38` - the `refine()` rule rejects `endMinute <= startMinute`, and `.parse` **throws a `ZodError`**.
7. `src/lib/auth/with-role.ts:26-28` catches it and calls `errorResponse()`, which calls `toErrorResponse()` (`src/lib/errors.ts:54-66`). `ZodError` is not an `AppError`, so the fallback branch runs.
8. **Returns `500` with `{ error: { code: "INTERNAL_SERVER_ERROR", message: "Unexpected server error" } }`.** (An earlier version of this doc said 400 `VALIDATION_ERROR`; that was wrong.) The refine message "Working hours must end after they start" never reaches the client.

## Request: any user loads a staff calendar

1. `src/components/BookingDashboard.tsx:42-48` - `from` is memoised to "now" and `to` to now + 7 days, then passed to `useAvailabilityQuery`.
2. `src/hooks/useAvailability.ts:14-21` - the query key is `["availability", staffProfileId, from, to]`, and the query is disabled until all three are non-empty.
3. `src/lib/auth/with-auth.ts:23-26` - the actor is resolved, or the request gets a 401.
4. `src/app/api/staff/[staffProfileId]/availability/route.ts:12-16` - `availabilityQuerySchema.parse` reads the path param plus the `from`/`to` query string. A missing `from` arrives as `null` and fails the parse, so it is a 500 (see below).
5. `src/services/availabilityService.ts:115-122` - four reads: the staff profile, the active working-hours rules (`availabilityRepository.ts:20-31` filters `active: true`), time-off overlapping the window (`:44-53`), and BOOKED appointments overlapping the window (`appointmentRepository.ts:182-210`).
6. `src/services/availabilityService.ts:124-137` - time-off and appointments are merged into one `blockedWindows` list and handed to `buildAvailabilitySlots`.
7. `src/lib/availability/schedule.ts:94-120` - steps from `from` in `slotMinutes` increments and drops a trailing partial slot (lines 104-106).
8. `src/services/availabilityService.ts:140-145` - dates become ISO strings and `reason: null` becomes `undefined`, so the key is omitted from JSON.
9. Returns `200` with `{ slots }`.

## Request: login and logout

1. `src/components/LoginForm.tsx:27` - `login.mutateAsync({ email, password })`.
2. `src/app/api/auth/login/route.ts:13` - `apiRoute` (no session needed). `loginSchema.parse` runs at line 14.
3. `src/services/authService.ts:20-53` - user lookup, PBKDF2 verify, then a session row stored by hash.
4. `src/app/api/auth/login/route.ts:21` - the cookie is set. The body carries `{ user }` and never the token.
5. Logout: `src/app/api/auth/logout/route.ts:12-22` - reads the cookie, revokes the row, then clears the cookie with `maxAge: 0`.

## What status codes actually come back

The only translation from exception to HTTP status is `toErrorResponse()` (`src/lib/errors.ts:54-66`):

```ts
export function toErrorResponse(error: unknown) {
  if (error instanceof AppError) {
    return {
      status: error.status,
      body: { error: { code: error.code, message: error.message } },
    };
  }

  return {
    status: 500,
    body: { error: { code: "INTERNAL_SERVER_ERROR", message: "Unexpected server error" } },
  };
}
```

| Failure | Thrown where | Status |
| --- | --- | --- |
| No or expired session | `with-auth.ts:25` | 401 `UNAUTHORIZED` |
| Wrong role on an admin route | `with-role.ts:24` and `permissions.ts:15` | 403 `FORBIDDEN` |
| STAFF or ADMIN tries to book | `appointmentService.ts:42` | 403 `FORBIDDEN` |
| Body is not JSON | `request.ts:13` | 400 `VALIDATION_ERROR` |
| Body is JSON but fails a Zod schema | any `*.parse(...)` in a route | **500 `INTERNAL_SERVER_ERROR`** |
| Start time in the past | `appointmentService.ts:57` | 400 `VALIDATION_ERROR` |
| Slot outside hours, in time-off, or overlapping | `appointmentService.ts:62` | 409 `CONFLICT` |
| Race lost to the exclusion constraint | `appointmentService.ts:86` | 409 `CONFLICT` (if the DB message matches) |
| Cancel a cancelled appointment | `appointmentService.ts:19` | 409 `INVALID_TRANSITION` |
| Cancel someone else's appointment | `appointmentService.ts:27` | 403 `FORBIDDEN` |
| Unknown staff id or appointment id | `NotFoundAppError` sites | 404 `NOT_FOUND` |
| Duplicate staff email | `availabilityService.ts:38`, `:52` | 409 `CONFLICT` |
| Truncated stored password hash | `password.ts:26` (`RangeError`) | 500 |

*Verification:* the `AppError` rows and the "non-`AppError` gives 500" row were run in the scratch suite (`auth.test.ts`, 13 tests). That `ZodError` is not an `AppError` was established by reading: `src/lib/errors.ts` has no Zod import, and no route catches `ZodError`. Running it needs zod: not run.

**Fix shape:** add a `ZodError` branch to `toErrorResponse` that returns `400 VALIDATION_ERROR` with the issues, or switch the routes to `safeParse` and throw `ValidationAppError`.

## Next.js 15 note (not run: needs deps)

`package.json:16` pins `next` to `^15.1.6`. In Next 15, route-handler `params` is delivered as a Promise. These routes read it synchronously: `context.params.appointmentId` at `src/app/api/appointments/[appointmentId]/cancel/route.ts:14` and `context.params.staffProfileId` at `src/app/api/staff/[staffProfileId]/availability/route.ts:13`. The guard types declare `context: { params: TContext }` (`with-auth.ts:14`). Next 15 documents synchronous access as a deprecated compatibility path, so this is a forward-compatibility risk to check when upgrading. It was not reproduced here.

## Debugging scenarios

- **Symptom:** an admin's working-hours form "fails with a server error" and shows no field message. **Where to look:** the network tab shows a 500 from `/api/admin/working-hours`. **Cause:** the refine at `appointmentSchemas.ts:35-38` threw a `ZodError`, which `errors.ts:62-65` maps to 500. Usually the form's default end minute was edited to sit below its start.
- **Symptom:** every slot is grey right after `prisma db seed`. **Where to look:** `prisma/seed.ts` creates no `WorkingHoursRule`, so `listWorkingHoursRules` returns `[]` and `isWithinWorkingHours` returns `false` for every slot (`schedule.ts:74-80`). **Cause:** missing data, not a bug. Add a rule as admin.
- **Symptom:** clicking the very first open slot returns 400 "Appointments must be booked in the future". **Where to look:** `BookingDashboard.tsx:42` (`from` is "now", memoised once). **Cause:** the first slot's `startsAt` is the moment the page loaded, which is already past when you click (`appointmentService.ts:56-58`).
- **Symptom:** a booking at 23:30 is accepted for a 9-to-5 staff member. **Where to look:** `schedule.ts:72` and `:79`. **Cause:** the end time wraps to minute 0 at midnight (verified in the scratch suite).
- **Symptom:** the calendar request hangs for seconds. **Where to look:** the query string. **Cause:** a wide `from`/`to` range. `availabilityQuerySchema` (`appointmentSchemas.ts:17-21`) has no upper bound, and each slot builds three `Intl.DateTimeFormat` objects. The scratch run took about 1 s for 7 days and about 32 s for one year.
