# T020 — Set a sub-user's branches

**Status:** Done
**Implements:** P006 rules 17, 18, 19
**Depends on:** T010, T018, T019
**Owning service:** backend_service_provider

## What

An endpoint for the main account to change which branches a sub-user works in, after the user is created. The list sent replaces the user's current branches, the same way T010 sets job roles. It adds an RPC to `service-provider-user.proto` and a method to the existing `service-provider-user` module in both services, and reuses `ServiceProviderUserIdParamDto` and `spUser.NOT_FOUND` (T010) and `spUser.BRANCH_NOT_FOUND` plus the `BRANCH_IDS_*` validation keys (T019).

## Why

- P006 rule 19 (user, 2026-12-13): after creation, only the main account changes a user's branches, with its own action, the same way as job roles. No job role can allow it, so this endpoint is main-account only and T017 never opens it.
- P006 rule 17 (user, 2026-12-13): a user always keeps at least one branch, so `[]` is rejected.
- P006 rule 18 (user, 2026-12-13): every branch saved must be the provider's own and active (ERD decision 23). Unlike an Inactive job role (T010), a branch the user already has can't stay once it is paused: the main account removes it first.
- P006 rule 20, P005 rule 11: the branches limit where the user acts, so a change applies at once to what the user can reach.
- ERD §3.8, decision 21: links are hard-deleted, and saving replaces the list, as T010 does for roles (user, 2026-12-13, for roles).

## How

### Database

No change: the table comes from T018 (ERD §3.8).

### Gateway (backend_bf_connection)

- **Route:** `PUT /api/v1/dashboard/service-provider-user/:id/branches`, on `service-provider-user.controller.ts`.
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })` only. The gateway adds `serviceProviderId = currentUser.id` and `userId = id`. No `actorId`: only the main account calls it, so `createdById = serviceProviderId`.
- **Proto** (both copies identical):
  - `rpc SetUserBranches (SetUserBranchesRequest) returns (UserBranchesResponse);`
  - `SetUserBranchesRequest { serviceProviderId, userId, repeated branchIds }`
  - `UserBranches { userId, repeated branchIds }`
  - `UserBranchesResponse { message, statusCode, data }`
- **DTOs:** `SetUserBranchesDto { branchIds: string[] }` (`dto/set-user-branches.dto.ts`) = `PickType(CreateServiceProviderUserDto, ['branchIds'])`, so it has exactly T019's validators (built 2026-12-13; the microservice DTO likewise picks `serviceProviderId`/`userId` from `SetUserJobRolesDto` and `branchIds` from the create DTO): `IsArray` (`validation.BRANCH_IDS_MUST_BE_ARRAY`), `ArrayNotEmpty` (`validation.BRANCH_IDS_REQUIRED`), `ArrayUnique` (`validation.BRANCH_IDS_UNIQUE`), `IsULID({ each: true })`. Path: `ServiceProviderUserIdParamDto` (T010).
- **Response entity:** `UserBranchesEntity { userId, branchIds }` + `UserBranchesResponseEntity { message, statusCode, data }`, in a new `entities/user-branches.entity.ts`.
- **Interface:** `SetUserBranchesRequest = SetUserBranchesDto & { serviceProviderId: string; userId: string }`; `SetUserBranches` on `ServiceProviderUserServiceClient`.
- **Swagger:** `ApiSetUserBranchesDocs()`. It must say:
  - main account only
  - the list **replaces** the user's branches
  - your own active branches only
  - at least one: the last branch can't be removed
  - only your own **active** branches, even ones the user already has: a branch that has been paused must be removed from the list
  - the user then acts only in these branches

  Responses: 200; 400 (validation, an empty list, or a branch that isn't yours, is deleted or is paused); 404 (no such user among yours); 401/403.

### Microservice (backend_service_provider)

- **RPC:** `ServiceProviderUserService.SetUserBranches`, in one transaction, the same shape as `setUserJobRoles`:
1. Load the user by `id = userId` + `serviceProviderId` + `deletedAt IS NULL`, with `pessimistic_write`. If it's missing → `NotFoundException` `spUser.NOT_FOUND`.
2. Load the sent branches where `id IN branchIds` + `serviceProviderId` + `deletedAt IS NULL` + `disabledAt IS NULL`, with `pessimistic_read`. If fewer come back than were sent → `BadRequestException` `spUser.BRANCH_NOT_FOUND`. That is the same check and key as T019, and it applies to branches the user already has too (P006 rule 18).
3. Hard-delete all of the user's branch links and insert one row per branch sent, with `createdById = serviceProviderId`.
4. Return `{ userId, branchIds }`.
- **Controller:** `@GrpcMethod('ServiceProviderUserService', 'SetUserBranches')`, message `spUser.BRANCHES_UPDATED`, status 200.

### i18n keys

- `spUser.BRANCHES_UPDATED`: success message (ar + en)
- Reused: `spUser.NOT_FOUND` (T010), `spUser.BRANCH_NOT_FOUND` and `validation.BRANCH_IDS_*` (T019)

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rules 17–18 now say a user always keeps at least one branch and every branch saved must be active; 2 acceptance criteria; Open Questions 9–10 narrowed to what's still open (user, 2026-12-13).
- [ERD §3.8, §4](../Database/JobRolesAndPermissions/erd.md): at least one row always; how saving a user's branches works.
