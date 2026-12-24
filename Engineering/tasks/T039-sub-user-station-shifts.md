# T039 — Sub-users manage the shifts of their own stations; branch employees off the shift endpoints

**Status:** Done
**Implements:** P009 rules 4, 9 (Open Question 2); P006 rule 20; P005 rule 8; user decisions 2026-12-22
**Depends on:** T009, T029, T030, T038
**Owning service:** backend_bf_connection (access, sub-user scope), backend_dashboard (shift-to-station scope check)

## What

The four shift endpoints are opened to the service provider sub-user, each with its own permission, and closed to branch employees. A sub-user only ever touches the shifts of **their own stations**: listing, adding, changing or deleting a shift of any other station is refused with 403.

| Endpoint | Callers | Sub-user needs |
|---|---|---|
| `GET /api/v1/dashboard/branch/:branchId/shifts` | company, service provider, sub-user | **Stations view** |
| `POST /api/v1/dashboard/branch/shifts` | company, service provider, sub-user | **Add station** (as today, T030) |
| `PATCH /api/v1/dashboard/branch/shifts/:id` | company, service provider, sub-user | **Edit station** |
| `DELETE /api/v1/dashboard/branch/shifts/:id` | company, service provider, sub-user | **Edit station** |

## Why

- **User, 2026-12-22:** shifts belong to stations. The callers are the company, the service provider and the service provider sub-user, through `@SpPermissionWithRoles`; branch employees are taken off ("why is branch employee in the shift roles at all").
- **User, 2026-12-22:** **Add station** = create the station and create its shifts; **Edit station** = update the station and update its shifts. This answers P009 Open Question 2. P007 Open Question 7 (user, 2026-12-20) already says changing or deleting shifts later needs Edit.
- **User, 2026-12-22:** anyone who can see a station can see its shifts, so listing them needs **Stations view**, like the station list and details (T034).
- **User, 2026-12-22:** a sub-user can't change a shift unless it belongs to one of their stations ("it would be a disaster"). P006 rule 20: a sub-user acts only on their own branches.
- **P005 rule 8:** a refused sub-user gets the one generic message, never which permission or station is missing.
- **User, 2026-12-22:** deleting a station stays closed to sub-users until the project manager answers the stations Q6/Q8. Not part of this task.
- **Code today** (`backend_bf_connection/src/Modules/Branches/dashboard/BranchShifts.dashboard.controller.ts`):
  - `listBranchShifts`, `updateShift`, `deleteShift` are `@Auth({ Role: SHIFT_ROLES })`, `SHIFT_ROLES = [Company, ServiceProvider, BranchEmployee]`, so a sub-user is refused by `Role.Guard.ts` whatever their permissions.
  - `createShift` is `@SpPermissionWithRoles([Company, BranchEmployee], StationsAdd)` and already checks a sub-user's `assignedBranchIds` (T030).
  - The class has `@ApiBranchScopeHeader()` and `callerOf()` sends `scopeBranchId`, both for branch employees.
- **Code today** (`backend_dashboard/src/modules/branch/services/branchShift.service.ts:121-218`): `updateShift` and `deleteShift` find the shift by `id` + the station's owner (`serviceProviderId` / `companyId` = `userId`). The request carries only the shift id, so the gateway can't tell which station it is on, and the dashboard can't tell which of the owner's stations are the sub-user's. So the station check for these two has to be in the dashboard, with the sub-user's stations sent by the gateway.

## How

### Database

No change. Checked `backend_dashboard/src/database/schema` (`BranchShift.branchId`, `Branch.serviceProviderId` / `companyId`) and T038's `branchIds`: the sub-user's stations already reach the gateway as `currentUser.assignedBranchIds`.

### Gateway (backend_bf_connection)

- **Access**, in `BranchShifts.dashboard.controller.ts`:
  - `listBranchShifts`: `@SpPermissionWithRoles([UserTypesEnum.Company], SpPermissionEnum.StationsView)` (user, 2026-12-22)
  - `createShift`: `@SpPermissionWithRoles([UserTypesEnum.Company], SpPermissionEnum.StationsAdd)` (`BranchEmployee` removed)
  - `updateShift`, `deleteShift`: `@SpPermissionWithRoles([UserTypesEnum.Company], SpPermissionEnum.StationsEdit)`
  - remove `SHIFT_ROLES`, and the class-level `@ApiBranchScopeHeader()` (no branch employee calls these any more)
- **Sub-user scope** (`currentUser.UserType === ServiceProviderUser`), each refusal `ForbiddenException(this.i18n.translate('test.NO_PERMISSION'))` (P005 rule 8):
  - list and create: `branchId` must be in `currentUser.assignedBranchIds`, as `createShift` does today. `userId = currentUser.serviceProviderId`.
  - update and delete: an empty `assignedBranchIds` → 403 at once (no station of theirs, so no shift of theirs). Otherwise send `branchIds = currentUser.assignedBranchIds` with the request, and `userId = currentUser.serviceProviderId`.
  - company / service provider: `userId = currentUser.id`, no `branchIds`.
  - `callerOf()` drops `scopeBranchId`: it only came from branch employees. It returns `userId = currentUser.OwnerId ?? currentUser.id`, which is the provider for a sub-user (`@user()` sets `OwnerId = serviceProviderId`) and the caller otherwise, so all four methods use it, create included.
  - `assertBranchAccess` is gone from list and create: it only limited branch employees.
- **Proto** (`branch.proto`, both copies): `UpdateBranchShiftDto` gets `repeated string branchIds = 8;`, `BranchShiftIdDto` gets `repeated string branchIds = 4;` (the sub-user's stations; empty = not a sub-user). `repeated` arrives `[]` when not sent, which is why the gateway refuses a sub-user with no station itself.
- **DTOs:** no body change. The client interface (`src/Common/Interfaces/Dashboard/branches.interface.ts`) adds `branchIds?: string[]` to the `updateShift` and `deleteShift` requests.
- **Swagger** (`src/Common/swagger/Dashboard/branches.ts`, the four `Api*ShiftDocs` and `SHIFT_403`): callers are the company, the service provider and its sub-users, never branch employees; which permission each needs (table above); a sub-user only works on the shifts of their own stations, paused ones included (T038), anything else is 403 with the generic message; no `x-branch-id` header. The shared `SHIFT_RULES` "Who can call" text says the same.

### Microservice (backend_dashboard)

- **DTOs** (`src/modules/branch/dto/branch-shift.dto.ts`): `UpdateBranchShiftDto` and `BranchShiftIdDto` get `branchIds?: string[]` (`@IsOptional()`, `@IsArray()`, each a ULID like the other ids), so `forbidNonWhitelisted` accepts it.
- **`updateShift` and `deleteShift`** (`branchShift.service.ts`), right after the shift is found by id + owner:
  1. if `body.branchIds.length > 0` and `shift.branchId` isn't in it → `ForbiddenException` `branchShift.NO_PERMISSION`
  2. the rest unchanged (overlap check, lock, save / soft delete)
- `listBranchShifts` and `createShift` don't change: the gateway checks their `branchId`.

### i18n keys

- `branchShift.NO_PERMISSION` (dashboard, ar + en): the generic message of P005 rule 8, word for word: ar «ليس لديك صلاحية لتنفيذ هذا الإجراء.» / en "You don't have permission to perform this action." (the same text as the gateway's `test.NO_PERMISSION`).

## Docs updated

- [P009](../../prd/ServiceProvider/Stations/P009-station-working-hours.md): rule 9 says who changes working hours (Add adds shifts, Edit changes and deletes them, own stations only; no branch employee); Open Question 2 closed (user, 2026-12-22).
