# Domain Model

```mermaid
erDiagram
  User ||--o{ Session : has
  User ||--o| StaffProfile : may_have
  StaffProfile ||--o{ WorkingHoursRule : owns
  StaffProfile ||--o{ TimeOffBlock : owns
  StaffProfile ||--o{ Appointment : receives
  User ||--o{ Appointment : books
```

Entity ownership and logic:

- `User`
  - Schema: `prisma/schema.prisma`
  - Primary service: `src/services/authService.ts`
  - Important repository: `src/repositories/userRepository.ts`
- `Session`
  - Schema: `prisma/schema.prisma`
  - Primary service: `src/services/authService.ts`
  - Important repository: `src/repositories/sessionRepository.ts`
- `StaffProfile`
  - Schema: `prisma/schema.prisma`
  - Primary service: `src/services/availabilityService.ts`
  - Important repository: `src/repositories/staffRepository.ts`
- `WorkingHoursRule`
  - Schema: `prisma/schema.prisma`
  - Primary service: `src/services/availabilityService.ts`
  - Important repository: `src/repositories/availabilityRepository.ts`
- `TimeOffBlock`
  - Schema: `prisma/schema.prisma`
  - Primary service: `src/services/availabilityService.ts`
  - Important repository: `src/repositories/availabilityRepository.ts`
- `Appointment`
  - Schema: `prisma/schema.prisma`
  - Primary service: `src/services/appointmentService.ts`
  - Important repository: `src/repositories/appointmentRepository.ts`

Notes on the model:

- `Appointment.status` is the state machine input for cancellation logic in `src/services/appointmentService.ts`.
- `StaffProfile.appointmentDurationMinutes` drives slot length in `src/lib/availability/schedule.ts`.
- The overlap prevention rule is enforced again in PostgreSQL by `prisma/migrations/0001_initial/migration.sql` using an exclusion constraint.
- This project does not include multi-tenancy. Appointment *list* queries scope by user or staff ownership instead (the single-row cancel load does not; see `auth-and-permissions.md`). To add tenancy later, `tenantId` would need to be added to the entities above and threaded through `src/lib/data/appointmentScopes.ts` and all repository filters.

## Field-level notes (from `prisma/schema.prisma`)

| Model | Lines | Fields worth noticing |
| --- | --- | --- |
| `User` | 26-37 | `email @unique` (28), `role Role` (30), `passwordHash` (31), back-relation `clientAppointments` named `"ClientAppointments"` (36) |
| `Session` | 39-50 | `tokenHash @unique` (42) **and** `@@index([tokenHash])` (49), which is redundant because the unique index already serves lookups; `revokedAt DateTime?` (44) |
| `StaffProfile` | 52-64 | `userId @unique` (54) makes the relation one-to-one; `timezone` defaults to `"America/Los_Angeles"` (56); `appointmentDurationMinutes` defaults to `30` (57) |
| `WorkingHoursRule` | 66-78 | `dayOfWeek Int` (69) with **0 = Sunday**, matching `DAY_NAMES` at `src/lib/availability/schedule.ts:25`; `startMinute`/`endMinute` (70-71) are minutes since local midnight in the *staff* timezone; `active` (72) |
| `TimeOffBlock` | 80-90 | absolute `startsAt`/`endsAt` instants (83-84); `@@index([staffProfileId, startsAt, endsAt])` (89) |
| `Appointment` | 92-108 | `status` defaults to `BOOKED` (98); `cancellationReason`/`cancelledAt` are nullable (99-100); `onDelete: Restrict` on both relations (103-104) |

The `Role` enum (`schema.prisma:15-19`) and the `AppointmentStatus` enum (`:21-24`) are mirrored by hand as TypeScript unions in `src/types/domain.ts:6-8`. Nothing generates one from the other, so adding a status means editing both.

### The state machine is two states

`AppointmentStatus` is `BOOKED | CANCELLED`. The only transition is BOOKED → CANCELLED, guarded in `src/services/appointmentService.ts:18-20`. There is no COMPLETED or NO_SHOW state, and no un-cancel. A past BOOKED appointment stays BOOKED for ever, and `listAppointmentsForActor` (`src/repositories/appointmentRepository.ts:61-84`) returns past and future rows together, ordered by `startsAt`.

## The exclusion constraint

`prisma/migrations/0001_initial/migration.sql:98-104`:

```sql
ALTER TABLE "Appointment"
  ADD CONSTRAINT "Appointment_staffProfileId_time_window_excl"
  EXCLUDE USING GIST (
    "staffProfileId" WITH =,
    tsrange("startsAt", "endsAt", '[)') WITH &&
  )
  WHERE ("status" = 'BOOKED');
```

How to read it:

- `btree_gist` (line 6) is needed so the plain `=` on a `TEXT` column can sit inside a GiST index next to the range operator.
- `'[)'` makes the range half-open: an appointment ending at 10:00 does **not** overlap one starting at 10:00. The application-side predicate agrees: `findConflictingAppointment` uses `startsAt < endsAt AND endsAt > startsAt` (`appointmentRepository.ts:97-98`), and the pure `overlaps()` uses the same comparison (`schedule.ts:61-63`). The scratch suite confirmed that touching windows do not overlap.
- `WHERE ("status" = 'BOOKED')` makes this a partial constraint. Cancelled rows free their slot, so the same window can be re-booked after a cancel.
- `tsrange` is the timestamp-**without**-time-zone range, which matches the `TIMESTAMP(3)` columns. Prisma writes UTC into those columns, so the comparison is consistent as long as every writer goes through Prisma.

The application relies on the constraint's **name** in its error handling. `bookAppointment` checks `message.includes("Appointment_staffProfileId_time_window_excl")`, or any message containing "conflict" (`src/services/appointmentService.ts:85`), and maps a match to a 409. Renaming the constraint in SQL would silently weaken that mapping. Whether Prisma 6's error message actually contains the constraint name was not run (needs a database).

## Schema and migration drift (verified by reading)

- `migration.sql:85` creates `"StaffProfile_userId_idx"`, but `schema.prisma:52-64` declares no `@@index([userId])`, only the `@unique` at line 54, which becomes `StaffProfile_userId_key` at `migration.sql:81`. The migration therefore has an index the schema does not describe. What `prisma migrate dev` would do about it was not run.
- The exclusion constraint has no schema-level representation at all. Anyone regenerating migrations from `schema.prisma` alone (for example `prisma migrate reset` after deleting the SQL folder, or `prisma db push`) would get a database **without** double-booking protection, and nothing in the app would notice until two bookings overlapped.

## Deletion semantics

- Deleting a `User` cascades to `Session` and `StaffProfile` (`migration.sql:91-92`), and `StaffProfile` cascades to `WorkingHoursRule` and `TimeOffBlock` (lines 93-94).
- `Appointment` references `StaffProfile` and `User` with `ON DELETE RESTRICT` (lines 95-96). Deleting a staff user or client who has any appointment row, cancelled ones included, fails. Appointment history wins over deletion, which is a reasonable default for a booking ledger, but no code path deletes users anyway.

## Exercise ladder

- **Junior. Goal:** say which weekday number Monday is. **Check:** `DAY_NAMES.indexOf("Mon")` is `1` (`schedule.ts:25`). The scratch suite's fixture asserts `new Date("2026-04-13T00:00:00Z").getUTCDay() === 1` and uses a `dayOfWeek: 1` rule.
- **Mid. Goal:** add a `COMPLETED` status. **Check:** the edit list must include `schema.prisma:21-24`, a new migration that `ALTER TYPE`s the enum, `src/types/domain.ts:8`, and a decision about whether COMPLETED rows should still block the slot. The exclusion constraint's `WHERE` clause only exempts non-BOOKED rows, so a COMPLETED row would *not* block.
- **Senior. Goal:** make the constraint survive a schema-only workflow. **Check:** document (or script) the custom SQL so that a fresh database built from migrations has `Appointment_staffProfileId_time_window_excl`. `SELECT conname FROM pg_constraint WHERE conname LIKE 'Appointment_%excl'` should return one row. Not run: needs PostgreSQL.
