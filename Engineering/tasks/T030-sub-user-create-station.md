# T030 — Sub-users with Add station: create a station and set its working hours

**Status:** Done
**Implements:** P007 rules 3, 6, 11; P006 rules 20–21; P004 rule 1; P005 rules 7–8; P009 rules 1–5
**Depends on:** T008, T009, T029
**Owning service:** backend_bf_connection (gateway), backend_dashboard

## What

Today only the main account (and companies) can create a station. After this task, a **sub-user whose job role has Add station** can use the same two existing APIs the main account uses to set up a new station:

| API | What the sub-user does |
|---|---|
| `POST /api/v1/dashboard/branch` | create the station **and its prices**: one package per sub-classification, from `childClassifications: [{ classificationId, price }]`, in the same transaction (there is no separate create-price API) |
| `POST /api/v1/dashboard/branch/shifts` | create its working hours (shifts) |

No new API is added: the existing ones are opened to sub-users (user, 2026-12-20). The gateway turns a sub-user into "their service provider, limited to their stations" before calling the microservices, so the microservices keep working as they do for the main account.

Out of scope, each its own task later: list and details (`Stations view`), reading prices (`GET /package/paginate`), edit, delete, pause (its own new API, user 2026-12-20), archive log, moving workers. This task is only `POST /branch` and `POST /branch/shifts` (user, 2026-12-20).

## Why

- P007 rule 3: a sub-user with **Stations → Add** may create a station.
- The APIs that make up "Add station" were chosen by the user (2026-12-20): `POST /branch` and `POST /branch/shifts`. No new permissions are added; only the P002 catalog is used (user, 2026-12-20).
- A new station is **Always open** by default: the database default of `Branch.isAlwaysOpen` is `true` (`backend_auth/src/migrations/1794924410900-AddBranchIsAlwaysOpen.ts`), and `createBranch()` doesn't set it (`backend_dashboard/src/modules/branch/services/branch.service.ts:218-232`). While a station is Always open its shifts are ignored (P009 rule 5). For the shifts a sub-user adds to apply, the station must be created with `isAlwaysOpen: false`, which the front end will send (user, 2026-12-20). Create doesn't accept that field today on any branch (checked 2026-12-20), so **this task adds `isAlwaysOpen` to create** (user, 2026-12-20). When it isn't sent, the database default `true` still applies, so the main account's current flow doesn't change.
- A sub-user works only on their own active stations (P006 rules 20–21). Anyone with Add also has View (P004 rule 1).
- **A station a sub-user creates becomes one of their stations automatically** (user, 2026-12-20; P007 rule 11), so they can add its shifts right away. A sub-user with **all branches** already has every station of the provider and has no branch links (ERD decision 25), so nothing is added for them.
- A refused action gets one generic message that never names the missing permission (P005 rules 7–8, `test.NO_PERMISSION`).

**Known consequence, accepted by the user (2026-12-20):** `POST /branch/shifts` can't tell a new station from an old one. A sub-user with Add can add shifts to **any** of their stations at any time, not only the one they just created. They can't change or delete shifts (those stay Edit, a later task).

## How

### Database
No schema change. Checked `Branch` (`backend_auth/src/DataBase_Schema/Branch.ts`), `BranchShift`, `Package` and `ServiceProviderUserBranch` (ERD §3.8). This task writes `ServiceProviderUserBranch` rows (the table exists, T018) from `backend_dashboard`, which needs a **mirror entity** of it: `src/database/schema/ServiceProviderUserBranch.schema.ts`, same columns as the Auth master (`id`, `userId`, `branchId`, `createdById`, `createdAt`), exported from `src/database/schema/index.ts` and registered in `app.module.ts`.

### Gateway (`backend_bf_connection`)

**Branch to build on:** `UserJobroles` in the gateway and `backend_dashboard`, with `dev` already merged into it (done by the user; Claude never merges or runs remote git commands).

**1. Let the permission guard pass non-service-provider callers** (`src/Common/Guards/SpPermission.Guard.ts`, from T009)
- Today it allows `ServiceProvider`, checks `ServiceProviderUser`, and **refuses everyone else**. `POST /branch` and `POST /branch/shifts` are also used by `Company` (and shifts by `BranchEmployee`), so they would be refused.
- Change: check only `ServiceProviderUser`; every other user type passes, because `RolesGuard` already decided who may call the endpoint.

**2. A decorator for endpoints shared with other user types** (`src/Common/Decoratores/SpPermission.decorator.ts`)
- `@SpPermission(...keys)` stays as it is (roles: ServiceProvider + ServiceProviderUser).
- Add `@SpPermissionWithRoles(roles, ...keys)`: the same, but with extra roles, e.g. `@SpPermissionWithRoles([UserTypesEnum.Company], SpPermissionEnum.StationsAdd)`. It applies `Auth({ Role: [ServiceProvider, ServiceProviderUser, ...roles] })`, then the keys, then `SpPermissionGuard`, in that order (same reason as T009: the user must be loaded first).
- Keys use `SpPermissionEnum` from T029.

**3. `POST /branch`** (`src/Modules/Branches/dashboard/Branches.dashboard.controller.ts`, `createBranch`)
- Replace `@Auth({ Role: [Company, ServiceProvider] })` with `@SpPermissionWithRoles([UserTypesEnum.Company], SpPermissionEnum.StationsAdd)`.
- For a sub-user: `body.userId = currentUser.serviceProviderId`, `body.userType = UserTypesEnum.ServiceProvider`, and, **only when `currentUser.allBranches` is false**, `body.actorId = currentUser.id` (the sub-user who gets the new station). For everyone else, unchanged (`currentUser.id`, `currentUser.UserType`, no `actorId`).
- Gateway `CreateBranchDto` (`src/Modules/Branches/dashboard/dto/create-branch.dto.ts`):
  - `actorId?: string` with `@IsEmpty` for clients (set by the gateway only, like `userId`).
  - `isAlwaysOpen?: boolean`: `@IsOptional()`, `@IsBoolean({ message: i18nValidationMessage('branch.IS_ALWAYS_OPEN_MUST_BE_BOOLEAN') })` (the key the edit DTO already uses), `@ApiPropertyOptional({ example: false, description })`. Description: "Open 24/7. Defaults to `true` when not sent. Send `false` for a station that works by its shifts; add them with `POST /branch/shifts`."
- Proto copy `src/Proto/Dashboard/branch.proto`: the same two fields as the service's (below).
- Swagger (`ApiCreateBranchDocs`): sub-users need **Add station**; refused with 403 otherwise.

**4. `POST /branch/shifts`** (`src/Modules/Branches/dashboard/BranchShifts.dashboard.controller.ts`, `createShift`)
- The controller has a class-level `@Auth({ Role: [Company, ServiceProvider, BranchEmployee] })`. Give `createShift` its own `@SpPermissionWithRoles([UserTypesEnum.Company, UserTypesEnum.BranchEmployee], SpPermissionEnum.StationsAdd)`; the other three shift endpoints stay as they are.
- For a sub-user:
  1. `body.branchId` must be in `currentUser.branchIds` (their active stations, T008), else `ForbiddenException` with `test.NO_PERMISSION`.
  2. Send `userId = currentUser.serviceProviderId` and no `scopeBranchId`. `createShift()` checks `Branch.CreatedById = userId` (`branchShift.service.ts`), and `createBranch()` stores the owner's ID in `CreatedById`, so no `backend_dashboard` change is needed.
- Swagger (`ApiCreateBranchShiftDocs`): sub-users need **Add station**, and only for their own stations.

### Microservice (`backend_dashboard`)
- **RPC:** `BranchService.createBranch`
1. `src/proto/branch.proto`, `message CreateBranchDto` (highest field number today: 15):
   - `optional string actorId = 16;` (the sub-user to give the new station to)
   - `optional bool isAlwaysOpen = 17;` (`optional`, so "not sent" stays `undefined` instead of `false`)
2. `src/modules/branch/dto/create-branch.dto.ts`:
   - `actorId?: string`, `@IsOptional() @IsULID()`
   - `isAlwaysOpen?: boolean`, `@IsOptional() @IsBoolean({ message: i18nValidationMessage('branch.IS_ALWAYS_OPEN_MUST_BE_BOOLEAN') })`
3. `createBranch()`, the `createpayload` (`branch.service.ts:218-232`): add `isAlwaysOpen: body.isAlwaysOpen ?? undefined`, so an unsent value leaves the database default (`true`).
4. `branch.service.ts`, `createBranch()`, inside the existing transaction, right after the branch is saved: when `body.actorId` is set, insert one `ServiceProviderUserBranch` row `{ id: ulid(), userId: actorId, branchId: branch.id, createdById: actorId }`. If the insert fails, the whole create is rolled back, so there's never a station the sub-user created but can't see.
5. Nothing else changes: the owner is still `serviceProviderId = userId` and `CreatedById = userId` (the provider), so `createShift()` and `getBranchById()` keep working.
- On the sub-user's next request, T008 loads their active stations again, so the new station is already in `currentUser.branchIds` for `POST /branch/shifts`.

### i18n keys
None new. Refusals reuse `test.NO_PERMISSION` (gateway, T009).

## Docs updated
- [P007](../../prd/ServiceProvider/Stations/P007-create-edit-station.md): new rule 11 (a station a sub-user creates becomes theirs); Open Question 5 closed; rule 6 corrected (a new station is Always open by default, and can now be created with working hours instead).
- [ERD](../Database/JobRolesAndPermissions/erd.md): decision 31 and §3.8 note (links are also written when a sub-user creates a station).

## Built (2026-12-20)
Built as written, on `UserJobroles` in both repos, with these small differences:
- **Shift controller:** its class-level `@Auth` moved onto the three other shift methods, unchanged (`SHIFT_ROLES`), so `createShift`'s own `@SpPermissionWithRoles` doesn't run the authentication guards twice.
- **`createShift` for a sub-user:** reads `branchIds` and `serviceProviderId` with `@user()` and translates the 403 with an injected `I18nService` (as `order.controller.ts` does).
- **`actorId` sent by a client:** refused with the existing `branch.USER_ID_NOT_ALLOWED`, so no new i18n key.
- **`actorId` in `backend_dashboard`:** checked with `@Length(26, 26)` + `ULID_PATTERN` (the DTO's own style; this service has no `@IsULID()` decorator).
- **`@SpPermission(...keys)`** is now `@SpPermissionWithRoles([], ...keys)`, so the two can't drift.

Checks:
- typecheck passes in both services
- the two `CreateBranchDto` protos match
- scratch script:
  - guard order on `createBranch`/`createShift`: `AuthGuard → RolesGuard → AccountStatusGuard → BranchScopeGuard → SpPermissionGuard`, once each
  - company, main account and a sub-user with `stations.add` pass; a sub-user without it gets 403 `test.NO_PERMISSION`
  - the gateway DTO accepts `isAlwaysOpen: false` and refuses `"yes"` and a client-sent `actorId`
  - the dashboard DTO accepts `actorId` + `isAlwaysOpen` and refuses a bad `actorId`
- ESLint ignores every file in both repos, so lint didn't run
- not run against a database

