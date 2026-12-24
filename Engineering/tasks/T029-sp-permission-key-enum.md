# T029 — Enum for the service-provider permission keys

**Status:** Done
**Implements:** P005 rule 7 (an action needs its permission), ERD decision 17 (`code` is the fixed key checks use)
**Depends on:** T009
**Owning service:** backend_bf_connection

## What

The gateway gets one TypeScript enum with every service-provider permission key (`main.sub`, e.g. `stations.add`), and `@SpPermission(...)` accepts only values of that enum instead of any string. A typo in a key then fails at compile time, not as a silent 403 for every sub-user.

Today `@SpPermission(...keys: string[])` takes raw strings (`backend_bf_connection/src/Common/Decoratores/SpPermission.decorator.ts:15`), and no endpoint uses it yet (searched `src/Modules`), so nothing has to be migrated.

## Why

- The user asked for an enum in the gateway for these codes, e.g. `'stations.add'` (user, 2026-12-15).
- The keys are fixed: they are built from the catalog `code` columns, which never change even when labels do (ERD decision 17; T027 renamed labels only).
- Same approach as the Petrolife admins: `PermissionPathEnum` (`src/Common/Enums/PermissionPath.enum.ts`) lists their permission paths, and `@Permission(path: PermissionPathEnum)` accepts only that enum (`src/Common/Decoratores/PermissionGuard.decorator.ts:8`).

## How

### Database
No change: the keys already exist as `ServiceProviderMainPermission.code` + `ServiceProviderSubPermission.code` (ERD §3.3–3.4), seeded by `backend_auth/src/migrations/1795810000000-SeedServiceProviderPermissionCatalog.ts` (11 main + 52 sub codes, the same list as ERD §6).

### Gateway (backend_bf_connection)
- **New file** `src/Common/Enums/SpPermission.enum.ts`, exported from `src/Common/Enums/index.ts`.
  - One value per sub-permission: `'<main code>.<sub code>'`, **52 values**, exactly the list in ERD §6:
    - `dashboard.general_indicators`, `dashboard.fuel_distribution`, `dashboard.station_status`, `dashboard.fuel_sales`, `dashboard.fuel_sales_by_city`, `dashboard.sales`, `dashboard.most_consuming_stations`, `dashboard.latest_operations`
    - `wallet.sales`, `wallet.financial_operations_log`, `wallet.transfer_request_settlements`, `wallet.view`, `wallet.download_data`
    - `stations.view`, `stations.add`, `stations.edit`, `stations.archive`, `stations.delete`, `stations.archive_log`, `stations.pause`, `stations.download`
    - `workers.view`, `workers.add`, `workers.edit`, `workers.activate`, `workers.deactivate`, `workers.delete`, `workers.download`
    - `delivery_requests.view`, `delivery_requests.accept_reject`, `delivery_requests.change_status`, `delivery_requests.download`
    - `operations_log.view`, `operations_log.download`, `operations_log.report_problem`
    - `invoices.view`, `invoices.download`, `invoices.upload`
    - `users.view`, `users.add`, `users.edit`, `users.delete`, `users.download`
    - `shop.view`, `shop.buy_products`
    - `customer_support.view`, `customer_support.create_ticket`, `customer_support.edit`
    - `reports.financial_report`, `reports.sales_report`, `reports.workers_performance_report`, `reports.stations_performance_report`
  - A comment at the top, like `PermissionPathEnum`'s: the values must match the codes seeded in Auth, and a new catalog permission needs a new value here.
  - **One enum for all keys, like the admins' `PermissionPathEnum`** (user, 2026-12-15): `export enum SpPermissionEnum`, members in PascalCase from the two codes, e.g. `StationsAdd = 'stations.add'`, `DashboardGeneralIndicators = 'dashboard.general_indicators'`, `DeliveryRequestsAcceptReject = 'delivery_requests.accept_reject'`. Used as `@SpPermission(SpPermissionEnum.StationsAdd)`.
- **`src/Common/Decoratores/SpPermission.decorator.ts`:** the parameter becomes `(...keys: SpPermissionEnum[])`, and its doc comment's example becomes `@SpPermission(SpPermissionEnum.StationsAdd)`. The guard (`src/Common/Guards/SpPermission.Guard.ts`) is unchanged: enum values are the same strings it already compares with `user.permissions`.
- **Swagger of `GET /api/v1/profile/service-provider-user/permissions`** (`src/Modules/ServiceProvider/access/entities/my-permissions.entity.ts`), so the front end sees every possible key (user, 2026-12-15): `MyPermissionsEntity.permissions` changes from `type: [String]` to `@ApiProperty({ enum: SpPermissionEnum, enumName: 'SpPermissionEnum', isArray: true, example: [...], description })`, typed `SpPermissionEnum[]`. The example and description stay as they are. `pages` is unchanged (no enum for main codes was asked for).

### Microservice
No change. Auth keeps building the keys from the database (`ServiceProviderUserAccess.service.ts`, `getAuthUser` / `getMyPermissions`); the enum is only for the gateway's checks.

### i18n keys
None.

## Built (2026-12-20)
- `src/Common/Enums/SpPermission.enum.ts` (new, exported from `src/Common/Enums/index.ts`): 52 values, checked against the codes in the Auth seed (`1795810000000-SeedServiceProviderPermissionCatalog.ts`): none missing, none extra.
- `src/Common/Decoratores/SpPermission.decorator.ts`: `(...keys: SpPermissionEnum[])`. A raw string such as `'station.add'` no longer compiles (TS2345, checked).
- `src/Modules/ServiceProvider/access/entities/my-permissions.entity.ts`: `permissions` documented with `enum: SpPermissionEnum, enumName: 'SpPermissionEnum', isArray: true`.
- No endpoint used `@SpPermission` yet, so nothing else changed. Built as written.

