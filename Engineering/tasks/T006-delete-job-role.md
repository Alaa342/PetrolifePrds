# T006 — Delete a job role

**Status:** Done
**Implements:** P001 rules 2, 10, 11
**Depends on:** T001
**Owning service:** backend_service_provider
**Last groomed:** 2026-12-08

## What

An endpoint for the main account to delete one of its job roles. It works only if no user has the role, and then soft-deletes it. Most of the pieces already exist from T004/T005/T016 and are reused: the `JobRoleIdRequest` proto message, `JobRoleIdDto` and `findOwnedRole()` in the microservice, `JobRoleIdParamDto` and the `JobRoleIdRequest` type in the gateway.

## Why

- P001 rule 10: a role can be deleted only if no users have it; otherwise deleting fails with an error asking to move those users to another role first. The rule has no exception for status, so it applies to an Inactive role too: an inactive role stays assigned to its users (ERD decision 20).
- P001 rule 2: only the main account deletes roles. P001 rule 11: only its own roles.
- ERD decision 5: job roles are soft-deleted (`deletedAt`); the uniqueness indexes only cover rows that aren't deleted, so a deleted role's names become free again. ERD decision 15: `deletedById` points to `service_provider.id`.
- ERD §3.6: the role's `ServiceProviderJobRoleSubPermission` rows stay; the soft delete happens on the role only.
- ERD §4: the "no users" check is the app's job, so it must not race with an assignment (T010).

## How

### Database

No change: checked ERD §3.5 and `backend_auth/src/DataBase_Schema/ServiceProviderJobRole.ts` (`deletedAt`, `deletedById` exist; `status` doesn't affect deleting).

### Gateway (backend_bf_connection)

- **Route:** `DELETE /api/v1/dashboard/job-role/:id`
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })` on the method, like the other methods of `job-role.controller.ts`; the gateway adds `serviceProviderId = currentUser.id`.
- **Proto** (`job-role.proto`, both copies): `rpc DeleteJobRole (JobRoleIdRequest) returns (SuccessResponse)`. `JobRoleIdRequest` already exists (T005); `SuccessResponse { success, statusCode, message }` is in `common.proto` (the same one `deletePackage` returns), so `job-role.proto` gets `import "common.proto";`. The gateway's Service Provider client already loads `package.proto`, which imports `common.proto`; no change to `client.module.ts`.
- **DTOs:** `JobRoleIdParamDto` (exists, `dto/job-role-id-param.dto.ts`). No body.
- **Response entity:** `JobRoleDeletedResponseEntity { success, statusCode, message }` in `entities/job-role.entity.ts`.
- **Interface:** `DeleteJobRole(request: JobRoleIdRequest, metadata)` → `Observable<JobRoleDeletedResponseEntity>`, reusing the existing `JobRoleIdRequest` type.
- **Swagger:** main account only, one of its own roles; fails (400) while any user has the role, Active or Inactive, and the front end should tell the main account to move those users to another role first; the list (`GET /api/v1/dashboard/job-role`) shows `usersCount`, and only a role with `usersCount = 0` can be deleted; 404 when the role isn't one of the caller's roles or is already deleted; deleting is not the same as setting it Inactive (`PATCH /:id/status`).

### Microservice (backend_service_provider)

- **RPC:** `JobRoleService.DeleteJobRole`, payload `JobRoleIdDto` (exists).
1. In one transaction, load the role by `id` + `serviceProviderId` + `deletedAt IS NULL` with a `pessimistic_write` lock (`SELECT … FOR UPDATE`); missing → `NotFoundException` `jobRole.NOT_FOUND`. The lock stops a concurrent assignment (T010) from adding a user between the check and the delete. `findOwnedRole()` doesn't lock, so this one load is written inline.
2. If any `ServiceProviderUserJobRole` row has this `jobRoleId` → `BadRequestException` `jobRole.HAS_USERS` (P001 rule 10). Soft-deleted users' links are already hard-deleted (ERD decision 12), so every row is a live user.
3. Set `deletedAt = now()` and `deletedById = serviceProviderId`; save.
4. Return `SuccessResponse` with `jobRole.DELETED`.

### i18n keys

- `jobRole.DELETED`: success message (both languages)
- `jobRole.HAS_USERS`: "This role is assigned to users. Move them to another role first." (P001 rule 10; both languages)
