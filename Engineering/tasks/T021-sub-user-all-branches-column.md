# T021 — Add the "all branches" flag to sub-users

**Status:** Done
**Implements:** P006 rule 26 (the storage); ERD §3.2, decisions 25–26
**Depends on:** T018
**Owning service:** backend_auth (schema); backend_service_provider (mirror entity)

## What

A new column, `ServiceProviderUser.allBranches`, that records whether a sub-user works in **every** branch of their service provider, now and in the future. After this task the column exists in the database, in the Auth master entity and in the Service Provider mirror. No endpoint changes: T022 makes create and set-branches use it.

## Why

- P006 rule 26 (user, 2026-12-13): the main account can give a user all branches, which includes branches opened later.
- ERD decision 25: because it covers future branches, it is a flag on the user, not one link per branch. A flag needs no change when a branch is added.
- Architecture §4, CLAUDE.md: migrations live only in `backend_auth`. ERD §8: the job-role migrations were committed on 2026-12-13, so this gets a **new** migration.

## How

### Database

`ServiceProviderUser` gets a new column, as in ERD §3.2:

| Column | Type | Null | Notes |
|---|---|---|---|
| `allBranches` | `boolean` | no | Default `false`. Existing rows get `false`, so every user created so far keeps their chosen branches |

**backend_auth:**
- `src/DataBase_Schema/ServiceProviderUser.ts`: `@Column({ type: 'boolean', nullable: false, default: false }) allBranches!: boolean;`, next to `sessionId`.
- A **new** migration, `src/migrations/1795830000000-AddServiceProviderUserAllBranches.ts` (after T018's `1795820000000`), hand-written because no database was reachable (built 2026-12-13). **It has not been run yet**:
  - up: `ALTER TABLE "ServiceProviderUser" ADD COLUMN IF NOT EXISTS "allBranches" boolean NOT NULL DEFAULT false`
  - down: `ALTER TABLE "ServiceProviderUser" DROP COLUMN IF EXISTS "allBranches"`
  - Write it by hand in the same style as T018's migration if no database is reachable for `migration:generate`, and run it with `npm run migration:run`.

**backend_service_provider:**
- `src/database/schema/ServiceProviderUser.schema.ts`: the same column in the mirror (`synchronize: false`, no migration).
- No other service maps `ServiceProviderUser`.

### Gateway (backend_bf_connection)

No change.

### Microservice (backend_service_provider)

Only the mirror column above. No RPC.

### i18n keys

None.

## Docs updated

- [ERD](../Database/JobRolesAndPermissions/erd.md): §3.2 `allBranches`, decisions 25–26, the diagram, the §4 rules and a change-log row.
- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rules 17, 26, 27 and 3 acceptance criteria (user, 2026-12-13).
