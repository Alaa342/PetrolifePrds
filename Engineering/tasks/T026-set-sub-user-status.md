# T026 — Set a sub-user's status (Activate / Deactivate)

**Status:** Done
**Implements:** P006 rules 31–32
**Depends on:** T013, T014, T025
**Owning service:** backend_service_provider

## What

An endpoint that sets a sub-user **Active** or **Inactive**: `PATCH /api/v1/dashboard/service-provider-user/:id/status` with `{ "status": "active" | "inactive" }`. Setting a user Inactive also signs them out at once. In this task only the **main account** can call it; T017 opens it to sub-users with Users → Activate / Deactivate, own account included.

The user returned by every Users endpoint now also carries `status`: create, edit, list and details.

## Why

- P006 rule 31 (user, 2026-12-14): an Inactive user can't sign in and is refused on every request. The login and the per-request refusal are T007's job (Auth). This task also clears `sessionId`, so a token from before is refused even before Auth looks at the status (the same sign-out as a password change, T012).
- P006 rule 32 (user, 2026-12-14): the status has its **own action**, not the user edit (T012). Only the main account can call it; a sub-user never can, themselves included (user, 2026-12-14, updated the same day), so T017 doesn't open it. The endpoint needs no "not yourself" check, because the main account isn't a sub-user row.
- T016 (`setJobRoleStatus`, `backend_service_provider/src/modules/job-role/job-role.service.ts`) is the precedent: setting the status the record already has changes nothing and succeeds.
- ERD §3.2: `updatedById` is whoever changed the row (`actorId`).
- The user is locked `FOR UPDATE` in the transaction, as in T010, T012, T013 and T020, so a status change can't interleave with an edit or delete of the same user.
- The list and details (T014) show each user, so returning `status` there lets the main account see who is inactive. It is added once in the shared `toUserEntity()` mapper (T012) and the `ServiceProviderUser` / `ServiceProviderUserDetails` proto messages.

## How

### Database

No change here: the column comes from T025.

### Gateway (backend_bf_connection)

- **Route:** `PATCH /api/v1/dashboard/service-provider-user/:id/status`, on `service-provider-user.controller.ts`.
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })`. The gateway adds `serviceProviderId = currentUser.id`, `actorId = currentUser.id` and `id` from the path. T017 adds the sub-user side.
- **Proto** (`service-provider-user.proto`, both copies identical):
  - `SetServiceProviderUserStatusRequest { string serviceProviderId = 1; string actorId = 2; string id = 3; string status = 4; }`
  - `rpc SetServiceProviderUserStatus (SetServiceProviderUserStatusRequest) returns (ServiceProviderUserResponse);`
  - add `string status = 9;` to `ServiceProviderUser`, and `string status = 11;` to `ServiceProviderUserDetails`
- **DTOs:**
  - `SetServiceProviderUserStatusDto { status: 'active' | 'inactive' }` (`dto/set-service-provider-user-status.dto.ts`), with `@IsEnum(SpUserStatusEnum)` (`validation.USER_STATUS_INVALID`) and `@ApiProperty({ enum })`
  - path: `ServiceProviderUserIdParamDto` (T010)
- **Response entity:** the existing `ServiceProviderUserResponseEntity`. `ServiceProviderUserEntity` gets `status` (`@ApiProperty({ enum: ['active', 'inactive'] })`), so the list and details entities that extend it (T014) get it too.
- **Interface:** `SetServiceProviderUserStatusRequest = SetServiceProviderUserStatusDto & ActorRef & { id: string }`, and the RPC on `ServiceProviderUserServiceClient`.
- **Swagger:** `ApiSetServiceProviderUserStatusDocs()`. It must say:
  - main account only (for now; later also a user with Users → Activate / Deactivate, own account included)
  - Inactive = the user can't sign in and is signed out at once; Active = they can sign in again
  - setting the status they already have changes nothing

  Responses: 200; 400 (validation); 404 (no such user among yours); 401/403.

### Microservice (backend_service_provider)

- **DTO** `SetServiceProviderUserStatusDto` = `PickType(DeleteServiceProviderUserDto, ['serviceProviderId', 'actorId', 'id'])` + `status`, with `@IsEnum(SpUserStatusEnum)` (`validation.USER_STATUS_INVALID`).
- **RPC** `ServiceProviderUserService.SetServiceProviderUserStatus`, in one transaction:
  1. Load the user by `id` + `serviceProviderId` + `deletedAt IS NULL`, with `pessimistic_write`. If it's missing → `NotFoundException` `spUser.NOT_FOUND`.
  2. If `status` differs from the user's:
     - set it and `updatedById = actorId`
     - when it becomes `inactive`, also set `sessionId = null`
     - save
  3. Return `toUserEntity(user)`.
- **Controller:** `@GrpcMethod('ServiceProviderUserService', 'SetServiceProviderUserStatus')`, message `spUser.STATUS_UPDATED`, status 200.
- **`toUserEntity()`:** add `status`. The list and details helper picks it up through it.

### i18n keys

- `spUser.STATUS_UPDATED`: success message (ar + en)
- `validation.USER_STATUS_INVALID`: "Status must be active or inactive" (both services, ar + en)

## Docs updated

- See [T025](T025-sub-user-status-and-permission.md): P006 rules 31–32, P002 and ERD decision 30 were added together for this feature.
