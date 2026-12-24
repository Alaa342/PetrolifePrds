# T025 — Sub-user status column

**Status:** Done
**Implements:** P006 rules 31–32 (the storage); ERD decisions 7, 30
**Depends on:** T001, T002
**Owning service:** backend_auth (schema and catalog); backend_service_provider (mirror)

## What

One database change, by an Auth migration: **`ServiceProviderUser.status`**, a new column, enum `sp_user_status_enum` (`active`, `inactive`), default `active`.

No endpoint changes: T026 adds the status endpoint (main account only) and T007 refuses inactive users.

**Changed 2026-12-14 (user):** this task first also added a catalog permission `users.activate_deactivate` (تفعيل / تعطيل). The rule then changed: a sub-user can never activate or deactivate any user, so the permission was removed. Its seed migration (`1795850000000-SeedUsersActivateDeactivatePermission.ts`) was deleted before it was ever committed or run, and the catalog stays at 52 sub-permissions.

## Why

- P006 rule 31 (user, 2026-12-14): every user is Active or Inactive, and a new user is Active at once. ERD decision 30: a status column separate from `deletedAt`, like `ServiceProviderJobRole.status` (decision 19). The default `active` makes every existing and new user Active.
- ERD decision 30: the values `active` / `inactive` match Auth's `StatusEnum.ACTIVE` / `INACTIVE` (`backend_auth/src/Enums/StatusEnum.ts`), so `checkUserDecodedToken`'s existing inactive check can cover sub-users (T007).
- P006 rule 32 (user, 2026-12-14): only the main account changes a user's status, so there is no catalog permission for it.
- ERD §8: the job-role migrations were committed on 2026-12-13, so these are **new** migrations.

## How

### Database

**backend_auth:**
- `src/DataBase_Schema/ServiceProviderUser.ts`: `@Column({ type: 'enum', enum: SpUserStatusEnum, enumName: 'sp_user_status_enum', default: SpUserStatusEnum.Active }) status!: SpUserStatusEnum;`, next to `allBranches`.
- `src/Enums/ServiceProviderPermissionEnums.ts`: add `SpUserStatusEnum { Active = 'active', Inactive = 'inactive' }`, beside `SpJobRoleStatusEnum`.
- **Migration** `src/migrations/1795840000000-AddServiceProviderUserStatus.ts` (after T021's `1795830000000`):
  - up: `CREATE TYPE "sp_user_status_enum" AS ENUM ('active', 'inactive')`, then `ALTER TABLE "ServiceProviderUser" ADD COLUMN IF NOT EXISTS "status" "sp_user_status_enum" NOT NULL DEFAULT 'active'`
  - down: drop the column, then the type
- Built 2026-12-14: the migration is written by hand (no database was reachable), in the style of T001 / T018. **It has not been run yet**: run `npm run migration:run`.

**backend_service_provider (mirror, no migration):**
- `src/database/schema/ServiceProviderUser.schema.ts`: the same `status` column.
- `src/common/Enums/index.ts`: `SpUserStatusEnum`, beside `SpJobRoleStatusEnum`.

### Gateway (backend_bf_connection)

No change.

### Microservice

Only the mirror above.

### i18n keys

None.

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rules 8, 31, 32 and 2 acceptance criteria (user, 2026-12-14).
- [P002](../../prd/ServiceProvider/JobRolesAndPermissions/P002-permission-structure.md): no Activate / Deactivate permission (52 sub-permissions); rule 32's change, 2026-12-14.
- [ERD](../Database/JobRolesAndPermissions/erd.md): decisions 7 and 30, §3.2 `status`, the diagram, and change-log rows (the second records the permission's removal).
