# T010 — Assign and remove a sub-user's job roles

**Status:** Done
**Implements:** P006 rules 1–4, 10–13; P001 rule 11
**Depends on:** T001, T011
**Owning service:** backend_service_provider
**Last groomed:** 2026-12-13

## What

An endpoint for the main account to set the exact list of job roles a sub-user has. The list sent replaces the user's current one, so the same call assigns roles, removes roles, or removes all of them (`[]`). Nothing of it is built yet. It adds to what T011 built:
- `service-provider-user.proto`: both copies, already in the service's `proto/index.proto` and in the gateway's `SERVICE_PROVIDER_PACKAGE` client
- the microservice module `backend_service_provider/src/modules/service-provider-user/`
- the gateway controller on `api/v1/dashboard/service-provider-user`
- `spUser.json`

It also creates two pieces that T012, T013 and T014 share: `ServiceProviderUserIdParamDto` and `spUser.NOT_FOUND`. Whichever of these tasks is built first creates them, and the others reuse them.

## Why

- P006 rules 1–2: permissions come only through job roles. A user can have zero, one or many.
- P006 rules 3–4: only the main account assigns and removes roles, and no job role can allow it. T017 opens the other Users endpoints to sub-users, never this one. T009 (line 34) keeps this endpoint role-only. That covers the P006 acceptance criterion "a user with every Users permission tries to assign a role → refused with the generic message"; the refusal message itself comes from T009.
- P006 rule 10, P001 rule 11: only the same provider's roles can be assigned. ERD decision 18: the backend checks this, because the link table has no `serviceProviderId`.
- P006 rule 13, ERD decisions 19–20: only **active** roles can be newly assigned. A role the user already has may stay even if it is inactive.
- P006 rules 11–12: the change applies immediately, because T008 reads permissions on every request. `[]` removes every role, and the user then sees only the Dashboard.
- ERD decision 15, §3.7: `createdById` on a link is the main account (`service_provider.id`).
- Saving replaces all of the user's links: every current link is hard-deleted and one row is inserted per role sent, the same way §3.6 saves a role's permissions. Roles the user keeps get a new row (user, 2026-12-13).
- ERD §4 + T006: the "role has no users" check and this assignment must not race. `deleteJobRole` (T006) locks the role row `FOR UPDATE` while it checks and soft-deletes (`backend_service_provider/src/modules/job-role/job-role.service.ts:126-147`). This task reads the roles with a shared lock, so the two wait for each other.

## How

### Database

No change: checked ERD §3.7, `backend_auth/src/DataBase_Schema/ServiceProviderUserJobRole.ts` and the mirror `backend_service_provider/src/database/schema/ServiceProviderUserJobRole.schema.ts`. The table has `UNIQUE (userId, jobRoleId)` and `createdById` → `service_provider.id`.

### Gateway (backend_bf_connection)

- **Route:** `PUT /api/v1/dashboard/service-provider-user/:id/job-roles`, added to the existing `src/Modules/ServiceProvider/service-provider-user/service-provider-user.controller.ts`. Use the same shape as `createServiceProviderUser` there: `firstValueFrom` + `@GrpcMetaData() metadata`.
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })` on the method, and nothing else: no `@SpPermission`, and never opened to sub-users (P006 rule 4). The gateway adds `serviceProviderId = currentUser.id` and `userId = id` from the path. Unlike T011's `ActorRef`, it sends no `actorId`, because only the main account assigns (ERD decision 15).
- **Proto** (`src/Proto/ServiceProvider/service-provider-user.proto` and `backend_service_provider/proto/service-provider-user.proto`, kept identical):
  - `rpc SetUserJobRoles (SetUserJobRolesRequest) returns (UserJobRolesResponse);`
  - `SetUserJobRolesRequest { string serviceProviderId = 1; string userId = 2; repeated string jobRoleIds = 3; }`. The whole list is always sent, so `[]` means "no roles". An empty repeated field reaches the service as `[]` only because both loaders set `defaults: true` (`backend_service_provider/src/main.ts:22`, `src/Modules/client.module.ts`). Keep that option.
  - `UserJobRoles { string userId = 1; repeated string jobRoleIds = 2; }`
  - `UserJobRolesResponse { string message = 1; int32 statusCode = 2; UserJobRoles data = 3; }`
- **DTOs** (`service-provider-user/dto/`, one per file, exported from `dto/index.ts`), with class-validator and `@ApiProperty` on the same class:
  - `SetUserJobRolesDto { jobRoleIds: string[] }`. Validators:
    - `@IsArray` (`validation.JOB_ROLE_IDS_MUST_BE_ARRAY`). No `@ArrayNotEmpty`: `[]` is valid.
    - `@ArrayUnique` (`validation.JOB_ROLE_IDS_UNIQUE`)
    - `@IsULID({ each: true, message: validation.INVALID_ULID })`, as `job-role/dto/create-job-role.dto.ts:35` does
    - `@ApiProperty({ type: [String] })`, with a description saying the list replaces the user's roles
  - `ServiceProviderUserIdParamDto { id }`, validated with `@IsULID` (`validation.INVALID_ULID`), the same shape as `job-role/dto/job-role-id-param.dto.ts`. T012, T013 and T014 reuse it.
- **Response entities:** a new file, `service-provider-user/entities/user-job-roles.entity.ts`:
  - `UserJobRolesEntity { userId; jobRoleIds: string[] }`
  - `UserJobRolesResponseEntity { message; statusCode (example 200); data: UserJobRolesEntity }`
- **Interface** (`src/Common/Interfaces/ServiceProvider/service-provider-user.interface.ts`):
  - `SetUserJobRolesRequest = SetUserJobRolesDto & { serviceProviderId: string; userId: string }`
  - `SetUserJobRoles(request, metadata): Observable<UserJobRolesResponseEntity>` on `ServiceProviderUserServiceClient`
- **Swagger:** `ApiSetUserJobRolesDocs()` in `src/Common/swagger/ServiceProviderUser/service-provider-user.swagger.ts`, reusing `LANGUAGE_HEADER` and `AUTH_ERRORS` there. The description must say:
  - main account only
  - the list **replaces** the user's roles, so send every role the user should have
  - `[]` removes all roles, and the user then sees only the empty Dashboard
  - only your own roles can be sent
  - a role the user doesn't have yet must be Active; a role they already have may stay even if Inactive

  Responses: 200 (`UserJobRolesResponseEntity`); 400 (unknown, deleted or another provider's role, an inactive new role, or a validation error); 404 (no such user among yours); 401/403.

### Microservice (backend_service_provider)

- **DTO** `SetUserJobRolesDto` (`src/modules/service-provider-user/dto/set-user-job-roles.dto.ts`, exported from `dto/index.ts`):
  - `serviceProviderId` and `userId`: ULIDs, `Length(26, 26)` + `Matches(ULID_PATTERN)` with `validation.INVALID_ULID`, as in `create-service-provider-user.dto.ts`
  - `jobRoleIds`: `IsArray` (`validation.JOB_ROLE_IDS_MUST_BE_ARRAY`), `ArrayUnique` (`validation.JOB_ROLE_IDS_UNIQUE`), and the same `Length` + `Matches` with `{ each: true }`. May be `[]`.
- **Response type:** add `IUserJobRolesEntity { userId: string; jobRoleIds: string[] }` to `entities/service-provider-user.entity.ts`.
- **RPC:** `ServiceProviderUserService.SetUserJobRoles`, in `service-provider-user.service.ts`. The whole flow runs in **one** `dataSource.transaction(...)`:
  1. Load the `ServiceProviderUser` by `id = userId` + `serviceProviderId` + `deletedAt IS NULL`, with `lock: { mode: 'pessimistic_write' }` (`FOR UPDATE`). If it's missing → `NotFoundException` `spUser.NOT_FOUND`. The lock stops a concurrent save of this user's roles, or a delete of the user (T013), from interleaving.
  2. Read the `jobRoleId`s of the user's current `ServiceProviderUserJobRole` rows.
  3. If `jobRoleIds` isn't empty, load those `ServiceProviderJobRole` rows where `id IN jobRoleIds` + `serviceProviderId` matches + `deletedAt IS NULL`, with `lock: { mode: 'pessimistic_read' }` (`FOR SHARE`). If fewer come back than were sent → `BadRequestException` `spUser.JOB_ROLE_NOT_FOUND` (P006 rule 10). The DTO's `ArrayUnique` makes that count check exact. The shared lock waits for a role delete in progress (T006); once that delete commits, the role no longer matches and is reported as not found.
  4. Among the sent roles the user **doesn't already have** (from step 2), any with `status = SpJobRoleStatusEnum.Inactive` (`src/common/Enums`) → `BadRequestException` `spUser.JOB_ROLE_INACTIVE` (P006 rule 13). An inactive role the user already has passes.
  5. Hard-delete **all** of the user's `ServiceProviderUserJobRole` rows, then insert one row per role in `jobRoleIds` with `createdById = serviceProviderId` (ERD decision 15). Roles the user keeps are re-inserted with a new `id` and `createdAt` (user, 2026-12-13). With `[]`, only the delete runs.
  6. Return `{ userId, jobRoleIds }`.
- **Controller:** `@GrpcMethod('ServiceProviderUserService', 'SetUserJobRoles')` returns `SuccessResponse({ data, statusCode: 200, message: spUser.JOB_ROLES_UPDATED })`.

### i18n keys

- `spUser.JOB_ROLES_UPDATED`: success message
- `spUser.NOT_FOUND`: no such user among yours. T012, T013 and T014 reuse it.
- `spUser.JOB_ROLE_NOT_FOUND`: one or more roles don't exist, are deleted, or belong to another provider
- `spUser.JOB_ROLE_INACTIVE`: an inactive role can't be newly assigned
- `validation.JOB_ROLE_IDS_MUST_BE_ARRAY`, `validation.JOB_ROLE_IDS_UNIQUE`: in both services' `src/i18n/{ar,en}/validation.json`

## Docs updated

- [ERD §3.7](../Database/JobRolesAndPermissions/erd.md): saving a user's roles replaces all of their links (delete all, insert the list sent), like §3.6 (user, 2026-12-13).
