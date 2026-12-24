# T013 — Delete a sub-user

**Status:** Done
**Implements:** P006 rules 6, 8; P002 (Users → Delete); ERD decisions 5, 12, 24
**Depends on:** T010, T011, T018
**Owning service:** backend_service_provider
**Last groomed:** 2026-12-13

## What

An endpoint that soft-deletes a sub-user and, in the same transaction, removes all their **job-role links and branch links**. In this task only the **main account** can call it. Letting a sub-user with Users → Delete call it, and the "deleting yourself" rule that only applies then (P006 Open Question 6), are T017 (user, 2026-12-08: build the main-account side of the Users endpoints first).

Nothing of it is built yet. It adds one RPC to `service-provider-user.proto` and one method to the existing `service-provider-user` module in both services. It reuses:
- `ServiceProviderUserIdParamDto` and `spUser.NOT_FOUND` (T010)
- the `SuccessResponse` message of `common.proto`, which T006's `DeleteJobRole` already returns

## Why

- P002 lists Delete under Users; P006 rule 8 keeps it as listed.
- P006 rule 6: the main account can't be deleted by another user. It isn't a `ServiceProviderUser` row, so this endpoint can't reach it (ERD §4).
- ERD decision 5: sub-users are soft-deleted (`deletedAt`, `deletedById`), and the junction tables are hard-deleted.
- ERD decision 12: the user's `ServiceProviderUserJobRole` rows are hard-deleted in the same transaction. That also keeps T006's "role has no users" check true, because every link left belongs to a live user (`job-role.service.ts:138`).
- ERD decision 24: the user's `ServiceProviderUserBranch` rows (T018) are hard-deleted in the same transaction. The `allBranches` flag (T021) is a column on the user row and stays with the soft-deleted row.
- ERD §3.2: `deletedById` is whoever deletes. That is `actorId`: the main account now, a sub-user after T017.
- The user is loaded with `FOR UPDATE` inside the transaction, as `setUserJobRoles` (T010), `updateServiceProviderUser` (T012) and `setUserBranches` (T020) do in `backend_service_provider/src/modules/service-provider-user/service-provider-user.service.ts`. So a delete and a concurrent save or edit of the same user wait for each other, and none of them writes to a user that was just deleted.

## How

### Database

No change: checked ERD §3.2, §3.7, §3.8 and the mirror entities `ServiceProviderUser.schema.ts`, `ServiceProviderUserJobRole.schema.ts`, `ServiceProviderUserBranch.schema.ts` in `backend_service_provider/src/database/schema/`.

### Gateway (backend_bf_connection)

- **Route:** `DELETE /api/v1/dashboard/service-provider-user/:id`, on `src/Modules/ServiceProvider/service-provider-user/service-provider-user.controller.ts`.
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })`. The gateway adds `serviceProviderId = currentUser.id`, `actorId = currentUser.id` and `id` from the path. T017 later adds the sub-user type, `@SpPermission('users.delete')` and `@ServiceProviderId()`.
- **Proto** (`service-provider-user.proto`, both copies identical):
  - add `import "common.proto";` at the top, as `job-role.proto` does. The gateway's `SERVICE_PROVIDER_PACKAGE` client already resolves it through `includeDirs` = `src/Proto/ServiceProvider`, which holds `common.proto`.
  - `DeleteServiceProviderUserRequest { string serviceProviderId = 1; string actorId = 2; string id = 3; }`
  - `rpc DeleteServiceProviderUser (DeleteServiceProviderUserRequest) returns (SuccessResponse);`
- **DTOs:** `ServiceProviderUserIdParamDto` (T010). There's no body.
- **Response entity:** `ServiceProviderUserDeletedResponseEntity { success, statusCode, message }` in `entities/service-provider-user.entity.ts`, the same shape as `JobRoleDeletedResponseEntity` (`job-role/entities/job-role.entity.ts:82`).
- **Interface:** `DeleteServiceProviderUserRequest = ActorRef & { id: string }`; `DeleteServiceProviderUser(request, metadata): Observable<ServiceProviderUserDeletedResponseEntity>` on `ServiceProviderUserServiceClient`.
- **Swagger:** `ApiDeleteServiceProviderUserDocs()`, reusing `LANGUAGE_HEADER` and `AUTH_ERRORS`. It must say:
  - main account only (for now)
  - the user disappears from the list, and their job roles and branches are removed
  - their email and phone become free for a new user (P006 rule 15: deleted users don't count)
  - once sub-user login exists (T007), they are signed out

  Responses: 200; 400 (invalid ID); 404 (no such user among yours); 401/403.

### Microservice (backend_service_provider)

- **DTO:** `DeleteServiceProviderUserDto = PickType(CreateServiceProviderUserDto, ['serviceProviderId', 'actorId'])` + `id` (ULID: `Length(26, 26)` + `Matches(ULID_PATTERN)` with `validation.INVALID_ULID`), in `dto/delete-service-provider-user.dto.ts`, using `@nestjs/mapped-types`.
- **RPC:** `ServiceProviderUserService.DeleteServiceProviderUser`, in one `dataSource.transaction(...)`:
  1. Load the user by `id` + `serviceProviderId` + `deletedAt IS NULL`, with `lock: { mode: 'pessimistic_write' }`. If it's missing → `NotFoundException` `spUser.NOT_FOUND`.
  2. Hard-delete the user's `ServiceProviderUserJobRole` rows (ERD decision 12) and `ServiceProviderUserBranch` rows (ERD decision 24).
  3. Set `deletedAt = new Date()` and `deletedById = actorId`, and save.
- **Controller:** `@GrpcMethod('ServiceProviderUserService', 'DeleteServiceProviderUser')` returns `SuccessResponse({ statusCode: 200, message: spUser.DELETED })` with no data, as `deleteJobRole` does (`job-role.controller.ts:78-84`).
- Signing out: Auth's sub-user lookup skips deleted sub-users (T007), so once login exists the user's token is refused from the next request.

### i18n keys

- `spUser.DELETED`: success message (ar + en)
