# T035 — Station audit columns: who created, updated and paused it, with their type

**Status:** Done
**Implements:** user decision 2026-12-22 (station audit fields)
**Depends on:** none
**Owning service:** backend_auth (schema and migration), backend_dashboard (mirror entity)

## What

The `Branch` table (service-provider stations and company branches) records **who** did each change and **what kind of account** they are. Existing columns that already hold "who" stay as they are; only the missing ones are added:

| Change | Id column | Type column |
|---|---|---|
| created it | `CreatedById` (existing, unchanged) | `createdByType` (new) |
| last edited it | `updatedById` (new) | `updatedByType` (new), with `updatedAt` (new) |
| paused it | `disabledBy` (existing, unchanged) | `disabledByType` (new) |
| deleted it | `deletedBy` (existing, unchanged) | `deletedByType` (new) |

A type is one of: `petrolife_admin`, `service_provider` (main account), `service_provider_user` (sub-user), `branch_employee`, `company`.

`CreatedById`, `disabledBy` and `deletedBy` now mean **who acted**, not whose station it is. Ownership is `companyId` / `serviceProviderId`.

This task is the schema only. Filling the columns on every write, and moving the ownership checks off `CreatedById`, is [T036](T036-record-station-actor.md).

## Why

- **User, 2026-12-22:** add "created by type and created by id and updated by id and updated by type … because he can be admin, service provider, service provider user, branch employee … and also disabled by type and disabled by id".
- **User, 2026-12-22: naming.** "Keep CreatedById as it is, and name the new columns in normal camelCase." This was confirmed after being told that `CreatedById` then means "who created the station", so the ownership checks on it must move to `companyId` / `serviceProviderId`.
- **User, 2026-12-22: company.** "the branch table is for creating station for service provider and for the branch company", so `company` is a type too.
- **User, 2026-12-22: updates.** Only field edits through `PATCH /branch` set `updatedById` / `updatedByType`, and a new `updatedAt` records when. Pause and resume have their own `disabledBy` / `disabledByType`; shifts are their own table.
- **User, 2026-12-22: delete.** Delete gets the missing `deletedByType` too.
- **User, 2026-12-22: existing columns.** "since they already have fields that can hold who made the action, leave old and don't make new, just add the fields that are missing." So no new `disabledById`: `disabledBy` keeps that role and gets `disabledByType`.
- **Today** (`backend_auth/src/DataBase_Schema/Branch.ts`):
  - `CreatedById` (`varchar(26)`, NOT NULL), `disabledBy` and `deletedBy` (`varchar(26)`, nullable), and no type column at all
  - no `updatedAt`, `updatedById` or `updatedByType`
- **Both "who" columns hold the owner today:**
  - `CreatedById` is written from `userId` (`backend_dashboard/src/modules/branch/services/branch.service.ts:232`), and `disabledBy` too (`branch.service.ts:1028`). The gateway sets `userId` to the company or provider, which for a sub-user is their provider (T030).
  - Six queries use `CreatedById` as the ownership check: `getBranchById` (`branch.service.ts:776`) and `branchShift.service.ts:39, 74, 107, 130, 188`.
- **The pattern already exists for drivers:** `drivers.createdByType`, `updatedByType` and `deletedByType` use `drivers_createdbytype_enum` (company, service_provider, person, branch_employee, petrolife_admin, driver, worker), checked in the database. That enum has **no `service_provider_user`**.

## How

### Database (backend_auth)

- **New enum** `branch_actor_type_enum` with `petrolife_admin`, `service_provider`, `service_provider_user`, `branch_employee`, `company`. It's a new enum, not `drivers_createdbytype_enum`, because that one lacks `service_provider_user` and belongs to the drivers.
- **`Branch` columns** in the master entity `backend_auth/src/DataBase_Schema/Branch.ts`:
  - `CreatedById`, `disabledBy`, `deletedBy`: unchanged (name, type, nullability)
  - new `createdByType` `branch_actor_type_enum`, NOT NULL after the backfill
  - new `updatedById` `varchar(26)` null, `updatedByType` `branch_actor_type_enum` null and `updatedAt` `timestamp` null
    - `updatedAt` is a plain `@Column`, **not** `@UpdateDateColumn`: that would also change on a pause, but only field edits count (user, 2026-12-22). T036 sets it explicitly.
  - new `disabledByType` `branch_actor_type_enum` null and `deletedByType` `branch_actor_type_enum` null
- **Backfill in the migration**, derived from code, not guessed. Every existing `CreatedById`, `disabledBy` and `deletedBy` was written from the owner's id (`branch.service.ts:232, 1028, 1683`), so:
  - `createdByType` = `company` when `companyId` is set, else `service_provider`
  - where `disabledBy` is set: `disabledByType` by the same rule
  - where `deletedBy` is set: `deletedByType` by the same rule
  - `updatedById`, `updatedByType` and `updatedAt` stay NULL, since there is no record of past edits
- **Migration** generated from the master entity with `npm run migration:generate` in `backend_auth`. Check the generated SQL: enum creation, added columns, the backfill `UPDATE`s, then `SET NOT NULL` on `createdByType`. Then `npm run migration:run`.
- **Mirror entities:** only `backend_dashboard/src/database/schema/Branch.schema.ts` gets the new columns, because it is the only service that writes stations. Nothing is renamed or dropped, so the mirrors in `backend_administration`, `backend_payments` and `backend_service_provider` (all `synchronize: false`) keep working unchanged.

### Gateway / Microservice

No change in this task. The writes and the ownership checks are [T036](T036-record-station-actor.md).

### i18n keys

None.

## Docs updated

- [Stations ERD](../Database/Stations/erd.md): created. The `Branch` table with the audit columns, `branch_actor_type_enum`, the decisions above and where each rule is enforced.
