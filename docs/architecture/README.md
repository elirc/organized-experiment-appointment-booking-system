# Appointment Booking System

> **Scope and honesty note (read first).** These docs were refined and expanded against the code as committed. The codebase is small: 50 files under `src/`, 4 test files containing 4 tests (`grep -c "it(" tests/*.ts` gives 1 per file), one Prisma schema, one migration and one seed, about 2,900 lines in total (`wc -l` over `src`, `tests`, `prisma`). **Expansion is capped at about 3x** of the original word count overall: roughly 4,200 to 12,900 words over the 10 docs. The thinnest originals grew most: this README, `domain-model.md` and `auth-and-permissions.md` grew about 5-7x. Going to 5-7x everywhere would mean padding, because the extra text would only repeat material already traced line by line. Every `file:line` reference below was checked by reading the file. No `node_modules` directory exists in this checkout, so `vitest`, `next`, `zod` and Prisma code **could not be run**; where a claim depends on them it says "not run: needs deps". Pure functions were copied into a scratch folder and exercised with `node --experimental-strip-types --test` (Node 22.16); those results are quoted where used.

This is a Next.js + TypeScript booking app with PostgreSQL, Prisma, Zod, and React Query. The code is split around request boundaries and business boundaries: `src/app/api/*` handles HTTP, `src/services/*` owns business rules, `src/repositories/*` owns database reads and writes, and `src/components/*` plus `src/hooks/*` keep the UI thin.

Top-level map:

- `src/app` contains routes and pages.
- `src/app/api/auth/login/route.ts` and `src/app/api/auth/logout/route.ts` handle session creation and teardown.
- `src/app/api/appointments/route.ts` and `src/app/api/appointments/[appointmentId]/cancel/route.ts` handle booking and cancellation.
- `src/services/appointmentService.ts` and `src/services/availabilityService.ts` own the calendar and appointment rules.
- `src/repositories/appointmentRepository.ts`, `src/repositories/availabilityRepository.ts`, `src/repositories/sessionRepository.ts`, `src/repositories/staffRepository.ts`, and `src/repositories/userRepository.ts` own Prisma queries (five repositories; an earlier version of this list omitted the availability and session repositories).
- `src/lib/auth/*`, `src/lib/validation/*`, and `src/lib/data/*` hold shared guards, schemas, and query scopes.
- `src/components/*` and `src/hooks/*` drive the React UI and data fetching.
- `prisma/schema.prisma` defines the domain model, and `prisma/migrations/0001_initial/migration.sql` adds the PostgreSQL exclusion constraint that prevents overlapping bookings.

Why this split matters:

- `src/app/api/*` stays focused on request parsing and response codes.
- `src/services/*` is where a reviewer checks the actual product rules.
- `src/repositories/*` is where you verify the app is not leaking data or querying too broadly.
- `src/lib/data/appointmentScopes.ts` keeps owner scoping central so the same filter is reused everywhere.

If multi-tenancy is added later, the first places to change would be `prisma/schema.prisma`, `src/lib/data/appointmentScopes.ts`, `src/repositories/*.ts`, and `src/services/authService.ts`.

## Inventory (counted, not estimated)

| Area | Files | Notes |
| --- | --- | --- |
| API route handlers (`src/app/api/**/route.ts`) | 10 | 8 use `withAuth`/`withRole`; `auth/login` and `auth/logout` use `apiRoute` |
| Pages and layout (`src/app/*.tsx`, `src/app/*/page.tsx`) | 4 | `layout.tsx`, `page.tsx`, `dashboard/page.tsx`, `login/page.tsx` |
| Components (`src/components`) | 7 | `BookingDashboard.tsx` is the only orchestrator |
| Hooks (`src/hooks`) | 4 | React Query wrappers around `apiFetch` |
| Services (`src/services`) | 3 | `appointmentService`, `availabilityService`, `authService` |
| Repositories (`src/repositories`) | 5 | all import the singleton from `src/lib/db.ts` |
| Pure helpers (`src/lib/availability`, `src/lib/data`, `src/lib/errors.ts`, `src/lib/auth/{password,session,permissions}.ts`) | 6 | the only files that run without dependencies |
| Tests (`tests/*.test.ts`) | 4 files / 4 tests | Vitest; not run here (needs deps) |

Endpoints, with the guard that actually wraps them:

| Method + path | File | Guard | Service call |
| --- | --- | --- | --- |
| `POST /api/auth/login` | `src/app/api/auth/login/route.ts:13` | `apiRoute` (none) | `login()` |
| `POST /api/auth/logout` | `src/app/api/auth/logout/route.ts:11` | `apiRoute` (none) | `logout()` |
| `GET /api/me` | `src/app/api/me/route.ts:9` | `withAuth` | none, echoes the actor |
| `GET /api/staff` | `src/app/api/staff/route.ts:10` | `withAuth` | `listStaff()` |
| `GET /api/staff/:staffProfileId/availability` | `src/app/api/staff/[staffProfileId]/availability/route.ts:11` | `withAuth` | `getStaffAvailability()` |
| `GET /api/appointments` | `src/app/api/appointments/route.ts:12` | `withAuth` | `listAppointments()` |
| `POST /api/appointments` | `src/app/api/appointments/route.ts:17` | `withAuth` (role checked in service) | `bookAppointment()` |
| `POST /api/appointments/:appointmentId/cancel` | `src/app/api/appointments/[appointmentId]/cancel/route.ts:12` | `withAuth` | `cancelAppointment()` |
| `POST /api/admin/staff` | `src/app/api/admin/staff/route.ts:13` | `withRole(["ADMIN"])` | `createStaffMember()` |
| `POST /api/admin/working-hours` | `src/app/api/admin/working-hours/route.ts:12` | `withRole(["ADMIN"])` | `createWorkingHours()` |
| `POST /api/admin/time-off` | `src/app/api/admin/time-off/route.ts:22` | `withRole(["ADMIN"])` | `createTimeOff()` |

There is no `GET /api/appointments/:id` route, even though `getAppointment()` exists in `src/services/appointmentService.ts:117-124`.

## Verified findings index

Each finding is detailed in the linked doc. "Ran" means a scratch copy of the pure code was executed with `node --experimental-strip-types --test`; "Read" means the claim rests on reading the cited lines.

| # | Finding | Evidence | How verified |
| --- | --- | --- | --- |
| 1 | Zod validation failures return **500 `INTERNAL_SERVER_ERROR`**, not 400. Every route calls `schema.parse(...)`, which throws a `ZodError`; `toErrorResponse()` only recognises `AppError`. | `src/lib/errors.ts:54-66`, e.g. `src/app/api/admin/working-hours/route.ts:13` | Ran: a non-`AppError` maps to status 500. The `ZodError` throw itself: not run, needs deps. See `request-lifecycle.md`. |
| 2 | Slots that end at or cross local midnight are reported **open** under any rule, because the local end minute wraps to 0. With the 09:00-17:00 default rule, 23:30-00:00 Monday is open and bookable. | `src/lib/availability/schedule.ts:72`, `:79` | Ran: `isSlotOpen` returns `true` for 23:30-00:00 and 23:45-00:15; a full Monday has 17 open 30-minute slots, not 16. See `docs/learning/concepts-demonstrated.md`. |
| 3 | Slots are anchored to the request's `from`, which the dashboard sets to "now". The grid is therefore misaligned (09:07, 09:37, ...), and the first slot starts in the past by the time anyone clicks it, so booking it fails with "must be booked in the future". | `src/components/BookingDashboard.tsx:42`, `src/lib/availability/schedule.ts:96`, `src/services/appointmentService.ts:56-58` | Ran: `from=09:07` gives slots `09:07` and `09:37`. The click-later failure was read, not run. |
| 4 | The availability range has no upper bound. One year of 30-minute slots took about 32 s of CPU in the scratch run, because `getZonedParts()` builds a new `Intl.DateTimeFormat` on every call. The dashboard's own 7-day window took about 1 s. | `src/lib/validation/appointmentSchemas.ts:17-21`, `src/lib/availability/schedule.ts:27-38` | Ran (timings are from this machine). |
| 5 | Login leaks whether an account exists through timing. An unknown email returns before PBKDF2 runs; one verify took about 955 ms in the scratch run. | `src/services/authService.ts:23-30`, `src/lib/auth/password.ts:8`, `:25` | Ran: PBKDF2 cost measured. The early return was read. |
| 6 | The cancel endpoint is an existence and state oracle. It loads the appointment unscoped, then returns 404 (no such id), 409 (already cancelled, checked before ownership) or 403 (someone else's). | `src/services/appointmentService.ts:13-29`, `:100-101`, `src/repositories/appointmentRepository.ts:10-32` | Ran: a verbatim copy of `ensureCancelable` returns 403 vs 404 vs 409. |
| 7 | Cancel is not atomic: the update matches by `id` only, so two concurrent cancels both "succeed" and the second overwrites `cancelledAt`/`cancellationReason`. | `src/repositories/appointmentRepository.ts:154-160` | Read. Not run: needs a database. |
| 8 | Staff creation is not transactional. A failure in `createStaffProfile` leaves a STAFF user with no profile, whose appointment scope then becomes the `__missing_staff_profile__` sentinel. | `src/services/availabilityService.ts:41-63`, `src/lib/data/appointmentScopes.ts:15` | Read; sentinel behaviour ran. |
| 9 | Schema and migration disagree: the migration creates `StaffProfile_userId_idx` (`migration.sql:85`), but `schema.prisma:52-64` declares no such `@@index`. The exclusion constraint (`migration.sql:98-104`) cannot be expressed in Prisma schema at all. | cited lines | Read. How `prisma migrate` treats the drift was not run. |
| 10 | `package.json:14-20` lists no `@prisma/client`, yet `src/lib/db.ts:6` imports it. There is no `prisma.seed` entry and no TS runner for `prisma/seed.ts`. | cited lines | Read. |
| 11 | The seed creates no working-hours rules (`prisma/seed.ts:33-42` creates the profile only), so after a fresh seed every slot is closed until an admin adds a rule. | cited lines | Read. |
| 12 | Twelve exported symbols are never referenced outside their own file, including `buildAppointmentAccessWhere`, `buildStaffAvailabilityWhere`, `getAppointment`, `assertAuthenticatedActor`, `getSlotWindowLabel` and `listAppointmentsQuerySchema`. | `grep -rlw <name> src tests` lists only the defining file | Ran (`grep`). |

Fixes made to earlier versions of these docs: the lifecycle traces listed `readJsonBody` and schema parsing *before* `withAuth`, but the guard wraps the handler and runs first. The "invalid working-hours returns 400 `VALIDATION_ERROR`" claim was wrong; the code returns 500 (finding 1). "Scope helpers are used in every read path" was wrong (see `docs/learning/guided-reading-path.md`, Step 8). "STAFF can view their scoped calendars" overstated the restriction: any authenticated user can read any staff calendar.

## Where to go next

- `docs/architecture/request-lifecycle.md`: every request traced with line numbers, plus an "actual status codes" table.
- `docs/architecture/auth-and-permissions.md`: the session model, an endpoint-by-endpoint permission matrix, and the auth findings.
- `docs/architecture/domain-model.md`: field-level schema notes and the exclusion constraint.
- `docs/learning/guided-reading-path.md`: a 14-step reading order with a **Check** exercise at each step.
- `docs/learning/testing-rationale.md`: the 4 Vitest tests and the 31-test scratch `node:test` suite used to verify these docs, including how to reproduce it.
