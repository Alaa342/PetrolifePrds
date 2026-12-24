# T004 — Create and edit a job role

**Status:** Done
**Implements:** P001 rules 2–5, 9, 11; P003 rule 2; P004 rules 1, 4, 7
**Depends on:** T001
**Owning service:** backend_service_provider

## What

Two endpoints for the main account: create a job role, and edit one of its own job roles. Both take the role names (Arabic required, English and Urdu optional) and the selected sub-permissions, and both reject an invalid permission set with the same checks. Create and edit are one task because they share every rule.

## Why

- P001 rule 2: only the main account creates and edits roles.
- P001 rule 4 + ERD decision 14: Arabic name required, English and Urdu optional; each max 50, in its own script, unique per provider in its own language ignoring case; once set, a name can be changed but never removed.
- P001 rule 5 + P004 rule 7: the backend rejects an empty set, an unknown sub-permission, a break of the View rule or the Wallet Download rule, whoever calls it. It never fixes the set (ERD decision 13).
- P003 rule 2: only sub-permissions are saved.
- P001 rule 9: an edit applies immediately to users with the role; T008 reads permissions on every request, so nothing extra is needed here.

## How

### Database

No change. `nameEn` and `nameUrd` are nullable and `nameAr` is required (ERD decision 14). This was decided while building this task and first done by its own migration; since no migration had run yet, it was folded into T001's migration (see T001 Updates and the ERD change log). The entities in both services already have it.

### Gateway (backend_bf_connection)

- **Routes:** `POST /api/v1/dashboard/job-role`, `PATCH /api/v1/dashboard/job-role/:id`
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })`. The gateway adds `serviceProviderId = currentUser.id` (P001 rule 11).
- **Proto** (`job-role.proto`): RPCs `CreateJobRole`, `UpdateJobRole`, both returning `JobRoleResponse`.
  - `CreateJobRoleRequest`: `serviceProviderId`, `optional nameEn`, `nameAr`, `optional nameUrd`, `repeated subPermissionIds`
  - `UpdateJobRoleRequest`: `serviceProviderId`, `id`, `optional nameEn`, `optional nameAr`, `optional nameUrd`, `repeated subPermissionIds` (`[]` = not sent, keep the current set)
  - `JobRole`: `id`, `optional nameEn`, `nameAr`, `optional nameUrd`, `repeated subPermissionIds`, `createdAt`, `updatedAt`
- **DTOs** (one per file in `dto/`, with an `index.ts`; the shared name rules are in `dto/role-name.validator.ts`):
  - `CreateJobRoleDto`: `nameAr` required; `nameEn`, `nameUrd` optional; each trimmed, max 50, in its own script: English letters/digits/spaces; Arabic-script letters + `0-9` + `٠-٩` + spaces; Arabic-script letters + `0-9` + `۰-۹` + spaces. `subPermissionIds`: array, not empty, unique, each a ULID.
  - `UpdateJobRoleDto`: every field optional, but `@HasAtLeastOneProperty` (`validation.HAS_AT_LEAST_ONE_PROPERTY`) rejects a body with no field. A name can be changed, never removed: an empty name fails its script rule, and `nameAr: null` is rejected. Sending `subPermissionIds` replaces the whole set, so it can't be empty.
  - `JobRoleIdParamDto` (`id` ULID).
  - The controller forwards `{ ...body, id, serviceProviderId }`.
- **Response entity:** `JobRoleEntity { id, nameEn?, nameAr, nameUrd?, subPermissionIds: string[], createdAt, updatedAt }` and `JobRoleResponseEntity { message, statusCode, data }`.
- **Swagger:** main account only; send sub-permission IDs only (main permissions are never saved); the four rejection cases and the name rules; on edit, omit a field to keep it, at least one field must be sent, a name can't be removed, and sending `subPermissionIds` replaces the whole set.

### Microservice (backend_service_provider)

- **RPCs:** `JobRoleService.CreateJobRole`, `JobRoleService.UpdateJobRole`
- **DTOs:** the same name and `subPermissionIds` rules as the gateway. In the update DTO, `subPermissionIds` has no not-empty rule (`[]` = not sent). No at-least-one rule here: over gRPC `id`, `serviceProviderId` and `subPermissionIds` are always present, so it would always pass (the gateway enforces it).

**Permission-set check** (one private method, used by both RPCs):
1. Load the sent sub-permissions where the sub-permission and its main permission have `deletedAt IS NULL`. If fewer rows than distinct IDs → `BadRequestException` `jobRole.UNKNOWN_SUB_PERMISSION` (P001 rule 5, ERD §4).
2. For each main permission that has a `view` sub-permission in the catalog: if the set has any other sub-permission of that main but not its View → `BadRequestException` `jobRole.VIEW_REQUIRED` (P004 rules 1, 7). This covers Wallet too: since 2026-12-08 it has a View, so its tabs and `download_data` need `wallet.view`.
3. If the set has `wallet.download_data` and no `section` of `wallet` → `BadRequestException` `jobRole.WALLET_DOWNLOAD_NEEDS_TAB` (P004 rule 4).

**Name check** (used by both): for each name sent with a value, if a role of the same provider with `deletedAt IS NULL` (other than this one, on edit) has the same name ignoring case → `BadRequestException` `jobRole.NAME_EN_TAKEN` / `NAME_AR_TAKEN` / `NAME_URD_TAKEN`. The unique indexes from T001 are the backstop.

**Create:**
1. Permission-set check, name check.
2. In one transaction: insert the role (`createdById = serviceProviderId`), insert one `ServiceProviderJobRoleSubPermission` per sub-permission.
3. Return the role.

**Update:**
1. Load the role by `id` + `serviceProviderId` + `deletedAt IS NULL`; missing → `NotFoundException` `jobRole.NOT_FOUND` (P001 rule 11).
2. Name check for the names sent; permission-set check if `subPermissionIds` is not empty.
3. In one transaction: update the names sent (a name is only ever set, never cleared) and `updatedById = serviceProviderId`; if `subPermissionIds` was sent, hard-delete the role's rows and insert the new set (ERD §3.6).
4. Return the role with its current sub-permission IDs.

### i18n keys

- `jobRole.CREATED`, `jobRole.UPDATED`: success messages
- `jobRole.NOT_FOUND`
- `jobRole.UNKNOWN_SUB_PERMISSION`, `jobRole.VIEW_REQUIRED`, `jobRole.WALLET_DOWNLOAD_NEEDS_TAB`
- `jobRole.NAME_EN_TAKEN`, `jobRole.NAME_AR_TAKEN`, `jobRole.NAME_URD_TAKEN`
- validation (both services): `validation.ROLE_NAME_AR_REQUIRED`, `ROLE_NAME_MAX_LENGTH`, `ROLE_NAME_EN_INVALID`, `ROLE_NAME_AR_INVALID`, `ROLE_NAME_URD_INVALID`, `SUB_PERMISSIONS_MUST_BE_ARRAY`, `SUB_PERMISSIONS_REQUIRED`, `SUB_PERMISSIONS_UNIQUE`

## Decisions (2026-12-08)

- Allowed characters (was Open Question 1): each name in its own script, with digits and spaces.
- Only the **Arabic** name is required; English and Urdu are optional (nullable); the column change lives in T001's migration. (First recorded as "English required"; corrected by the user the same day.)
- On edit, an omitted field keeps its value, and once set, a name can be changed but never removed. (An earlier version let `null` remove the English or Urdu name through `clearNameEn` / `clearNameUrd` flags; the user dropped it the same day and the flags were removed.)
- An edit must send at least one field (`@HasAtLeastOneProperty` in the gateway DTO).
