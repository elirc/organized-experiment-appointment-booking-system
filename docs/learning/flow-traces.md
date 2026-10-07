# Flow Traces

> The short traces in the first half of this file were corrected: the auth guard runs **before** body parsing, and schema failures return **500**, not 400. The second half, "Deep traces", follows each flow down to the line, quoting the code exactly. Line numbers were checked by reading each file.

## Flow: Client booking an appointment
1. `src/components/BookingDashboard.tsx` - user selects a slot and calls `useBookAppointmentMutation()`.
2. `src/hooks/useAppointments.ts` - `useBookAppointmentMutation()` posts the slot to `/api/appointments`.
3. `src/lib/auth/with-auth.ts` - the session cookie is resolved into a `RequestActor`, and anonymous users are rejected with 401.
4. `src/lib/http/request.ts` - `readJsonBody()` parses the JSON payload.
5. `src/app/api/appointments/route.ts` - `POST` parses the body with `bookAppointmentSchema`.
6. `src/services/appointmentService.ts` - `bookAppointment()` checks role, future time, and slot availability.
7. `src/lib/availability/schedule.ts` - `isSlotOpen()` checks working hours plus time-off and booked windows.
8. `src/repositories/appointmentRepository.ts` - `findConflictingAppointment()` and `createAppointment()` issue the Prisma queries.
9. Returns `201` with `{ appointment }`.

## Flow: Client cancelling an appointment
1. `src/components/AppointmentList.tsx` - user clicks `Cancel`.
2. `src/hooks/useAppointments.ts` - `useCancelAppointmentMutation()` sends `POST /api/appointments/:id/cancel`.
3. `src/lib/auth/with-auth.ts` - the session is checked before any update logic runs.
4. `src/lib/http/request.ts` - `readJsonBody()` parses the JSON payload.
5. `src/app/api/appointments/[appointmentId]/cancel/route.ts` - the body is validated with `cancelAppointmentSchema`.
6. `src/services/appointmentService.ts` - `cancelAppointment()` loads the appointment and checks the transition.
7. `src/repositories/appointmentRepository.ts` - `findAppointmentById()` and `cancelAppointment()` perform the read/update.
8. Returns `200` with `{ appointment }`.

## Flow: Admin creating a staff member
1. `src/components/BookingDashboard.tsx` - admin submits `AdminStaffForm`.
2. `src/hooks/useStaff.ts` - `useCreateStaffMutation()` sends `POST /api/admin/staff`.
3. `src/lib/auth/with-role.ts` - `requireRole(["ADMIN"])` runs before the handler body.
4. `src/lib/http/request.ts` - `readJsonBody()` parses the JSON payload.
5. `src/app/api/admin/staff/route.ts` - request body is validated and the password is hashed.
6. `src/services/availabilityService.ts` - `createStaffMember()` creates the user and staff profile.
7. `src/repositories/userRepository.ts` - `createUser()` writes the user row.
8. `src/repositories/staffRepository.ts` - `createStaffProfile()` writes the staff row.
9. Returns `201` with `{ staff }`.

## Flow: Permission rejection on an admin endpoint
1. `src/hooks/useStaff.ts` - a client or staff user still posts to `/api/admin/staff` if they try the UI or call the endpoint directly.
2. `src/app/api/admin/staff/route.ts` - the handler is wrapped by `withRole(["ADMIN"], ...)`.
3. `src/lib/auth/with-role.ts` - `requireRole()` throws `ForbiddenAppError`.
4. `src/lib/http.ts` - `errorResponse()` turns the thrown error into JSON.
5. Returns `403` with `{ error: { code: "FORBIDDEN", message: ... } }`.

## Flow: Validation rejection for a bad schedule
1. `src/components/AdminAvailabilityForms.tsx` - an admin enters a broken schedule range.
2. `src/hooks/useStaff.ts` - `useCreateWorkingHoursMutation()` posts to `/api/admin/working-hours`.
3. `src/lib/auth/with-role.ts` - the admin role is checked.
4. `src/lib/http/request.ts` - `readJsonBody()` parses the JSON payload.
5. `src/app/api/admin/working-hours/route.ts` - the body is parsed with `createWorkingHoursRuleSchema.parse(...)`.
6. `src/lib/validation/appointmentSchemas.ts` - the `refine()` rule rejects `endMinute <= startMinute` by throwing a `ZodError`.
7. Returns **`500`** with `{ error: { code: "INTERNAL_SERVER_ERROR", message: "Unexpected server error" } }`, because `toErrorResponse()` (`src/lib/errors.ts:54-66`) only maps `AppError`. The earlier "400 VALIDATION_ERROR" here was wrong. `tests/validation-boundary.test.ts` checks the schema with `safeParse`, so it never exercises this HTTP mapping.

---

# Deep traces

## Deep trace A: `bookAppointment` (src/services/appointmentService.ts:35-91)

The route hands over `startsAt` already converted to a `Date` (`src/app/api/appointments/route.ts:19-22`). Inside the service:

| Line(s) | Code | What it guarantees | Failure |
| --- | --- | --- | --- |
| 42 | `requireRole(actor, ["CLIENT"]);` | only clients book | 403 |
| 44-47 | `findStaffProfileById(input.staffProfileId)` | staff exists | 404 |
| 49-50 | `const endsAt = new Date(startsAt.getTime() + staff.appointmentDurationMinutes * 60 * 1000);` | the client **cannot choose the duration**; the server derives it | none |
| 52-54 | `Number.isNaN(startsAt.getTime())` | defensive; unreachable in practice because Zod's `datetime({ offset: true })` already rejected bad strings | 400 |
| 56-58 | `startsAt.getTime() <= Date.now()` | no past bookings | 400 |
| 60-63 | `canBookSlot(actor, staff.id, startsAt, endsAt)` | inside working hours, not in time-off, not overlapping a BOOKED appointment | 409 "That slot is not available" |
| 65-73 | `findConflictingAppointment(...)` | a second overlap check | 409 "That slot was just taken" |
| 76-90 | `createAppointment` in a `try` | the exclusion constraint's last-line defence is translated to a 409 | 409 or rethrow (500) |

Two observations a reviewer should make:

- Lines 60 and 65 check the same thing twice. `canBookSlot` already folds BOOKED appointments into `blockedWindows` (`src/services/availabilityService.ts:157-167`), so `findConflictingAppointment` at line 65 can only catch a booking written in the few milliseconds between the two queries. That is real, but narrow, and the database constraint covers it anyway. Neither check is atomic with the insert, and only the constraint is.
- The service never checks that `startsAt` lies on the slot grid. A client can POST `09:07` for a staff member whose slots the UI shows at `09:00`, and it is accepted if it fits inside working hours.

`canBookSlot` (availabilityService.ts:148-170) fetches the staff profile **again** (line 150) even though `bookAppointment` just fetched it, so one booking costs two `StaffProfile` reads. `void actor;` at line 149 marks the parameter as deliberately unused.

## Deep trace B: the slot engine (src/lib/availability/schedule.ts)

```ts
function isWithinWorkingHours(
  slot: TimeWindow,
  timeZone: string,
  workingHoursRules: WorkingHoursRuleLike[],
) {
  const localDayIndex = getLocalDayIndex(slot.startsAt, timeZone);
  const localStart = getLocalMinuteOfDay(slot.startsAt, timeZone);
  const localEnd = getLocalMinuteOfDay(slot.endsAt, timeZone);

  return workingHoursRules.some((rule) => {
    if (!rule.active || rule.dayOfWeek !== localDayIndex) {
      return false;
    }

    return localStart >= rule.startMinute && localEnd <= rule.endMinute;
  });
}
```

(lines 65-81). The day is taken from the slot **start** only. `localEnd` is a minute-of-day, so at local midnight it wraps to 0. For a Monday slot from 23:30 to 00:00, `localStart = 1410 >= 540` and `localEnd = 0 <= 1020`, so the slot passes a 09:00-17:00 rule. **Verified** in the scratch suite (`schedule.test.ts`): `isSlotOpen` returns `true` for 23:30-00:00 and for 23:45-00:15, and a full Monday of 30-minute slots has 17 open slots instead of 16, the last one starting at `2026-04-13T23:30:00.000Z`. Because `canBookSlot` uses the same function, the booking API **accepts** these slots too.

`getZonedParts` (lines 27-49) uses `hourCycle: "h23"`, so midnight formats as `00`, not `24`. That is correct, and it is exactly why the wrap occurs.

## Deep trace C: cancel (src/services/appointmentService.ts:93-115)

```ts
  const appointment = await findAppointmentById(appointmentId);
  ensureCancelable(actor, appointment);

  if (!appointment) {
    throw new NotFoundAppError("Appointment not found");
  }

  if (appointment.status === "CANCELLED") {
    throw new InvalidTransitionAppError("Cancelled appointments cannot be cancelled again");
  }
```

Lines 103-109 repeat checks that `ensureCancelable` (lines 13-29) already performed, so they can never throw. They exist only to narrow the TypeScript type. `ensureCancelable` is not declared as an `asserts` function, so after the call TypeScript still thinks `appointment` may be `null`. The write at `src/repositories/appointmentRepository.ts:154-160` is:

```ts
  return prisma.appointment.update({
    where: { id: input.appointmentId },
    data: {
      status: "CANCELLED",
      cancellationReason: input.cancellationReason ?? null,
      cancelledAt: new Date(),
    },
```

The `where` filters on `id` only, with no `status: "BOOKED"`. Two concurrent cancels can both pass `ensureCancelable` and both write, and the second overwrites the first's reason and timestamp. Read, not run (needs a database).

## Deep trace D: admin creates staff (src/services/availabilityService.ts:24-66)

1. Line 35: `requireRole(actor, ["ADMIN"])`, the second role check after `withRole`.
2. Lines 36-39: a pre-check for an existing email returns 409.
3. Lines 41-56: `createUser`, catching unique-violation messages (`"unique"` or `User_email_key`) and returning 409. This is the race-safe version of the pre-check.
4. Lines 58-63: `createStaffProfile`. This is **not in a transaction** with step 3. If it fails, for example because the database is reachable for one statement and not the next, a STAFF user exists with no profile. That user can log in. Their `staffProfileId` is `null` (`authService.ts:82`), so `buildAppointmentListWhere` returns the sentinel `{ staffProfileId: "__missing_staff_profile__" }` (`appointmentScopes.ts:15`) and they see nothing. That is safe, but the user is stranded. The sentinel behaviour was run in the scratch suite.
5. The route returns `{ staff: { user, staffProfile } }`. `createUser` selects without `passwordHash` (`userRepository.ts:35-42`), so the hash is not echoed back.

## Debugging scenarios

| Symptom | Where to look | Cause |
| --- | --- | --- |
| "Book selected slot" does nothing visible on a 409 | `src/components/BookingDashboard.tsx:138-141` | `await book.mutateAsync(...)` has no `try/catch` and the component renders no `book.error`, so the rejection is unhandled and nothing appears in the UI |
| Admin "Block time" throws in the browser console | `src/components/AdminAvailabilityForms.tsx:72-73` | an empty `datetime-local` gives `new Date("").toISOString()`, which throws `RangeError` (verified in the scratch suite) |
| Time-off lands at the wrong hours for a staff member in another timezone | `src/components/AdminAvailabilityForms.tsx:72-73` | `datetime-local` is interpreted in the **admin's browser** timezone, not the staff member's `timezone` |
| Closed slots say "blocked" even with no time-off | `src/lib/availability/schedule.ts:113` | `reason` is always `"blocked"` for any closed slot, including slots that are merely outside working hours (verified) |
| Logged-in STAFF user sees no appointments | `src/lib/data/appointmentScopes.ts:15` | the user has no `StaffProfile` row (see Deep trace D), so the sentinel filter matches nothing |
| Cancel returns 403 for an appointment the UI listed | not reachable for list items: the list is scoped by the same actor fields `ensureCancelable` checks | if seen, check whether the actor's `staffProfileId` changed between list and cancel |
