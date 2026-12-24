# T008 — Load a sub-user's effective permissions and branches on every request

**Status:** Done
**Implements:** P003 rule 1; P005 rules 1–5, 9–12; P006 rules 2, 11–12, 20, 21, 26; ERD §5, decisions 26–28
**Depends on:** T007, T018, T021, T025
**Owning service:** backend_auth
**Last groomed:** 2026-12-14 (again, after T007, T023, T025, T026 were built)

## What

On every authenticated request, Auth returns a sub-user together with:
- their **effective permissions**: the `main.sub` keys from all their active roles
- their **active branches**: `allBranches` and the active `branchIds`

A sub-user whose main account is disabled or deleted is blocked. A sub-user with no active branch still gets their roles' permissions, with an empty `branchIds` (changed 2026-12-21, user).

A new endpoint returns the pages and keys the signed-in user has, so the front end can hide pages and actions. The main account always gets everything.

Everything is computed in `backend_auth`, in one place: the `GetUser` sub-user case and the new `GetMyPermissions` RPC share the same code (user, 2026-12-14). Nothing of it is built yet. It extends the `ServiceProviderUser` case that T007 adds to `GetUser`.

## Why

- P005 rule 1, P006 rule 2: permissions are the combination of all the user's **active** roles (ERD decision 20).
- P005 rule 2: the main account has full access without a role.
- P005 rules 3–5, 10 + P003 rule 1: a page is available if the roles include at least one of its sub-permissions, and the Dashboard is always available.
- P005 rule 9 (user, 2026-12-14): when a user loses access, their **next action or page load is refused**, and the app then returns to the Dashboard. Nothing is pushed. Loading the permissions on every request gives exactly that: the gateway calls `checkUserDecodedToken` → `GetUser` on each request (`backend_auth/src/Auth.service.ts:1979`), so the next request after a change already uses the new set.
- P005 rule 12, ERD decision 28 (user, 2026-12-14): when the main account is disabled or deleted, its users are blocked from every request. Branch employees already work this way: `getAuthUser` returns `null` when the owner isn't active (`backend_auth/src/BranchEmployee.service.ts`).
- P006 rule 21, ERD decision 26 (changed 2026-12-21, user): a sub-user with no active branch keeps their permissions; only `branchIds` is empty. Without `allBranches`, their branches are their active linked branches; with it, every active branch of the provider.
- P006 rule 20, P005 rule 11: branches say where a user acts. Returning the active `branchIds` and `allBranches` with the user lets later pages filter by branch without reading them again. Branch employees get their active branches the same way.
- ERD decision 27 (user, 2026-12-14): one copy of these rules, in Auth. The Petrolife-admin case of `GetUser` already loads permissions with the user (`Auth.service.ts:1910-1953`), and the gateway's guard reads them from `currentUser`.
- Signing out after a password change (T012 sets `sessionId = null`) and after a delete (T013 sets `deletedAt`) already works through `checkUserDecodedToken`'s `sessionId` check and `GetUser`'s `deletedAt IS NULL`, once T007's case exists.

## How

### Database

No change: checked ERD §3.2–§3.8 and §5, and the Auth entities `ServiceProviderUser`, `ServiceProviderUserJobRole`, `ServiceProviderJobRole`, `ServiceProviderJobRoleSubPermission`, `ServiceProviderSubPermission`, `ServiceProviderMainPermission`, `ServiceProviderUserBranch`, `Branch` and `ServiceProvider` in `backend_auth/src/DataBase_Schema/`. All are registered in `Auth.module.ts`.

### Microservice (backend_auth)

- **`src/ServiceProviderUserAccess.service.ts`**, created by T007 (user + owner checks, login; forgot password from T023), holds the one copy of the access rules (ERD decision 27). This task extends its `getAuthUser` with steps 3–5 and adds `getMyPermissions`.
  - Inject `DataSource`, as `BranchEmployee.service.ts` does. The branch and permission queries read `ServiceProviderUserBranch`, `Branch`, `ServiceProviderUserJobRole`, `ServiceProviderJobRole`, `ServiceProviderJobRoleSubPermission`, `ServiceProviderSubPermission` and `ServiceProviderMainPermission`, none of which is in `Auth.module.ts`'s `forFeature`. Its constructor today has only the `ServiceProviderUser` and `ServiceProvider` repositories (checked 2026-12-14).
  - Extend the `IServiceProviderUserAuthUser` interface (T007, same file) with `branchIds: string[]` and `permissions: string[]`.

  **`getAuthUser(userId)`**, used by `GetUser`:
  1–2. Already built by T007: load the user (`deletedAt IS NULL`, with `status` and `allBranches`) and their active, approved main account (else `null`, so `checkUserDecodedToken` refuses: P005 rules 12–13, ERD decision 28). An **inactive** user (T025/T026) is returned, and `checkUserDecodedToken` refuses them (P006 rule 31); for them, skip steps 3–4 and return `branchIds = []` and `permissions = []`.
  3. Load the active branches (ERD decision 26):
     - if `allBranches`: the IDs of every `Branch` with that `serviceProviderId`, `deletedAt IS NULL` and `disabledAt IS NULL`
     - otherwise: the user's `ServiceProviderUserBranch` rows joined to a `Branch` with `deletedAt IS NULL AND disabledAt IS NULL`
  4. Run the ERD §5 query for the user, whether or not a branch is active (P006 rule 21, changed 2026-12-21; it used to return `permissions = []` with no active branch), giving `permissions = ['<main_code>.<sub_code>', …]`. It skips deleted and inactive roles and soft-deleted catalog rows.
  5. Return the user with `serviceProviderId`, `allBranches`, `branchIds` and `permissions`. Never the password.

  **`getMyPermissions(userType, userId)`**, used by the RPC:
  - **Main account** (`service_provider`): every catalog key where neither the main nor the sub row is soft-deleted, and `pages` = every main code. `isMainAccount: true`.
  - **Sub-user** (`service_provider_user`): call `getAuthUser(userId)`. If it returns `null` → `NotFoundException` with the existing `test.ACCOUNT_NOT_FOUND`. Otherwise `pages` = the distinct main codes of `permissions`, plus `dashboard`.
- **`GetUser`** (`Auth.service.ts:1822`): the `UserTypesEnum.ServiceProviderUser` case already returns `serviceProviderUserAccessService.getAuthUser(UserId)` (T007); no change there.
- **DTO** `src/Dto/GetMyPermissions.Dto.ts`: `userId` (`IsNotEmpty`) and `userType` (`IsIn([UserTypesEnum.ServiceProvider, UserTypesEnum.ServiceProviderUser])`, `validation.INVALID_USER_TYPE`), in the style of `Dto/Logout.Dto.ts`.
- **RPC** `AuthService.GetMyPermissions`, added to `proto/Auth.proto`:
  - `GetMyPermissionsRequest { string userType = 1; string userId = 2; }`
  - `MyPermissions { bool isMainAccount = 1; repeated string pages = 2; repeated string permissions = 3; }`
  - `MyPermissionsResponse { string message = 1; int32 statusCode = 2; MyPermissions data = 3; }`
  - The controller returns `{ data, statusCode: 200, message: test.PERMISSIONS_FETCHED }`, like Auth's other RPCs.

### Gateway (backend_bf_connection)

- **Proto:** the same additions to `src/Proto/Auth/Auth.proto`. It's already the `AUTH_PACKAGE` client's `protoPath` in `src/Modules/client.module.ts`, so no registration change is needed. The two copies differ today only in comments and blank lines; keep the new fields identical.
- **Route:** `GET /api/v1/profile/service-provider-user/permissions`, in a new controller `src/Modules/ServiceProvider/access/access.controller.ts`, with its module added to `service-provider.module.ts`.
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider, UserTypesEnum.ServiceProviderUser] })` (the type from T007). The gateway sends `{ userType, userId: id }` from the existing `@actor()` decorator (`src/Common/Decoratores/Actor.decorator.ts`), which returns `{ id, UserType }` from the token. `currentUser` itself has no `UserType`.
- **Response entity:** `MyPermissionsEntity { isMainAccount: boolean; pages: string[]; permissions: string[] }` + `MyPermissionsResponseEntity { message, statusCode, data }`. `pages` are main-permission codes and always include `dashboard`; `permissions` are `main.sub` keys.
- **Interface:** `GetMyPermissions(request, metadata): Observable<MyPermissionsResponseEntity>` on the existing Auth client interface.
- **Swagger** (`ApiGetMyPermissionsDocs()`):
  - call it after login, and after any 403: a 403 means the user lost access, so reload the pages and go to the Dashboard (P005 rule 9)
  - the main account gets every page and key
  - `dashboard` is always in `pages`
  - a sub-user with no active branch still gets all their roles' keys (changed 2026-12-21)
- **`currentUser` for a sub-user** now carries `serviceProviderId`, `allBranches`, `branchIds` and `permissions` on every request. T009's guard and `@ServiceProviderId()` read them.

### Built (2026-12-15)

- **Auth:** `getAuthUser` loads branches and permissions inline with `dataSource.query` (the ERD §5 SQL and the two branch queries); `getMyPermissions` sits in the same service. `GetMyPermissions` is a `@GrpcMethod` in `Auth.controller.ts`, which now also injects `ServiceProviderUserAccessService`. The proto messages are at the end of `proto/Auth.proto`.
- **DTO** `GetMyPermissions.Dto.ts`: the "required" messages use `validation.NOT_EMPTY`, because `validation.USER_TYPE_REQUIRED` and `validation.USER_ID_REQUIRED` don't exist in Auth's i18n files (the logout DTO already uses them; that gap isn't this task's).
- **Gateway:** `src/Modules/ServiceProvider/access/` (`access.controller.ts`, `access.module.ts`, `entities/my-permissions.entity.ts`), registered in `service-provider.module.ts`; Swagger in `src/Common/swagger/ServiceProviderAccess/service-provider-access.swagger.ts`; `GetMyPermissions` + `GetMyPermissionsRequest` in `src/Common/Interfaces/Auth.interface.ts`.
- `currentUser` gets `branchIds` and `permissions` with no proto change: `checkUserDecodedTokenResposne.user` is a JSON string.
- Not run against a database yet.

### i18n keys

- `test.PERMISSIONS_FETCHED`: success message, in `backend_auth/src/i18n/{ar,en}/test.json` (Auth keeps its messages in `test.json`)

## Docs updated

- [P005](../../prd/ServiceProvider/JobRolesAndPermissions/P005-access-by-job-role.md): rule 9 (the next action is refused, no push), new rule 12 (a disabled or deleted main account blocks its users); Open Questions 2–3 closed (user, 2026-12-14).
- [ERD](../Database/JobRolesAndPermissions/erd.md): decisions 27 (computed only in Auth) and 28 (owner disabled means blocked); §5 now starts with the owner and active-branch gates.
