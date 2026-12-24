# T018 — Create the sub-user ↔ branch table

**Status:** Done
**Implements:** P006 rules 17–20 (the storage); ERD §3.8, decisions 21–24
**Depends on:** T001
**Owning service:** backend_auth (schema); backend_service_provider (mirror entities)

## What

A new table, `ServiceProviderUserBranch`, that links a service-provider sub-user to the branches they work in (many-to-many). After this task, the table exists in the database, Auth has its master entity, and `backend_service_provider` has mirror entities for it and for the existing `Branch` table, so that T019 and T020 can check branches and write links. No endpoint is added.

## Why

- P006 rule 17 (user, 2026-12-13): every sub-user works in at least one branch, and can have many.
- P006 rule 20, P005 rule 11: branches say where a user can act. Each feature that filters a sub-user's data by branch reads this table.
- ERD decision 21: a new junction table; `BranchEmployeeBranches` is not reused, because it belongs to branch employees and allows only one manager per branch (`backend_auth/src/DataBase_Schema/BranchEmployeeBranch.ts`).
- ERD decision 23 + P006 rule 18: the backend checks that each branch belongs to the same provider and is active (`deletedAt IS NULL AND disabledAt IS NULL`), so `backend_service_provider` needs to read `Branch`. Architecture §4: microservices read other areas' data from the shared DB through mirror entities and never call each other.
- Architecture §4, CLAUDE.md: every migration lives in `backend_auth`. ERD §8: T001's migrations were committed on 2026-12-13, so this table gets a **new** migration and the old ones aren't edited.

## How

### Database

New table `ServiceProviderUserBranch`, as in ERD §3.8:

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | `varchar(26)` | no | PK, ULID (`@BeforeInsert` like `ServiceProviderUserJobRole`) |
| `userId` | `varchar(26)` | no | FK → `ServiceProviderUser.id` |
| `branchId` | `varchar(26)` | no | FK → `Branch.id` |
| `createdById` | `varchar(26)` | no | No FK (decision 22) |
| `createdAt` | `timestamptz` | no | `@CreateDateColumn` |

- `UNIQUE (userId, branchId)`, `INDEX (branchId)`
- No `deletedAt`: rows are hard-deleted (decision 21)

**backend_auth:**
- Master entity `src/DataBase_Schema/ServiceProviderUserBranch.ts`, shaped like `ServiceProviderUserJobRole.ts`, with `@ManyToOne` to `ServiceProviderUser` and to `Branch`.
- Add `@OneToMany(() => ServiceProviderUserBranch, (link) => link.user) branchLinks` to `ServiceProviderUser.ts`, beside `jobRoleLinks`.
- Export it from `src/DataBase_Schema/index.ts`, and register it in `src/Auth.module.ts` (the import list and the TypeORM `entities` list, next to `ServiceProviderUserJobRole`). `src/data-source.ts` picks it up from the `DataBase_Schema` folder glob.
- A **new** migration, `src/migrations/1795820000000-CreateServiceProviderUserBranch.ts`, with only this table, its two FKs (`userId` → `ServiceProviderUser`, `branchId` → `Branch`), the unique index and the `branchId` index. It was written by hand in the same style as T001's migration, because no database was reachable to run `migration:generate` (built 2026-12-13). **It has not been run yet:** run `npm run migration:run` in `backend_auth` against the dev database.

**backend_service_provider (mirror entities, `synchronize: false`, no migration):**
- `src/database/schema/ServiceProviderUserBranch.schema.ts`: a mirror of the Auth entity.
- `src/database/schema/Branch.schema.ts`: a mirror of `Branch` with only the columns this service reads: `id`, `serviceProviderId`, `deletedAt`, `disabledAt`. They are `timestamp` (not `timestamptz`) in the master `backend_auth/src/DataBase_Schema/Branch.ts`.
- Add `branchLinks` to the `ServiceProviderUser.schema.ts` mirror.
- Export both from `src/database/schema/index.ts`, and register both in `src/app.module.ts` (the import and the `entities` list, next to `ServiceProviderUserJobRole`).
- Other services: none maps `ServiceProviderUser`, so none needs this mirror. `backend_dashboard` keeps owning `Branch` unchanged.

### Gateway (backend_bf_connection)

No change.

### Microservice (backend_service_provider)

Only the mirror entities above. No RPC.

### i18n keys

None.

## Docs updated

- [ERD](../Database/JobRolesAndPermissions/erd.md): §3.8 `ServiceProviderUserBranch`, decisions 21–24, the diagram, the §4 rules and a change-log row.
- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rules 17–20, acceptance criteria, Open Questions 9–12 (user, 2026-12-13).
- [P005](../../prd/ServiceProvider/JobRolesAndPermissions/P005-access-by-job-role.md): rule 11.
