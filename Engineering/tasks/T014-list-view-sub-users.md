# T014 — List and view sub-users

**Status:** Done
**Implements:** P002 (Users → View), P006 rules 8, 23, 25, 27
**Depends on:** T010, T011, T018, T022
**Owning service:** backend_service_provider
**Last groomed:** 2026-12-13

## What

Two endpoints:
- a **paged list** of the service provider's sub-users, searchable by email or phone
- **one sub-user's details**

The list returns each user's **job roles** and whether they have **all branches**. The details return the user's **job roles and branches** (IDs and names) and `allBranches` (user, 2026-12-15: the list stopped returning branches). In this task only the **main account** can call them. Letting a sub-user with Users → View call them is T017 (user, 2026-12-08).

Nothing of it is built yet. It adds two RPCs to `service-provider-user.proto` and two methods to the existing `service-provider-user` module in both services. It reuses:
- `ServiceProviderUserIdParamDto` and `spUser.NOT_FOUND` (T010)
- the `toUserEntity()` mapper in `service-provider-user.service.ts` (T012)
- the `ServiceProviderUserBranch` table and the `Branch` mirror (T018)
- the `allBranches` field that T022 adds to `ServiceProviderUserEntity` and `toUserEntity()`

## Why

- P002 lists View under Users; P006 rule 8 keeps it as listed.
- P001 rule 11, P006 rule 10: a provider sees only its own users. P006 rule 23 (user, 2026-12-13): the Users screens **aren't limited by branch**, so the list filters only by `serviceProviderId`.
- P006 rule 25 (user, 2026-12-13):
  - the list is **paginated** and can be **searched by email and phone**
  - the list shows each user's job roles; the details show their job roles and branches (updated by the user 2026-12-15)
- T010 and T020 replace the user's whole list of roles or branches, so the screens that call them need the current lists. That is what the details return.
- P006 rule 27 (user, 2026-12-13): the list and details show whether the user has all branches. A user with all branches has no branch links (ERD decision 25), so in the details their `branches` list is empty and `allBranches` is `true`.
- P006 rules 18 and 21: a paused or deleted branch gives nothing, and a paused one can't be kept when the branches are saved. So each branch carries whether it is still active. A deleted branch is left out, because it no longer exists for the user.
- P006 rule 6, ERD §4: the main account isn't a `ServiceProviderUser`, so it is never in the list. Deleted users (`deletedAt` set) aren't listed.

## How

### Database

No change: checked ERD §3.2, §3.5, §3.7, §3.8 and the mirror entities in `backend_service_provider/src/database/schema/`.

One mirror change, with no DB change: add the existing `name` column (`varchar(255)`, NOT NULL in `backend_auth/src/DataBase_Schema/Branch.ts`) to the `Branch.schema.ts` mirror (T018), to return branch names.

### Gateway (backend_bf_connection)

- **Routes**, on `src/Modules/ServiceProvider/service-provider-user/service-provider-user.controller.ts`:
  - `GET /api/v1/dashboard/service-provider-user` (list)
  - `GET /api/v1/dashboard/service-provider-user/:id` (details)
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })` on each. The gateway adds `serviceProviderId = currentUser.id`. T017 later adds the sub-user type, `@SpPermission('users.view')` and `@ServiceProviderId()`.
- **Proto** (`service-provider-user.proto`, both copies identical):
  - `rpc ListServiceProviderUsers (ListServiceProviderUsersRequest) returns (ServiceProviderUsersPageResponse);`
  - `rpc GetServiceProviderUser (GetServiceProviderUserRequest) returns (ServiceProviderUserDetailsResponse);`
  - `ListServiceProviderUsersRequest { string serviceProviderId = 1; int32 page = 2; int32 size = 3; optional string search = 4; }`
  - `GetServiceProviderUserRequest { string serviceProviderId = 1; string id = 2; }`
  - `UserJobRoleRef { string id = 1; string nameAr = 2; optional string nameEn = 3; optional string nameUrd = 4; }`
  - `UserBranchRef { string id = 1; string name = 2; bool active = 3; }`
  - `ServiceProviderUserDetails { id, serviceProviderId, name, email, phoneNumber, createdAt, updatedAt, allBranches (as in ServiceProviderUser after T022), repeated UserJobRoleRef jobRoles, repeated UserBranchRef branches, status }`
  - `ServiceProviderUserListItem`: the same fields **without** `branches`, same field numbers (user, 2026-12-15)
  - `ServiceProviderUsersPage { repeated ServiceProviderUserListItem items = 1; int32 total = 2; int32 page = 3; int32 size = 4; }`, the same shape as `BranchEmployeesPage` in `backend_auth/proto/BranchEmployee.proto:67-72`
  - The responses: `ServiceProviderUsersPageResponse { message, statusCode, ServiceProviderUsersPage data }` and `ServiceProviderUserDetailsResponse { message, statusCode, ServiceProviderUserDetails data }`
- **DTOs** (`dto/`, one per file, exported from `dto/index.ts`): `ListServiceProviderUsersQueryDto`, following `ListBranchEmployeesQueryDto` (`BranchEmployee/dto/branch-employee.dto.ts:149-174`):
  - `page?`: `@Type(() => Number)`, `IsInt` (`validation.MUST_BE_INT`), `Min(1)` (`validation.MIN_PAGE`), default 1
  - `size?`: `@Type(() => Number)`, `IsInt`, `Min(1)`, `Max(100)` (`validation.SIZE_MAX`), default 10
  - `search?`: `IsString` (`validation.MUST_BE_STRING`), trimmed, with `@ApiPropertyOptional({ description: 'Matches email or phone number' })`

  The details route uses `ServiceProviderUserIdParamDto` (T010).
- **Response entities:** a new `entities/service-provider-user-details.entity.ts`:
  - `UserJobRoleRefEntity`, `UserBranchRefEntity`
  - `ServiceProviderUserDetailsEntity`, which extends `OmitType(ServiceProviderUserEntity, ['branchIds'])` (T011) with `jobRoles: UserJobRoleRefEntity[]` and `branches: UserBranchRefEntity[]`
  - `ServiceProviderUserListItemEntity = OmitType(ServiceProviderUserDetailsEntity, ['branches'])`
  - `ServiceProviderUsersPageEntity { items: ServiceProviderUserListItemEntity[], total, page, size }`
  - the wrappers `ServiceProviderUsersPageResponseEntity` and `ServiceProviderUserDetailsResponseEntity` (`message`, `statusCode` 200, `data`)
- **Interface** (`service-provider-user.interface.ts`):
  - `ListServiceProviderUsersRequest = ListServiceProviderUsersQueryDto & { serviceProviderId: string }`, sent with `page`/`size` defaulted to 1/10 by the controller
  - `GetServiceProviderUserRequest = { serviceProviderId: string; id: string }`
  - both RPCs on `ServiceProviderUserServiceClient`
- **Swagger:** `ApiListServiceProviderUsersDocs()` and `ApiGetServiceProviderUserDocs()`. They must say:
  - main account only (for now)
  - only your users that aren't deleted, from **every** branch (not limited by branch), and the main account is never listed
  - `search` matches email or phone, and a phone can be typed as `05…` or `+9665…`
  - newest first
  - list: each user comes with their job roles and `allBranches`, but **not their branches**; get one user's details for those
  - details: the user comes with their job roles and branches, and `allBranches`. With `allBranches: true`, the user works in every branch, including ones opened later, and `branches` is empty. A branch with `active: false` is paused: it gives nothing (P006 rule 21) and must be removed before saving the user's branches (T020). Deleted branches aren't returned.

  Responses: 200; 400 (validation); 404 for the details (no such user among yours); 401/403.

### Microservice (backend_service_provider)

- **DTOs:**
  - `ListServiceProviderUsersDto { serviceProviderId; page; size; search? }`: ULID check as in `set-user-job-roles.dto.ts`; `page`/`size` are `IsInt` + `Min(1)`, and `size` is `Max(100)`; `search` is `@IsOptional() IsString`
  - `GetServiceProviderUserDto = PickType(SetUserJobRolesDto, ['serviceProviderId'])` + `id` (ULID), using `@nestjs/mapped-types`. `ListServiceProviderUsersDto` picks `serviceProviderId` the same way. `size` uses `validation.MIN_LIMIT` for its minimum, a key the gateway already had, copied to the microservice with `MIN_PAGE` and `SIZE_MAX` (built 2026-12-13)
- **RPC `GetServiceProviderUser`:**
  1. One query: `ServiceProviderUser` by `id` + `serviceProviderId` + `deletedAt IS NULL`, with LEFT JOINs `user.jobRoleLinks` → `roleLink.jobRole` (ON `jobRole.deletedAt IS NULL`) and `user.branchLinks` → `branchLink.branch` (ON `branch.deletedAt IS NULL`). Deleted roles and branches are excluded in ON, not WHERE, so the user isn't dropped. If the user is missing → `NotFoundException` `spUser.NOT_FOUND`.
  2. Return `toUserEntity(user)` + `jobRoles` (`id`, `nameAr`, `nameEn`, `nameUrd`) + `branches` (`id`, `name`, `active = disabledAt IS NULL`). Links whose role or branch wasn't joined are filtered out, and each list is sorted by link `createdAt` in code. Written inline in the method.
- **RPC `ListServiceProviderUsers`:**
  1. Query `ServiceProviderUser` where `serviceProviderId` + `deletedAt IS NULL`, with a LEFT JOIN `user.jobRoleLinks` → `roleLink.jobRole` (ON `jobRole.deletedAt IS NULL`). No branch join and no branch filter (P006 rules 23, 25).
  2. If `search` is sent and not empty after trimming: `(email ILIKE :s OR phoneNumber ILIKE :s)` with `%search%`. Email is stored in lower case (ERD decision 6), so `ILIKE` covers case. Phones are stored as `+9665…` (`normalizeSaPhone`), so when the search starts with `05`, drop the leading `0`, so that `0501…` matches `+966501…`.
  3. `orderBy user.createdAt DESC` only, `skip (page - 1) * size`, `take size`, and `getManyAndCount` for `total`, as `backend_auth/src/BranchEmployee.service.ts:149-159` does. No ORDER BY on the joined table: with skip/take it would enter TypeORM's page-of-users query and could count a user once per role.
  4. Return `{ items, total, page, size }`, each item `toUserEntity(user)` + `jobRoles`, filtered and sorted in code as in the details. Written inline in the method.
- No private helpers besides `toUserEntity()` (user, 2026-12-15).
- **Controllers:** `@GrpcMethod('ServiceProviderUserService', 'ListServiceProviderUsers')` with `spUser.LISTED`, and `@GrpcMethod('ServiceProviderUserService', 'GetServiceProviderUser')` with `spUser.FETCHED`. Both status 200.

### i18n keys

- `spUser.LISTED`, `spUser.FETCHED`: success messages (ar + en)
- `validation.MIN_PAGE`, `validation.SIZE_MAX`: new in `backend_service_provider/src/i18n/{ar,en}/validation.json`, with the gateway's wording (`backend_bf_connection/src/i18n/*/validation.json` already has them, checked 2026-12-13)
- Reused: `MUST_BE_INT`, `MUST_BE_STRING`, `INVALID_ULID`, which both services already have

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): new rule 25 (paged list searchable by email and phone; list and details show roles and branches) and an acceptance criterion; Open Question 7 closed (user, 2026-12-13). Rule 25 updated 2026-12-15: the list shows job roles only, the details show roles and branches.

## Changes after it was built (user, 2026-12-15)

- **Joins instead of a helper:** the roles (and, in the details, the branches) are now LEFT JOINed in the users query, inline in each method; the `findRolesAndBranches()` helper was removed. The user doesn't want small private helpers.
- **The list no longer returns branches**, only the details do (P006 rule 25 updated). Proto `ServiceProviderUserListItem`, service `IServiceProviderUserListItemEntity`, gateway `ServiceProviderUserListItemEntity`, and the list's Swagger text.
- The How above describes the code as it is now.
