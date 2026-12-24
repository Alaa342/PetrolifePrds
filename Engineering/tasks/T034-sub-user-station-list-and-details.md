# T034 — Sub-users list and open their stations; deleted stations never counted or opened

**Status:** Done
**Implements:** P012 rules 1, 2, 5 (and its acceptance criteria); P006 rules 20–21; P005 rule 8
**Depends on:** T008, T009, T029, T030
**Owning service:** backend_dashboard (list and get), backend_bf_connection (access and scoping)

## What

A sub-user with **Stations view** can list their stations (`GET /api/v1/dashboard/branch/paginate`) and open one (`GET /api/v1/dashboard/branch/{branchId}`), but only their own **active** stations. With all branches, those are all of the provider's active stations.

Deleted and paused stations are kept apart, for every caller:
- a **deleted** station is never listed, never counted in `total` / `totalPages`, and can't be opened by id
- a **paused** station is still listed and opened for the main account (with `disabledAt`), and the `isDisabled` filter picks paused-only or active-only

## Why

- **P012 rule 1:** the main account sees all its stations, and a sub-user with Stations view sees only their own active stations. **P006 rules 20–21:** branches say where; a deleted or paused station gives a sub-user nothing.
- **P012 rule 2:** the list shows the stations that aren't deleted, one page at a time, filterable to paused-only or active-only. Its first acceptance criterion: 3 active + 1 paused + 1 deleted → the main account sees **4**.
- **P012 rule 5:** a deleted station can't be opened here; deleted stations with orders are in the archive log (P011).
- **P005 rule 8:** a refused sub-user gets the generic message, never which key is missing.
- **User, 2026-12-22:** "make sure it only works with branches that this service provider user is assigned to", and "separation of disabled and deleted".
- **T030** left list and details for their own task (T030, "Out of scope").
- **Code today:** `Branch.deletedAt` is a plain column, not a TypeORM `@DeleteDateColumn` (`backend_dashboard/src/database/schema/Branch.schema.ts:82`), so nothing filters deleted rows automatically.
  - `paginateUserBranches` counts `total` with `count({ where: filter })` without `deletedAt IS NULL`, while the page itself uses `deletedAt: IsNull()` (`branch.service.ts:618-622`). So `total` and `totalPages` include deleted stations.
  - `getBranchById` → `buildBranchView({ id, CreatedById })` has no `deletedAt` filter (`branch.service.ts:767-783`), so a deleted station still opens.

## How

### Database

No change. `Branch.deletedAt` and `Branch.disabledAt` exist (checked `backend_auth/src/DataBase_Schema/Branch.ts:86-87` and the dashboard mirror `Branch.schema.ts:82-89`). Keeping them as plain columns is fine; the queries filter explicitly.

### Gateway (backend_bf_connection)

This part was already written on 2026-12-22 in `src/Modules/Branches/dashboard/Branches.dashboard.controller.ts`. Check it against this spec rather than rewriting it.

- **`GET /api/v1/dashboard/branch/paginate`** (`paginateBranches`)
  - **Access:** `@SpPermissionWithRoles([UserTypesEnum.Company, UserTypesEnum.BranchEmployee], SpPermissionEnum.StationsView)` in place of `@Auth`. Keep `@SkipBranchScope()`. The main account, companies and branch employees are unchanged.
  - **Sub-user:**
    - set `userId = currentUser.serviceProviderId`, `userType = ServiceProvider` and `branchIds = currentUser.branchIds` (Auth's active stations, T008)
    - if `branchIds` is empty, return the empty page (`branchs: [], total: 0, totalPages: 0`) **without calling the dashboard**: there an empty `branchIds` means "no filter"
  - **Branch employee:** unchanged (`assignedBranchIds`, same empty-page short-circuit).
  - The query DTO already rejects client-sent `userId`, `userType` and `branchIds` (`@IsEmpty`, `dto/paginate-branch.dto.ts:38-47`). No DTO change.
- **`GET /api/v1/dashboard/branch/{branchId}`** (`getBranches`)
  - **Access:** the same `@SpPermissionWithRoles(...)` with `SpPermissionEnum.StationsView`. Keep `@ApiBranchScopeHeader()`; branch employees are unchanged (`assertBranchAccess`).
  - **Sub-user:** if `branchId` isn't in `currentUser.branchIds`, throw `ForbiddenException` with `test.NO_PERMISSION` in the request's language, the same check as `PATCH /branch`. Otherwise set `userId = currentUser.serviceProviderId`. A station a sub-user creates is saved with `CreatedById` = the provider (`branch.service.ts:232`, T030), so `getBranchById`'s `CreatedById` filter finds it.
- **Swagger** (`src/Common/swagger/Dashboard/branches.ts`):
  - list (`ApiPaginatedBranchDocs`): a sub-user needs Stations view and gets only their own active stations; none means an empty list; deleted stations are never listed or counted
  - get (`ApiGetBranchDocs`): a sub-user needs Stations view and gets only one of their own active stations; any other, or a paused one, is 403 with the generic message; a deleted station is "not found" for everyone
- No proto, DTO or interface change.

### Microservice (backend_dashboard)

- **`BranchService.paginateBranches` → `paginateUserBranches`** (`src/modules/branch/services/branch.service.ts:590`):
  1. Add `deletedAt: IsNull()` to `filter` itself, before the count, so `count` and `find` use the same `where`. Remove the separate `deletedAt: IsNull()` from the `find` call, since it's now in `filter`.
  2. Leave the `isDisabled` filter as it is: `true` → `disabledAt IS NOT NULL` (paused only), `false` → `disabledAt IS NULL` (active only), absent → both. Deleted stations are excluded in every case.
- **`BranchService.getBranch` → `getBranchById`** (`branch.service.ts:767`):
  1. Load with `{ id: branchId, CreatedById: userId, deletedAt: IsNull() }`.
  2. If nothing matches, it stays the existing `BadRequestException` with `branch.BRANCH_NOT_FOUND`, so a deleted station now answers like one that doesn't exist (P012 rule 5). The exception type is unchanged.
  3. `buildBranchView` is also used by other methods, so add the filter in `getBranchById`'s `where` only, not inside `buildBranchView`.

### i18n keys

None. `test.NO_PERMISSION` (gateway) and `branch.BRANCH_NOT_FOUND` (dashboard) already exist.

## Docs updated

- [P012](../../prd/ServiceProvider/Stations/P012-station-list-and-details.md): Open Question 5 ("Sub-users aren't allowed yet") closed by this task. Acceptance criteria added for a sub-user opening a station that isn't theirs, a sub-user's paused station, and opening a deleted station.
