# Build Journal

## Stage 1 - Project framing and architecture
- Built: the appointment booking domain, the role model, and the request/data boundary plan.
- Decision: use Next.js App Router with REST endpoints instead of tRPC.
- Why: the app is a corporate CRUD-style product with clear HTTP boundaries and permission gates, so the request path should stay explicit.

## Stage 2 - Database and model design
- Built: `prisma/schema.prisma` and `prisma/migrations/0001_initial/migration.sql`.
- Decision: use Prisma on PostgreSQL and enforce double-booking prevention with a range exclusion constraint.
- Why: availability conflicts are a data integrity problem, not just a UI problem, and PostgreSQL should reject the bad write too.

## Stage 3 - Auth and authorization
- Built: `src/lib/auth/session.ts`, `src/services/authService.ts`, `src/lib/auth/with-auth.ts`, and `src/lib/auth/with-role.ts`.
- Decision: keep auth/session logic server-side and keep role checks centralized in route guards.
- Why: role checks in React would be easy to bypass and hard to review.

## Stage 4 - Repositories and business services
- Built: `src/repositories/*.ts`, `src/lib/data/appointmentScopes.ts`, `src/lib/availability/schedule.ts`, `src/services/appointmentService.ts`, and `src/services/availabilityService.ts`.
- Decision: keep business rules out of route files and keep owner scoping in one helper.
- Why: the service layer is the place where a reviewer can understand the product rule without scanning UI code.

## Stage 5 - API routes and frontend workflow
- Built: `src/app/api/*`, `src/hooks/*`, and `src/components/*`.
- Decision: make the UI a consumer of query hooks and mutations rather than a second source of truth.
- Why: the booking state should live in the API and database, not in local component state.

## Stage 6 - Tests and documentation
- Built: `tests/*.test.ts` and the code-anchored docs under `docs/architecture` and `docs/learning`.
- Decision: test permission rejection, validation rejection, invalid transitions, and scoping separately.
- Why: those are the four places this kind of product usually fails in production.

## PR Slices

### Slice 1 - Foundation and domain model
Purpose: establish the schema, base config, and shared types.
Files with novel logic: `prisma/schema.prisma`, `prisma/migrations/0001_initial/migration.sql`, `src/types/domain.ts`, `src/lib/errors.ts`, `src/lib/auth/session.ts`, `src/lib/auth/password.ts`.
Reviewer focus:
- `prisma/migrations/0001_initial/migration.sql` around the exclusion constraint and foreign keys.
- `src/lib/auth/session.ts` around token generation and cookie policy.
- `src/lib/errors.ts` around the status mapping contract.
Junior reviewer blind spot: approving the model without checking the overlap constraint or the session hashing scheme.

### Slice 2 - Repositories and services
Purpose: move all business rules and database access into reviewable backend modules.
Files with novel logic: `src/lib/data/appointmentScopes.ts`, `src/lib/availability/schedule.ts`, `src/repositories/*.ts`, `src/services/*.ts`.
Reviewer focus:
- `src/services/appointmentService.ts` around the booking and cancellation checks.
- `src/lib/availability/schedule.ts` around the timezone-aware slot evaluation.
- `src/repositories/appointmentRepository.ts` around the narrow `select` shapes and overlap query.
Junior reviewer blind spot: approving any repository include that exposes the full user record.

### Slice 3 - API routes and guards
Purpose: make the HTTP boundary thin, explicit, and consistently protected.
Files with novel logic: `src/lib/http/*`, `src/lib/auth/with-auth.ts`, `src/lib/auth/with-role.ts`, `src/app/api/**/*/route.ts`.
Reviewer focus:
- `src/lib/auth/with-role.ts` around the admin gate.
- `src/app/api/appointments/route.ts` around validation and service delegation.
- `src/app/api/admin/staff/route.ts` around the permission boundary.
Junior reviewer blind spot: approving route handlers that duplicate service logic or skip the guard wrapper.

### Slice 4 - Frontend hooks and dashboard
Purpose: build the React UI as a consumer of API state.
Files with novel logic: `src/lib/api-client.ts`, `src/hooks/*.ts`, `src/components/*.tsx`, `src/app/layout.tsx`, `src/app/dashboard/page.tsx`, `src/app/login/page.tsx`, `src/app/page.tsx`, `src/app/globals.css`.
Reviewer focus:
- `src/components/BookingDashboard.tsx` around mutation invalidation and role-aware rendering.
- `src/hooks/useAppointments.ts` around cache invalidation after booking and cancellation.
- `src/components/AdminAvailabilityForms.tsx` around timezone conversion for admin time-off input. Note what the code actually does: `new Date(startsAt).toISOString()` at lines 72-73 interprets the `datetime-local` value in the **admin's browser timezone**, not the staff member's `timezone`, and throws `RangeError` when a field is left empty (the empty-field case was verified with Node). This is the review comment a senior should leave on this slice.
Junior reviewer blind spot: approving local state as if it were the source of truth for bookings.

### Slice 5 - Tests and teaching docs
Purpose: lock in the critical failure modes and make the codebase teachable.
Files with novel logic: `tests/*.test.ts`, `docs/architecture/*`, `docs/learning/*`.
Reviewer focus:
- `tests/auth-permissions.test.ts` around a real forbidden-path assertion.
- `tests/appointment-transition.test.ts` around invalid cancellation.
- `docs/learning/flow-traces.md` around the request order and exact file paths.
Junior reviewer blind spot: assuming docs are accurate without checking they reference the actual generated functions and files. (This happened here: the original traces put body parsing before the auth guard and claimed schema failures return 400. Both are corrected in `docs/architecture/request-lifecycle.md`.)

## What the import left unfinished (verified by reading)

The repository arrived as a single commit (`git log` shows one: "Import appointment-booking-system from Organized Desktop"), so the stages above describe intent, not recorded history. Comparing that intent with the files:

- **Dependencies.** `package.json:14-20` declares `@tanstack/react-query`, `next`, `react`, `react-dom` and `zod`, but **not `@prisma/client`**, which `src/lib/db.ts:6` imports. The `prisma` CLI is a devDependency (line 27). Nothing configures a `prisma.seed` command or a TypeScript runner for `prisma/seed.ts`, so the "Demo users are seeded in `prisma/seed.ts`" hint in `src/components/LoginForm.tsx:52` needs a manual step that is not documented in the repo.
- **No environment template.** `.gitignore` excludes `.env` but allows `.env.example`; no `.env.example` is committed. `DATABASE_URL` (`schema.prisma:12`) is the only variable the code reads besides `NODE_ENV`.
- **Seed data.** `prisma/seed.ts` creates three users (lines 11-53) and one staff profile (lines 33-42) but **no working-hours rules**, so a freshly seeded calendar shows every slot closed. Demo credentials are `admin@acme.test` / `Admin123!`, `staff@acme.test` / `Staff123!`, `client@acme.test` / `Client123!` (lines 7-9, 12, 23, 45), and the login form pre-fills the client pair (`LoginForm.tsx:15-16`).
- **Stage 6 claim check.** "test permission rejection, validation rejection, invalid transitions, and scoping separately" is accurate: one test each, four in total.

## If you were to continue the build (ordered by risk)

1. Map `ZodError` to 400 in `toErrorResponse` (`src/lib/errors.ts:54-66`). Every bad request is a 500 today.
2. Fix the midnight wrap in `isWithinWorkingHours` (`src/lib/availability/schedule.ts:72`, `:79`). It lets clients book outside working hours.
3. Cap the availability span and cache the `Intl.DateTimeFormat` (`appointmentSchemas.ts:17-21`, `schedule.ts:28-38`).
4. Align slots to a grid, for example by flooring `from` to the slot size, and reject off-grid `startsAt` in `bookAppointment`.
5. Scope the cancel lookup, and make the cancel update conditional on `status: "BOOKED"`.
6. Wrap `createUser` + `createStaffProfile` in `prisma.$transaction`.
7. Add `@prisma/client`, a seed command, an `.env.example`, and a default working-hours rule to the seed.
