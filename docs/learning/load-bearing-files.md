# Load-Bearing Files

## `src/services/appointmentService.ts`
What it does: owns booking, cancellation, and the state-transition rules.
What calls it: `src/app/api/appointments/route.ts` and `src/app/api/appointments/[appointmentId]/cancel/route.ts`.
What it calls: `src/repositories/appointmentRepository.ts`, `src/repositories/staffRepository.ts`, and `src/services/availabilityService.ts`.
What would break if it were wrong: double-booking, invalid cancellations, and hidden permission leaks would all become possible.
What a junior engineer would likely miswrite here: booking directly after the first availability check without a second conflict guard.

## `src/services/availabilityService.ts`
What it does: owns staff creation, working-hours setup, time-off blocks, and derived availability.
What calls it: `src/app/api/admin/staff/route.ts`, `src/app/api/admin/working-hours/route.ts`, `src/app/api/admin/time-off/route.ts`, `src/app/api/staff/[staffProfileId]/availability/route.ts`, `src/app/api/staff/route.ts` (`listStaff()`), and `src/services/appointmentService.ts:10` (`canBookSlot()` during booking).
What it calls: `src/repositories/userRepository.ts`, `src/repositories/staffRepository.ts`, `src/repositories/availabilityRepository.ts`, and `src/lib/availability/schedule.ts`.
What would break if it were wrong: the calendar could show open slots that cannot actually be booked or could expose a staff profile that does not exist.
What a junior engineer would likely miswrite here: generating availability from the UI rather than from working hours plus blocked windows.

## `src/lib/auth/with-auth.ts`
What it does: resolves the current actor and rejects anonymous requests.
What calls it: protected route handlers under `src/app/api/*`.
What it calls: `src/services/authService.ts` and `src/lib/http.ts`.
What would break if it were wrong: protected API endpoints would become callable without a valid session.
What a junior engineer would likely miswrite here: returning `null` and letting the handler decide later instead of failing immediately.

## `src/lib/auth/with-role.ts`
What it does: enforces role-based access for admin routes.
What calls it: admin API route handlers.
What it calls: `src/lib/auth/permissions.ts`, `src/lib/auth/with-auth.ts`, and `src/lib/http.ts`.
What would break if it were wrong: a client or staff user could create staff profiles, working hours, or time-off blocks.
What a junior engineer would likely miswrite here: checking role in the UI and forgetting the API.

## `src/lib/data/appointmentScopes.ts`
What it does: builds owner-aware Prisma filters for appointment queries.
What calls it: `src/repositories/appointmentRepository.ts` (import at line 7) and `tests/data-isolation.test.ts`. The file's own header comment (line 2) also names `appointmentService`, but that service does not import it.
What it calls: nothing (one `import type`, erased at runtime).
What would break if it were wrong: one bad query path could return another user’s appointment list.
What a junior engineer would likely miswrite here: putting the owner filter inline in a single repository method and forgetting another method.

## `src/repositories/appointmentRepository.ts`
What it does: performs the actual appointment reads and writes.
What calls it: `src/services/appointmentService.ts` and `src/services/availabilityService.ts:17` (`listAppointmentsInWindow()` feeds both the calendar and `canBookSlot`). An earlier version listed only the appointment service.
What it calls: `src/lib/db.ts` and `src/lib/data/appointmentScopes.ts`.
What would break if it were wrong: secrets could leak in includes, and overlap detection could miss conflicting bookings.
What a junior engineer would likely miswrite here: using `findMany()` with no overlap predicate or selecting entire related user records.

## `src/lib/availability/schedule.ts`
What it does: calculates open and blocked slots from rules and ranges.
What calls it: `src/services/availabilityService.ts` and `src/services/appointmentService.ts`.
What it calls: nothing.
What would break if it were wrong: the UI would show a calendar that disagrees with what the booking service accepts.
What a junior engineer would likely miswrite here: hard-coding a time grid in the component instead of deriving it from the staff’s rules.

## `src/app/api/admin/staff/route.ts`
What it does: exposes the admin-only staff creation endpoint.
What calls it: `src/hooks/useStaff.ts` and `src/components/BookingDashboard.tsx`.
What it calls: `src/lib/auth/with-role.ts`, `src/lib/validation/appointmentSchemas.ts`, and `src/services/availabilityService.ts`.
What would break if it were wrong: the application would create staff records without permission checks or validation.
What a junior engineer would likely miswrite here: creating the user row in the route instead of delegating to the service.

## `src/lib/errors.ts`
What it does: defines `AppError` and its six subclasses, and `toErrorResponse()`, the **only** exception-to-HTTP mapping in the app (lines 54-66).
What calls it: every service, `src/lib/http.ts`, `src/lib/http/request.ts`, `src/lib/auth/with-auth.ts`, `src/lib/auth/permissions.ts`, and one Vitest test directly (`tests/appointment-transition.test.ts:2`).
What it calls: nothing.
What would break if it were wrong: every error response. As written, it already turns every `ZodError` into a 500 (run in the scratch suite for the non-`AppError` branch).
What a junior engineer would likely miswrite here: throwing a plain `Error` from a service and expecting a 4xx.

## `src/services/authService.ts`
What it does: `login()` (lines 20-53), `logout()` (55-63), `getActorFromSessionToken()` (65-84), `getActorFromRequest()` (86-89).
What calls it: the login and logout routes, and `src/lib/auth/with-auth.ts:9`.
What it calls: `src/repositories/userRepository.ts`, `src/repositories/sessionRepository.ts`, `src/lib/auth/session.ts`, `src/lib/auth/password.ts`.
What would break if it were wrong: every protected route, because `withAuth` trusts whatever actor this returns.
What a junior engineer would likely miswrite here: building `RequestActor` from the cookie or the client instead of re-reading the user row. This code re-reads it on every request (lines 76-83).
Verified gap: unknown emails skip PBKDF2 (lines 23-25), which creates a timing oracle (about 955 ms per verify in the scratch run).

## `prisma/migrations/0001_initial/migration.sql`
What it does: creates the six tables, enums, indexes and foreign keys, and, uniquely, the GiST exclusion constraint (lines 98-104).
What calls it: `prisma migrate` (not run here).
What it calls: the PostgreSQL extension `btree_gist` (line 6).
What would break if it were wrong: concurrent double-booking would become possible. The app's two pre-checks (`appointmentService.ts:60`, `:65`) are not atomic with the insert.
What a junior engineer would likely miswrite here: regenerating migrations from `schema.prisma` and silently losing the constraint, which has no schema representation.

## Dead or unreachable exports (counted with `grep -rlw`)

These 12 exported symbols appear in no file other than the one that defines them: `buildAppointmentAccessWhere`, `buildStaffAvailabilityWhere` (`appointmentScopes.ts`), `isActorOwner` (`permissions.ts`), `listUsersByRole`, `findUserById` (`userRepository.ts`), `findStaffProfileByUserId` (`staffRepository.ts`), `assertAuthenticatedActor` (`authService.ts`), `getSlotWindowLabel` (`schedule.ts`), `listAppointmentsQuerySchema` (`appointmentSchemas.ts`), `createUserSchema`, `loginResponseSchema` (`authSchemas.ts`), and `getAppointment` (`appointmentService.ts`). Because `getAppointment` is unreachable, `findScopedAppointmentById` is only reached by a mock in `tests/appointment-transition.test.ts:15`. They are not harmful, but a reader can mistake them for live security controls. `buildStaffAvailabilityWhere` in particular looks like an availability permission check and is not one.
