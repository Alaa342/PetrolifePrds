# T037 — Pause and resume a station through its own endpoint

**Status:** Done
**Implements:** P010 rules 1, 2, 3, 6, 7; user decision 2026-12-20 (pause is its own API)
**Depends on:** T029, T030, T036, T038
**Owning service:** backend_dashboard (pause / resume logic), backend_bf_connection (route, access, sub-user check)

## What

Pausing and resuming a station gets its own endpoint, `PATCH /api/v1/dashboard/branch/:branchId/status`, and `PATCH /api/v1/dashboard/branch` stops accepting `isDisabled`. After this task, `PATCH /branch` only edits a station's fields, and pausing or resuming goes only through the new endpoint, with its own permission (**Pause temporarily**).

## Why

- **User, 2026-12-20:** pause is "its own new API" (T030, Out of scope). The decision is also recorded in [the stations open-questions doc](../../prd/ServiceProvider/Stations/OpenQuestions-Stations-SubUsers-ServiceProvider.md) ("Already decided"): pausing and resuming is its own action, needs **Pause temporarily**, and doesn't need Edit.
- **User, 2026-12-22:** "separation of disabled and deleted" (T034). Delete already has its own `DELETE /branch`; pause is still mixed into the edit.
- **User, 2026-12-22: route.** One endpoint, `PATCH /branch/:branchId/status` with `{ "isDisabled": true | false }`, like the job role (T016) and sub-user (T026) status endpoints.
- **P010 rule 2:** the main account, and a sub-user with **Stations → Pause temporarily** for their own stations, can pause and resume.
- **User, 2026-12-22: resume.** A sub-user with Pause temporarily can also resume their own paused stations ("if they have permission"). T038 keeps a paused station in the sub-user's stations (`branchIds`), so the same check covers pause and resume.
- **P010 rule 3 + user, 2026-12-22: what refuses a pause.** A **station** can't be paused while it has an order in progress: `startedOnHold`, `verifyingCarPlateAndStationPump` or `serviceStarted` (`OrderStatusEnum`). A **company branch** keeps today's check, money on hold in its wallet. Today a station can always be paused: the only check is the branch wallet's on-hold balance, and a station has no wallet (P007 rule 10).
- **P010 rule 6:** the main account is notified only when the state actually changes; pausing a paused station does nothing.
- **P010 rule 7:** the time of the pause and who paused it are recorded. T036 (Done) records the real caller in `disabledBy` / `disabledByType`.
- **Code today:**
  - `UpdateBranchDto.isDisabled` (gateway `src/Modules/Branches/dashboard/dto/update-branch.dto.ts:41`, dashboard `src/modules/branch/dto/update-branch.dto.ts:29`, proto `UpdateBranchDto.isDisabled = 17`).
  - The gateway `updateBranch` needs **Edit station** for a sub-user, plus **Pause temporarily** when `isDisabled` is sent (`Branches.dashboard.controller.ts`, `updateBranch`). So today a sub-user can't pause without Edit, against the decision above.
  - The dashboard `updateBranch` pauses inside the edit transaction (`backend_dashboard/src/modules/branch/services/branch.service.ts:1021-1053`): the on-hold balance check (`branch.BRANCH_HAS_ON_HOLD_BALANCE_DISABLE`, 409), then `disabledAt` / `disabledBy = actorId` / `disabledByType = actorType` (T036). Its notification is at `branch.service.ts:1071-1092` (`STATION_DISABLED/ENABLED` or `BRANCH_DISABLED/ENABLED`).
  - Re-sending `isDisabled: true` for a paused station overwrites `disabledAt`, `disabledBy` and `disabledByType` (`branch.service.ts:1045-1048`), which breaks P010 rule 6 ("does nothing").
- **Callers today:** `updateBranch` is `@SpPermissionWithRoles([UserTypesEnum.Company], …)`, so the company (its branches), the service provider (its stations) and its sub-users. A branch employee is refused: `Role.Guard.ts` lets one in only when `BranchEmployee` is in the role list.
- **User, 2026-12-22: not found.** A station that isn't the caller's, or is deleted, is a 404 `branch.BRANCH_NOT_FOUND`, as P007 and P012 say ("refused as not found"). The edit (`updateBranch`) answers 400 today; that stays as it is.
- **User, 2026-12-22: an order at the same moment as the pause.** `createOrder` (backend_payments `src/order/order.service.ts:756-771`) reads the station's `disabledAt` without locking the station row, so an order placed at the exact moment of a pause can still go through. The user accepts that small window: no lock, and backend_payments doesn't change. Such an order can be finished or cancelled normally.
- **User, 2026-12-22: branch employees stay as they are.** A branch employee has never been able to create, delete or change the status of a branch, and that doesn't change. The new endpoint has exactly the callers `PATCH /branch` has today. This task is about the service provider sub-user: each station action is its own endpoint with its own permission (create T030, view T034, edit `PATCH /branch`, status this task, delete `DELETE /branch`).

## How

### Database

No change. Checked `backend_dashboard/src/database/schema/Branch.schema.ts:94-104`: `disabledAt`, `disabledBy` and `disabledByType` (T035) already hold the pause state and who paused.

### Gateway (backend_bf_connection)

- **Route:** `PATCH /api/v1/dashboard/branch/:branchId/status`, body `{ "isDisabled": true | false }` (user, 2026-12-22), on `Branches.dashboard.controller.ts`.
- **Access:** `@SpPermissionWithRoles([UserTypesEnum.Company], SpPermissionEnum.StationsPause)`: the company, the service provider, and a sub-user with **Pause temporarily** (not Edit). No branch employee (user, 2026-12-22).
  - **ServiceProviderUser:** the station must be in `currentUser.assignedBranchIds`, else 403 `test.NO_PERMISSION` (generic message, P005 rule 8). With T038 that list includes their paused stations, so it covers both pause and resume. Then `userId = currentUser.serviceProviderId`, `userType = ServiceProvider`.
  - **Company / ServiceProvider:** `userId = currentUser.id`, `userType = currentUser.UserType`; the dashboard checks ownership.
  - **Everyone:** `actorId = currentUser.id`, `actorType = currentUser.UserType`, as `updateBranch` sets them (T036).
- **Proto** (`branch.proto` + `dashboardService.proto`, in both services):
  - new RPC `setBranchStatus (SetBranchStatusDto) returns (BranchResponse)`
  - `SetBranchStatusDto { string branchId = 1; string userId = 2; string userType = 3; bool isDisabled = 4; string actorId = 5; string actorType = 6; }`
  - `UpdateBranchDto`: remove `isDisabled = 17` and add `reserved 17;`
- **DTOs:**
  - path param: the existing `BranchIdDto` (`dto/get-branch.dto.ts`), as `getBranches` uses it
  - new body `SetBranchStatusDto` (`dto/set-branch-status.dto.ts`): `isDisabled` (`@IsBoolean`, required, `branch.IS_DISABLED_MUST_BE_BOOLEAN`), with `@ApiProperty` on the same class; `actorId` / `actorType` rejected from clients the way `UpdateBranchDto` does it (T036)
  - `UpdateBranchDto`: remove `isDisabled`
- **`updateBranch`:** remove the `StationsPause` check and the `isDisabled` part of the sub-user check. A sub-user now needs only **Edit station** and their own station.
- **Response entity:** the existing `BranchResponse`, as `updateBranch` returns it.
- **Swagger:**
  - new endpoint: pause (`isDisabled: true`) or resume (`false`). Setting the state the station already has changes nothing and succeeds. A sub-user needs **Pause temporarily** and one of their own stations, paused ones included. A **station** with an order in progress (`startedOnHold`, `verifyingCarPlateAndStationPump`, `serviceStarted`) can't be paused (409): finish or cancel the order first. A **company branch** whose wallet has money on hold can't be paused (409). Resuming is never refused for these reasons. Responses: 200; 400; 401/403; 404 (not yours, or deleted); 409.
  - `ApiUpdateBranchDocs`: remove the **Disabling** paragraph and say that pausing moved to the new endpoint. Sending `isDisabled` to `PATCH /branch` is now a 400 (whitelist).
  - Found while implementing: the get, list and shift docs still said a sub-user gets only their "active" stations and that a paused one is refused. T038 changed that, so they now say "their own stations that aren't deleted, paused ones included".

### Microservice (backend_dashboard)

- **RPC:** `BranchService.setBranchStatus`, `@GrpcMethod('BranchService', 'setBranchStatus')` with `@Payload() body: SetBranchStatusDto`, status 200. The success message depends on the row (user, 2026-12-22): `branch.STATION_STATUS_UPDATED` for a station (`serviceProviderId` set), `branch.BRANCH_STATUS_UPDATED` for a company branch. The service returns which one with the view.
- **DTO** `SetBranchStatusDto` (`dto/set-branch-status.dto.ts`): `IntersectionType(PickType(CreateBranchDto, ['userId', 'userType', 'actorId', 'actorType']), PickType(BranchIdDto, ['branchId']))` + `isDisabled` (`@IsBoolean`). Built while implementing: the `WithOwnerContext()` mixin the dashboard CLAUDE.md names doesn't exist in `backend_dashboard`, and the branch DTOs declare `userId` / `userType` themselves in `CreateBranchDto`, so the fields come from there with the same rules.

1. In one transaction, load the branch by `id` + owner (`companyId` for a company, `serviceProviderId` for a provider), the same filter `updateBranch` uses, and `deletedAt IS NULL`. Not found (another owner's, or deleted) → `NotFoundException` `branch.BRANCH_NOT_FOUND`, 404, as P007 and P012 say "refused as not found" (user, 2026-12-22). `updateBranch` itself keeps its 400.
2. If `isDisabled` equals the current state (`disabledAt !== null`), return the station unchanged: no write, no notification (P010 rule 6).
3. Pausing only (user, 2026-12-22):
   - **station** (`serviceProviderId` set): if an `Orders` row has `stationId = branch.id` and `status IN ('startedOnHold', 'verifyingCarPlateAndStationPump', 'serviceStarted')` → `ConflictException` `branch.STATION_HAS_ORDER_IN_PROGRESS` (P010 rule 3). `Orders.stationId` is indexed (`IDX_Orders_stationId`, `src/database/schema/Orders.ts:49`); a station's orders point at it through `stationId` (`branch.service.ts:1336`).
   - **company branch** (`companyId` set): the on-hold balance check moved unchanged from `branch.service.ts:1021-1039`: lock the branch wallet, `onHoldBalance > 0` → `ConflictException` `branch.BRANCH_HAS_ON_HOLD_BALANCE_DISABLE`.
4. Pause: `disabledAt = now`, `disabledBy = actorId`, `disabledByType = actorType`. Resume: all three `null`. As `branch.service.ts:1044-1053` (T036).
5. Create the `STATION_DISABLED/ENABLED` or `BRANCH_DISABLED/ENABLED` notification in the transaction, as `branch.service.ts:1071-1092`, and dispatch it after commit.
6. Return `this.buildBranchView({ id: branchId })`, as `updateBranch` does.

- **`updateBranch`:** remove `isDisabled` from the DTO and the destructuring, and delete its pause block (`branch.service.ts:1021-1053`) and its notification block (`1071-1092`). The T036 field-edit comment ("anything but isDisabled") no longer needs the exception. Its `notifications` variable, `dispatch` call and `disabledAt` select served only the pause, so they went too.

### i18n keys

All in backend_dashboard `src/i18n/{ar,en}/branch.json` (user, 2026-12-22):
- `branch.STATION_HAS_ORDER_IN_PROGRESS`: ar «يوجد طلب قيد التنفيذ في هذه المحطة. أكمل الطلب أو ألغه قبل إيقاف المحطة» / en "This station has an order in progress. Finish or cancel it before pausing the station"
- `branch.STATION_STATUS_UPDATED`: ar «تم تحديث حالة المحطة» / en "Station status updated"
- `branch.BRANCH_STATUS_UPDATED`: ar «تم تحديث حالة الفرع» / en "Branch status updated"

## Docs updated

- [P010](../../prd/ServiceProvider/Stations/P010-pause-resume-station.md): rule 2 says pausing doesn't need Edit and a sub-user can resume their own paused stations (user, 2026-12-22); acceptance criterion added; Open Question 2 closed; rule 3 names the in-progress order statuses (user, 2026-12-22).
- The paused-station changes in P005, P006, P012 and the job roles ERD are listed in [T038](T038-sub-user-paused-stations-stay-theirs.md).
