# T003 — Get the permission catalog for the role form

**Status:** Done
**Implements:** P002 (acceptance criteria 1–2), P001 rule 3
**Depends on:** T001
**Owning service:** backend_service_provider

## What

An endpoint that returns the permission catalog: every main permission that isn't deleted, each with its sub-permissions that aren't deleted, with code, kind and labels in three languages. The front end uses it to draw the permission picker of the job role form.

## Why

- P001 rule 3: a role's permissions are chosen from the catalog in P002.
- P002 acceptance criteria: the form shows all 11 main permissions, each with exactly its sub-permissions, labelled in English, Arabic and Urdu; Dashboard and Reports have no View.
- ERD decision 17: the display order is the front end's, so the API doesn't promise an order.

## How

### Database

No change (tables from T001; rows from T002).

### Gateway (backend_bf_connection)

- **Route:** `GET /api/v1/dashboard/job-role/permissions`
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })`. Only the main account opens the role form (P001 rule 2). Sub-users have their own user type (T007), so they are refused by the role check.
- **Proto:** new file `job-role.proto` (package `service_provider`, service `JobRoleService`), registered in the Service Provider client in `src/Modules/client.module.ts` (root CLAUDE.md: the gateway loads only the proto files registered there). RPC `GetPermissionCatalog(GetPermissionCatalogRequest) returns (PermissionCatalogResponse)`, where the request message has no fields.
- **DTOs:** none (no input).
- **Response entity:** `PermissionCatalogResponseEntity { message, statusCode, data: MainPermissionEntity[] }`
  - `MainPermissionEntity`: `id`, `code`, `nameEn`, `nameAr`, `nameUrd`, `subPermissions: SubPermissionEntity[]`
  - `SubPermissionEntity`: `id`, `code`, `kind` (`view` | `section` | `action`), `nameEn`, `nameAr`, `nameUrd`
- **Swagger:** main account only; returns the whole catalog in one call; `kind` drives the View rule (P004), and only `id`s of sub-permissions are sent when saving a role (P003 rule 2); no ordering is guaranteed.

### Microservice (backend_service_provider)

New module `src/modules/job-role/` (proto `proto/job-role.proto`, imported from `proto/index.proto`).

- **RPC:** `JobRoleService.GetPermissionCatalog`
1. Load main permissions where `deletedAt IS NULL`, with their sub-permissions where `deletedAt IS NULL`.
2. Return them mapped to the response shape.

### i18n keys

- `jobRole.CATALOG_FETCHED`: success message
