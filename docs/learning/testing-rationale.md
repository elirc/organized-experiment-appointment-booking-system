# Testing Rationale

**Inventory, counted:** 4 test files under `tests/`, each with exactly one `it(...)` block, so **4 tests** in total. `vitest.config.ts` includes `tests/**/*.test.ts`, uses the `node` environment, and aliases `@` to `src`. None of the four touches a database, a real route handler with a real cookie, or the UI. **Not run here:** there is no `node_modules`, so `vitest` is unavailable, and this doc cannot report a pass count for the Vitest suite.

## `tests/auth-permissions.test.ts`
This test matters because it verifies an actual protected-path response, not just a helper function. If the role guard stopped returning 403 here, a client user could start calling admin endpoints and the bug might not be noticed until data was already mutated.

What the test covers:

- `withRole(["ADMIN"], ...)` rejects a client actor.
- The response status is `403`.
- The error body includes `FORBIDDEN`.

What a more thorough suite would add:

- One test for `withAuth()` returning `401` when the session is missing.
- One integration test that hits a real route handler with a mocked session cookie.

## `tests/validation-boundary.test.ts`
This test matters because it protects the request boundary before the service or repository ever sees malformed scheduling data. If the schema accepted `endMinute <= startMinute`, the application could persist nonsense rules and every downstream availability computation would be wrong.

What the test covers:

- `createWorkingHoursRuleSchema.safeParse()` rejects an invalid range.
- The failure message matches the schema refinement.

What a more thorough suite would add:

- An invalid datetime input test for the booking and time-off schemas.
- A route-level test proving invalid JSON returns the structured 400 response.

## `tests/appointment-transition.test.ts`
This test matters because state transitions are where hidden production bugs usually show up. Canceling an already canceled appointment should never silently succeed, or the UI and database will disagree about what happened.

What the test covers:

- `cancelAppointment()` rejects a record already in `CANCELLED`.
- The error is `InvalidTransitionAppError`.

What a more thorough suite would add:

- A test that a non-owner client cannot cancel another user’s appointment.
- A test that a staff actor can cancel only within their own staff profile scope.

## `tests/data-isolation.test.ts`
This test matters because a bad query scope is a direct data leak. If the appointment list filter ever broadened accidentally, one user could see another user’s booking history without any obvious error.

What the test covers:

- `buildAppointmentListWhere()` scopes a client actor to `clientId`.

What a more thorough suite would add:

- A repository-level integration test against a real Prisma client and a temporary PostgreSQL database.
- A staff scoping test showing the `staffProfileId` filter is always present.

## How the Vitest tests isolate their subject

- `tests/appointment-transition.test.ts:4-29` replaces three modules with `vi.mock`: the appointment repository (its `findAppointmentById` returns a row already `CANCELLED`, lines 5-14), the staff repository, and the availability service. The service under test is imported *after* the mocks (line 31), which is what makes the mocks apply. The actor at lines 39-44 is the owning client (`userId: "client_1"` matches `clientId`), so the test reaches the status check. With a different `userId` it would still pass, because the status check runs before the ownership check (`appointmentService.ts:18-28`). The test therefore proves the transition rule, **not** ownership.
- `tests/auth-permissions.test.ts:13-15` mocks `getActorFromRequest` to return a CLIENT, then calls a `withRole(["ADMIN"], ...)` handler with a bare `new Request(...)` cast `as never` (line 28). It exercises the real `withAuth` → `withRole` → `requireRole` → `errorResponse` chain. Only session lookup is faked.
- `tests/data-isolation.test.ts` and `tests/validation-boundary.test.ts` are pure: no mocks, no I/O.

## Gaps that matter, tied to verified findings

| Missing test | Would catch | Evidence |
| --- | --- | --- |
| Route-level test posting an invalid working-hours body | the **500** that a Zod failure produces today | `src/lib/errors.ts:62-65`; `validation-boundary.test.ts` uses `safeParse`, so it never reaches the HTTP mapping |
| Slot ending at midnight under a 09:00-17:00 rule | the midnight wrap that opens 23:30-00:00 | `src/lib/availability/schedule.ts:72`, `:79` (scratch run: open) |
| Foreign appointment id on cancel returns 404 | the existence oracle (403 vs 404 vs 409) | `src/services/appointmentService.ts:13-29`, `:100` |
| Second cancel under concurrency | the double write on cancel | `src/repositories/appointmentRepository.ts:155` |
| Staff creation where the profile insert fails | an orphaned STAFF user | `src/services/availabilityService.ts:43`, `:58` |
| Login timing for unknown vs known email | the existence oracle | `src/services/authService.ts:23-25` |
| Availability request spanning a year | unbounded CPU (about 32 s in the scratch run) | `src/lib/validation/appointmentSchemas.ts:17-21` |

## The scratch `node:test` suite used to verify these docs

Because Vitest could not run, the dependency-free files were copied into a scratch folder outside the repo and tested with Node's built-in runner (Node 22.16, `node --experimental-strip-types --test`). Nothing was added to the repo. The suite had three files and **31 tests, 31 passing**:

- `schedule.test.ts` (14 tests): the Monday fixture; open inside hours; the `endMinute` boundary is inclusive while one minute past is closed; inactive rules; half-open blocked windows; timezone weekday shifts in `America/Los_Angeles`; **two `BUG:` tests for the midnight wrap**; 17 open slots on a full Monday; slot grid anchored to `from`; `reason` is always `"blocked"`; trailing partial slot dropped; one-year range = 17,520 slots (about 32 s); `getSlotWindowLabel` formatting.
- `auth.test.ts` (13 tests): all three scope shapes plus the fail-closed sentinel; `buildAppointmentAccessWhere` shape; `buildStaffAvailabilityWhere` gives CLIENT the same filter as ADMIN; `requireRole`/`hasRole`; the `AppError` mappings; **non-`AppError` → 500**; the PBKDF2 hash format and round trip; malformed hashes return `false`; **a truncated hash throws `RangeError`**; PBKDF2 timing (about 955 ms); the session token, hash and cookie options; `new Date("").toISOString()` throws (the admin form's empty-field crash).
- `cancel.test.ts` (4 tests): a verbatim copy of `ensureCancelable` with owner, staff and admin allowed; strangers forbidden; **403 vs 404 oracle**; **409 before 403 ordering**.

Timings are from one Windows laptop run and are only indicative. Test names starting with `BUG:` or `FINDING:` assert the *current* faulty behaviour, so they pass today and should be flipped when the bug is fixed.

## Exercise ladder

- **Junior. Goal:** add a Vitest case where a CLIENT who does not own the appointment cancels a BOOKED appointment. **Check:** expect `ForbiddenAppError`. Mock `findAppointmentById` with `status: "BOOKED"` and a different `clientId`. Not run: needs deps.
- **Mid. Goal:** add a `withAuth` test with `getActorFromRequest` mocked to `null`. **Check:** response status 401 and body code `UNAUTHORIZED` (`with-auth.ts:24-26`). Not run: needs deps.
- **Senior. Goal:** add an integration test against PostgreSQL that books the same slot twice in parallel. **Check:** one 201 and one 409, and `SELECT count(*) FROM "Appointment" WHERE status='BOOKED'` returns 1. Not run: needs a database.
