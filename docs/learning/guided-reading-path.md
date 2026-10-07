# Guided Reading Path

> **Expansion cap.** This guide set was expanded to about 3x its original length overall (the thinnest docs grew 5-7x), not 5-7x across the board. The codebase is 50 `src/` files plus 4 single-test Vitest files, about 2,900 lines in total, and more material would repeat itself. Every line reference was checked by reading the file. Checks marked "run" were executed with `node --experimental-strip-types --test` against verbatim scratch copies of the dependency-free files (31 tests, 31 pass). Checks marked "not run: needs deps" depend on zod, Prisma, Next or Vitest, which are not installed here.

## Step 1 — `prisma/schema.prisma`
**Why read this:** This is the canonical domain model.
**What to look for:** The `Role` and `AppointmentStatus` enums, plus the `StaffProfile` and `Appointment` relations.
**What to trace:** `src/repositories/*.ts` reads from this schema, and `src/services/*` uses the generated model shapes.
**What a junior would likely miss:** The model can look simple while still requiring a separate database-level overlap constraint.

## Step 2 — `prisma/migrations/0001_initial/migration.sql`
**Why read this:** It shows the real database guarantee behind double-booking prevention.
**What to look for:** The exclusion constraint on `Appointment`.
**What to trace:** `src/services/appointmentService.ts` checks conflicts first, but PostgreSQL is the last line of defense.
**What a junior would likely miss:** App-level conflict checks are not enough under concurrency.

## Step 3 — `src/lib/auth/session.ts`
**Why read this:** This defines the session token contract.
**What to look for:** Cookie name, TTL, token generation, and hashing.
**What to trace:** `src/app/api/auth/login/route.ts` sets the cookie, and `src/services/authService.ts` reads it.
**What a junior would likely miss:** Never store or compare the raw token in the database.

## Step 4 — `src/services/authService.ts`
**Why read this:** This is the session and login workflow.
**What to look for:** `login()`, `logout()`, and `getActorFromRequest()`.
**What to trace:** `src/lib/auth/with-auth.ts` calls into this file before any protected handler runs.
**What a junior would likely miss:** Auth is a server concern, not a UI concern.

## Step 5 — `src/lib/auth/with-auth.ts`
**Why read this:** This is the reusable authentication guard.
**What to look for:** How it converts missing sessions into a 401 response.
**What to trace:** It wraps `src/app/api/me/route.ts`, `src/app/api/appointments/route.ts`, and `src/app/api/staff/route.ts`.
**What a junior would likely miss:** Every protected route should use the same guard shape.

## Step 6 — `src/lib/auth/with-role.ts`
**Why read this:** This is where admin-only access is enforced.
**What to look for:** The call to `requireRole()`.
**What to trace:** `src/app/api/admin/staff/route.ts`, `src/app/api/admin/working-hours/route.ts`, and `src/app/api/admin/time-off/route.ts`.
**What a junior would likely miss:** UI role checks are not security.

## Step 7 — `src/lib/validation/appointmentSchemas.ts`
**Why read this:** It is the request-shape boundary.
**What to look for:** The `refine()` for working-hours and the datetime validation.
**What to trace:** `src/app/api/admin/working-hours/route.ts`, `src/app/api/admin/time-off/route.ts`, and `src/app/api/appointments/route.ts`.
**What a junior would likely miss:** Invalid input should be rejected before it reaches a repository.

## Step 8 — `src/lib/data/appointmentScopes.ts`
**Why read this:** It centralizes owner scoping for appointment reads.
**What to look for:** `buildAppointmentListWhere()` and `buildAppointmentAccessWhere()`.
**What to trace:** `src/repositories/appointmentRepository.ts` uses `buildAppointmentListWhere()` in `listAppointmentsForActor()` (line 63) and `findScopedAppointmentById()` (line 38). *Correction:* earlier text said "in every read path", which is false. `findAppointmentById()` (lines 10-32) is unscoped and is what the cancel flow uses (`appointmentService.ts:100`). `findConflictingAppointment()` and `listAppointmentsInWindow()` are unscoped by design, because they must see every booking. `buildAppointmentAccessWhere()` is never called.
**What a junior would likely miss:** Forgetting a scope filter on one repository method causes a leak. Here the unscoped cancel load is the live example, mitigated (not prevented) by `ensureCancelable()`.

## Step 9 — `src/repositories/appointmentRepository.ts`
**Why read this:** This is the actual data-access boundary for bookings.
**What to look for:** The overlap query and the narrow `select` shapes.
**What to trace:** `src/services/appointmentService.ts` calls into these methods for reads and writes.
**What a junior would likely miss:** Eager-loading too much can leak secrets like password hashes.

## Step 10 — `src/lib/availability/schedule.ts`
**Why read this:** This is the slot-calculation engine.
**What to look for:** `isSlotOpen()` and `buildAvailabilitySlots()`.
**What to trace:** `src/services/availabilityService.ts` and `src/services/appointmentService.ts`.
**What a junior would likely miss:** Availability is derived from rules and blocked windows, not stored as a guessed list.

## Step 11 — `src/services/availabilityService.ts`
**Why read this:** This owns staff setup and calendar shape.
**What to look for:** `createStaffMember()`, `createWorkingHours()`, `createTimeOff()`, and `getStaffAvailability()`.
**What to trace:** Admin route handlers call these methods, and the booking flow reads their outputs.
**What a junior would likely miss:** Calendar rules and calendar rendering are not the same thing.

## Step 12 — `src/services/appointmentService.ts`
**Why read this:** This owns the booking state machine.
**What to look for:** The validation, conflict check, and cancellation guard.
**What to trace:** `src/app/api/appointments/route.ts` and `src/app/api/appointments/[appointmentId]/cancel/route.ts`.
**What a junior would likely miss:** A transition check must happen before the update write, not just after.

## Step 13 — `src/app/api/appointments/route.ts`
**Why read this:** It shows the thin route-handler pattern.
**What to look for:** Parse, auth, service call, response.
**What to trace:** `src/lib/auth/with-auth.ts`, `src/lib/validation/appointmentSchemas.ts`, and `src/services/appointmentService.ts`.
**What a junior would likely miss:** A route should not duplicate service logic.

## Step 14 — `src/components/BookingDashboard.tsx`
**Why read this:** It shows how the UI stays a consumer of API state.
**What to look for:** The query hooks and mutation invalidation.
**What to trace:** It drives `src/hooks/useAppointments.ts`, `src/hooks/useAvailability.ts`, `src/hooks/useStaff.ts`, and `src/hooks/useAuth.ts`.
**What a junior would likely miss:** Treating local React state as the source of truth for appointments.

---

## Checks for each step (junior → senior)

Do these in order. Each one has a concrete pass condition.

| Step | Goal | **Check** | Level | Status |
| --- | --- | --- | --- | --- |
| 1 | Name the two enums and the one-to-one relation | `Role` (`schema.prisma:15-19`), `AppointmentStatus` (`:21-24`); `StaffProfile.userId @unique` (`:54`) | junior | read |
| 1 | Find a schema/migration mismatch | `StaffProfile_userId_idx` exists only in `migration.sql:85` | mid | read |
| 2 | Explain `'[)'` and `WHERE status = 'BOOKED'` | half-open ranges let back-to-back bookings coexist; cancelled rows stop blocking | junior | run (pure `overlaps` touching-edge test) |
| 2 | Say what protects you if someone runs `prisma db push` | nothing: the constraint lives only in SQL (see `docs/architecture/domain-model.md`) | senior | read |
| 3 | Show that a 64-hex token is generated and only its hash stored | `session.ts:11-17`; `authService.ts:33`, `:36-40` | junior | run |
| 4 | Find the account-existence timing gap | `authService.ts:23-25` returns before PBKDF2 (about 955 ms per verify here) | mid | run (timing) |
| 5 | Explain why a guard throwing inside the handler still yields JSON | `with-auth.ts:29-31` catches and calls `errorResponse` | junior | read |
| 6 | Show the role is checked twice for admin writes | `with-role.ts:24` and `availabilityService.ts:35`/`:78`/`:97` | junior | read |
| 7 | Predict the HTTP status when the `refine` fails | **500**, not 400 (`errors.ts:62-65`) | mid | run (mapping) / not run (ZodError: needs deps) |
| 7 | Find the missing range checks | `availabilityQuerySchema` (`appointmentSchemas.ts:17-21`) has no `to > from` refine and no maximum span | senior | read + run (32 s one-year timing) |
| 8 | Prove the sentinel fails closed | `buildAppointmentListWhere(staffWithoutProfile)` returns the sentinel object | junior | run |
| 9 | List which repository reads are scoped | 2 of 5 appointment reads, as in the corrected Step 8 text | mid | read |
| 10 | Reproduce the midnight bug | 23:30-00:00 Monday is open under a 09:00-17:00 rule | mid | run |
| 10 | Explain misaligned slots | slots step from `from`; `from = 09:07` gives `09:07`, `09:37` | mid | run |
| 11 | Spot the non-transactional staff creation | `availabilityService.ts:43` then `:58`, with no `$transaction` | senior | read |
| 12 | Explain why lines 103-109 never fire | `ensureCancelable` already threw; they only narrow the type | mid | run (verbatim copy of `ensureCancelable`) |
| 12 | Find the cancel race | `appointmentRepository.ts:155`, update by `id` only | senior | read |
| 13 | Show the route does no rule logic | `appointments/route.ts:17-25`: parse, call the service, return 201 | junior | read |
| 14 | Find the unhandled booking error | `BookingDashboard.tsx:138-141` | mid | read |

## How to reproduce the "run" checks

The scratch suite copies these files verbatim: `schedule.ts`, `appointmentScopes.ts`, `errors.ts`, `session.ts` and `password.ts`. It also copies `permissions.ts`, with its one import path rewritten from `@/lib/errors` to `./errors.ts`, plus a verbatim copy of `ensureCancelable` (`appointmentService.ts:13-29`, with its parameter types loosened to `any`). Add a `package.json` containing `{"type":"module"}` next to them and run:

```
node --experimental-strip-types --test schedule.test.ts auth.test.ts cancel.test.ts
```

The result on Node 22.16 was `# tests 31`, `# pass 31`, `# fail 0`. Tests whose names begin `BUG:` or `FINDING:` pass *because* they assert the current, faulty behaviour. When you fix a bug, flip the assertion.
