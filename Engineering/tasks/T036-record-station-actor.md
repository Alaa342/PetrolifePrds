# T036 — Record the real caller on every station write

**Status:** Done
**Implements:** user decision 2026-12-22 (station audit fields)
**Depends on:** T035
**Owning service:** backend_dashboard (writes, ownership checks), backend_bf_connection (sends the caller)

## What

Every station write records the **actual** caller and their type in T035's columns:
- **create:** `CreatedById` / `createdByType`
- **edit:** `updatedById` / `updatedByType` / `updatedAt`, for field edits only (not a pause or resume)
- **pause:** `disabledBy` / `disabledByType`, cleared on resume
- **delete:** `deletedBy` / `deletedByType`

A sub-user's action shows the sub-user, and a branch employee's action shows the branch employee, never the owner they act for.

`CreatedById` stops being the ownership check. The six queries that use it check `companyId` / `serviceProviderId` instead, so a station a sub-user created is still found by its provider.

## Why

- **User, 2026-12-22:** the actor "can be admin, service provider, service provider user, branch employee", or a company for company branches. The existing `CreatedById` and `disabledBy` stay and now hold who really acted (T035).
- **Today the dashboard gets only `userId`**, and for a sub-user the gateway swaps it to the provider's id: `Branches.dashboard.controller.ts`, create and `PATCH /branch` (T030, 2026-12-22). So the dashboard can't know who really acted.
- **`actorId` exists only on create** (`CreateBranchDto.actorId = 16`, `backend_dashboard/src/proto/branch.proto:97`). It is sent only for a sub-user **without** all branches, to link the new station to them (T030, P007 rule 11).
- **Once `CreatedById` is the creator, it no longer equals the owner** for a station a sub-user creates. So the ownership checks that filter on it would miss that station:
  - `getBranchById`: `branch.service.ts:776`
  - shifts: `branchShift.service.ts:39, 74, 107, 130, 188`

## How

### Gateway (backend_bf_connection)

- **Caller fields, always set by the gateway, never by the client:**
  - `actorId` = the token's user id (`currentUser.id`)
  - `actorType` = the token's user type mapped to `branch_actor_type_enum`:
    - `service_provider` → `service_provider`
    - `service_provider_user` → `service_provider_user`
    - `branch_employee` → `branch_employee`
    - `petrolife_admin` → `petrolife_admin`
    - `company` → `company`
  - The request DTOs reject them from clients with `@IsEmpty`, like `userId` today.
- **`POST /branch`:** always send `actorId` + `actorType`. Linking the new station to a sub-user without all branches (T030) moves to its own flag, `linkToActor` = sub-user and `!allBranches`, so `actorId` means "who created it" for everyone.
- **`PATCH /branch`:** send `actorId` + `actorType`.
- **Shift writes:** no change. They are their own table and don't count as a station edit (user, 2026-12-22).
- **`DELETE /branch`:** send `actorId` + `actorType`.
- **Proto** (dashboard `branch.proto`, both copies identical):
  - `CreateBranchDto`: keep `optional string actorId = 16`, and add `optional string actorType = 18` and `optional bool linkToActor = 19` (17 is `isAlwaysOpen`, from T030; corrected while building, 2026-12-22)
  - `UpdateBranchDto`: add `string actorId = 19` and `string actorType = 20`
  - `DeleteBranchDto`: add `string actorId = 6` and `string actorType = 7`

### Microservice (backend_dashboard)

- **`createBranch`:**
  - set `CreatedById = actorId` and `createdByType = actorType`, in place of `CreatedById = userId` (`branch.service.ts:232`)
  - link the station to the sub-user only when `linkToActor` is true (today's T030 rule, moved off `actorId`)
- **`updateBranch`:**
  - when the request changes **any field other than `isDisabled`** (details, location, Always open, service and prices): set `updatedById = actorId`, `updatedByType = actorType` and `updatedAt = now` (user, 2026-12-22). A pause-only or resume-only request doesn't touch them.
  - pausing sets `disabledBy = actorId` and `disabledByType = actorType`, in place of `disabledBy = userId` (`branch.service.ts:1028`)
  - resuming clears both (`disabledBy` is cleared today, `branch.service.ts:1031`)
- **`deleteBranch`:** the station's own row sets `deletedBy = actorId` and `deletedByType = actorType`, in place of `deletedBy = userId` (`branch.service.ts:1683`). The other `deletedBy: userId` writes in the same method (`branch.service.ts:1665, 1670`, other tables such as `Worker`) are out of scope and stay as they are.
- **Ownership checks:** `getBranchById` (`branch.service.ts:776`) and the four `Branch` checks in `branchShift.service.ts` (lines 39, 74, 130, 188) match the owner on `serviceProviderId = userId` **or** `companyId = userId`, in place of `CreatedById = userId`. Same error as today when nothing matches.
  - Corrected while building, 2026-12-22: the get and shift requests carry no `userType` (`BranchIdDto`, `ListBranchShiftsDto`, `CreateBranchShiftDto`, `UpdateBranchShiftDto`, `BranchShiftIdDto`), so the owner id is matched on either column. The ids are ULIDs from different tables, so one can't match the wrong owner.
  - `branchShift.service.ts:107` isn't a `Branch` ownership check: it writes the shift's own `BranchShift.CreatedById`, so it stays as it is.
- **DTOs:** add `actorType` (`@IsEnum`), `linkToActor` (`@IsOptional() @IsBoolean()`) and, on update, `actorId` (`@IsULID`).

### i18n keys

- `validation.INVALID_ACTOR_TYPE` (ar + en, dashboard): `actorType` isn't a `branch_actor_type_enum` value.
- `validation.MUST_BE_BOOLEAN` (ar + en, dashboard): `linkToActor` isn't a boolean.

