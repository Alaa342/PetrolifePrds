# T016 — Activate or deactivate a job role

**Status:** Done
**Implements:** P001 rule 12; P005 rules 1, 9
**Depends on:** T005 (get-role response shape)
**Owning service:** backend_service_provider

## What

An endpoint for the main account to set one of its job roles to Active or Inactive. An inactive role stays in the list and stays assigned to its users, but grants nothing until it is Active again.

## Why

- P001 rule 12 + ERD decisions 19–20: a role has a status separate from the soft delete; an inactive role grants nothing.
- User decision 2026-12-08: the status changes through its own endpoint, not the edit endpoint (T004).
- P005 rule 9: the change applies immediately; T008 reads permissions on every request and skips inactive roles (ERD §5), so nothing extra is needed here.

## How

### Database

No change (the `status` column comes from T001's migration).

### Gateway (backend_bf_connection)

- **Route:** `PATCH /api/v1/dashboard/job-role/:id/status`
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })`. The gateway adds `serviceProviderId = currentUser.id` (P001 rule 11).
- **Proto** (`job-role.proto`): RPC `SetJobRoleStatus(SetJobRoleStatusRequest) returns (JobRoleResponse)`; request `{ serviceProviderId, id, status }`.
- **DTOs:** `SetJobRoleStatusDto { status }` (`active` | `inactive`, required); `JobRoleIdParamDto` (from T004).
- **Response entity:** `JobRoleResponseEntity` (from T004, with `status` from T005).
- **Swagger:** main account only; inactive = the role's users lose its permissions immediately but keep it assigned, and it can't be newly assigned (T010); setting the status it already has succeeds and changes nothing.

### Microservice (backend_service_provider)

- **RPC:** `JobRoleService.SetJobRoleStatus`
1. Load the role by `id` + `serviceProviderId` + `deletedAt IS NULL`; missing → `NotFoundException` `jobRole.NOT_FOUND`.
2. Set `status` and `updatedById = serviceProviderId`; save.
3. Return the role (same shape as get, T005).

### i18n keys

- `jobRole.STATUS_UPDATED`: success message
- validation: `validation.ROLE_STATUS_INVALID` (both services)
