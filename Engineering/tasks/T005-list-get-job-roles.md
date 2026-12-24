# T005 — List and get job roles

**Status:** Done
**Implements:** P001 rules 8, 11, 12, 13; P006 rule 10
**Depends on:** T001
**Owning service:** backend_service_provider

## What

Two endpoints for the main account: list its job roles, and get one job role with its names, status and selected sub-permissions (to fill the edit form). Both show the role's **status** (Active / Inactive); its column is created by T001's migration.

## Why

- P001 rule 8: when a role is opened for editing, its current names and permissions are already filled in.
- P001 rule 13: the list is the full list of roles that aren't deleted, Active and Inactive, with no paging or search; each role shows its names, status, number of permissions, number of users and creation date.
- P001 rule 12 + ERD decisions 19–20: a role has a status separate from the soft delete (`deletedAt`).
- P001 rule 11 and P006 rule 10: a provider sees and assigns only its own roles.

## How

### Database

No migration in this task. The `status` column on `ServiceProviderJobRole` (enum `sp_job_role_status_enum`: `active`, `inactive`; `NOT NULL DEFAULT 'active'`; ERD §3.5, decision 19) was decided while building this task and first done by its own migration; since no migration had run yet, it was folded into T001's migration (see T001 Updates and the ERD change log).
- Enum `SpJobRoleStatusEnum` in Auth (`src/Enums/ServiceProviderPermissionEnums.ts`) and in Service Provider (`src/common/Enums`); the column on both entities.
- Create (T004) sets `status = active` explicitly. Changing the status is T016.

### Gateway (backend_bf_connection)

- **Routes:** `GET /api/v1/dashboard/job-role`, `GET /api/v1/dashboard/job-role/:id`
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })`; the gateway adds `serviceProviderId = currentUser.id`.
- **Proto** (`job-role.proto`):
  - `GetJobRole(JobRoleIdRequest) returns (JobRoleResponse)`; `JobRoleIdRequest { serviceProviderId, id }`.
  - `ListJobRoles(ListJobRolesRequest) returns (ListJobRolesResponse)`; `ListJobRolesRequest { serviceProviderId }`; `ListJobRolesResponse { message, statusCode, repeated JobRoleListItem data }`.
  - `JobRoleListItem { id, optional nameEn, nameAr, optional nameUrd, status, subPermissionsCount, usersCount, createdAt }`.
  - `JobRole` (from T004) gains `status`.
- **DTOs:** `JobRoleIdParamDto` (from T004). The list takes no query parameters.
- **Response entities:** get reuses `JobRoleEntity` from T004, which gains `status`; `JobRoleListItemEntity` and `JobRoleListResponseEntity { message, statusCode, data: JobRoleListItemEntity[] }`.
- **Swagger:** main account only; only the caller's roles that aren't deleted, Active and Inactive; the full list, newest first; an inactive role grants nothing; `usersCount` > 0 means the role can't be deleted (T006).

### Microservice (backend_service_provider)

- **RPC `GetJobRole`:**
  1. Load the role by `id` + `serviceProviderId` + `deletedAt IS NULL`, with its sub-permission IDs; missing → `NotFoundException` `jobRole.NOT_FOUND`.
  2. Return it (same shape as create/update).
- **RPC `ListJobRoles`:**
  1. Load the provider's roles where `deletedAt IS NULL`, newest first, with the count of their `ServiceProviderJobRoleSubPermission` rows and of their `ServiceProviderUserJobRole` rows. A soft-deleted user's links are hard-deleted (ERD decision 12), so the user count only counts users that aren't deleted.
  2. Return them.

### i18n keys

- `jobRole.FETCHED`, `jobRole.LISTED`: success messages

## Decisions (2026-12-08)

- The list (was Open Question 1): full list, no search; fields: names, status, number of permissions, number of users, creation date.
- A role has a `status` column (Active / Inactive), separate from `deletedAt`, which stays the soft delete. Deleted roles are not listed.
- An inactive role grants nothing (T008), can't be newly assigned (T010), and its status is changed by its own endpoint (T016).
