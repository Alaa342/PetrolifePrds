# T001 — Job roles and permissions: database tables

**Status:** Done
**Implements:** ERD (all tables), P001–P006 (storage)
**Depends on:** none
**Owning service:** backend_auth (entities + migration); mirror entities in backend_service_provider

## What

Create the six tables of the job roles feature in the shared schema: the sub-users, the two permission-catalog tables, the job roles, and the two link tables. After this task the tables, constraints and indexes exist, and `backend_service_provider` can read and write them through mirror entities. No endpoint is added.

## Why

Every other task in this feature reads or writes these tables. Sub-users, job roles and the permission catalog are new data (ERD decisions 1–3), and all schema changes go through Auth (Architecture §4).

## How

### Database

New master entities in `backend_auth/src/DataBase_Schema/`, exported from its `index.ts`, exactly as specified in the ERD:

| Entity file | ERD section |
|---|---|
| `ServiceProviderUser.ts` | §3.2 |
| `ServiceProviderMainPermission.ts` | §3.3 |
| `ServiceProviderSubPermission.ts` (enum `sp_sub_permission_kind_enum`: `view`, `section`, `action`) | §3.4 |
| `ServiceProviderJobRole.ts` (enum `sp_job_role_status_enum`: `active`, `inactive`) | §3.5 |
| `ServiceProviderJobRoleSubPermission.ts` | §3.6 |
| `ServiceProviderUserJobRole.ts` | §3.7 |

- IDs `varchar(26)` ULID, timestamps `timestamptz` (ERD decision 8).
- Soft delete is a plain nullable `timestamptz` `deletedAt` column, the same style as `backend_auth/src/DataBase_Schema/ServiceProvider.ts`, with partial indexes `WHERE "deletedAt" IS NULL`.
- Audit columns `createdById` / `updatedById` / `deletedById` as in ERD decision 15: FKs to `service_provider.id` on `ServiceProviderJobRole` and `ServiceProviderUserJobRole`; **no FK** on `ServiceProviderUser`.
- `ServiceProviderJobRole` names: `nameAr` required; `nameEn` and `nameUrd` nullable (ERD decision 14).
- `ServiceProviderJobRole.status`: enum `sp_job_role_status_enum`, `NOT NULL DEFAULT 'active'`, separate from the soft delete (ERD decisions 19–20).
- The three case-insensitive name indexes on `ServiceProviderJobRole` (`lower("nameEn")`, `lower("nameAr")`, `lower("nameUrd")`) are written by hand in the migration (ERD §3.5). NULL names never collide: PostgreSQL treats NULLs as distinct.
- `ServiceProviderUserJobRole` has no `serviceProviderId` (ERD decision 18).
- One Auth migration (`1795800000000-CreateServiceProviderJobRoles.ts`) creates all six tables, both enums, the FKs and the indexes. It inserts **no** catalog rows: that is T002.

Mirror entities in `backend_service_provider/src/database/schema/` for all six tables, exported from its `index.ts` and added to the entity list in `app.module.ts`. Not to `data-source.ts` (root CLAUDE.md: migration tooling outside Auth is not used).

### Gateway (backend_bf_connection)

No change.

### Microservice

No RPC. Only the mirror entities above.

### i18n keys

None.

## Updates (2026-12-08)

The migration had not run anywhere yet, so later schema decisions were folded into this task's migration instead of new ones. The full list is in the ERD change log.

- `ServiceProviderJobRole.nameEn` / `nameUrd` became nullable and `nameAr` stays required (decided while building T004; first done by a separate migration, now part of this one).
- `ServiceProviderJobRole.status` (`sp_job_role_status_enum`, default `active`) added (decided while building T005; first done by a separate migration, now part of this one).
