# T031 — Main-permission codes become the front-end routes

**Status:** Done
**Implements:** P002 (catalog), P005 rule 10 (Dashboard always a page)
**Depends on:** T029
**Owning service:** backend_auth (catalog data, access service), backend_service_provider (job-role rules), backend_bf_connection (enum, Swagger)

## What

Each **main permission's `code`** becomes the route the front end uses for that page, e.g. `stations` → `/service-distributer-branches`. The front end can then use `pages` from `GET …/permissions` directly as routes.

Permission keys are built as `<main code>.<sub code>` (`ServiceProviderUserAccess.service.ts`, T008), so every key changes too: `stations.add` → `/service-distributer-branches.add`. Everything that compares against a code or a key is updated in the same task, so permission checks keep working.

**Sub-permission codes don't change** (`add`, `view`, …), and neither do IDs. Existing job roles link sub-permissions **by ID** (`ServiceProviderJobRoleSubPermission`), so they keep all their permissions.

## Why

- The user wants the main-permission code to be the front-end route (user, 2026-12-21).
- The user chose routes **in `code`** over adding a separate `route` column, and asked to update the enum and the other code that relies on the codes (user, 2026-12-21).
- The routes come from the front end's menu list (user, 2026-12-21). **Figma is the source of truth** (user, 2026-12-21): a page gets its route only if it is in the Figma job-role form; the others keep their code for now and will be discussed later.
- The Figma job-role form has 10 pages, which match the catalog's pages and sub-permissions one for one, **except Reports**: the catalog has it (4 report permissions), Figma doesn't, and the front end has no single route for it. So **Reports keeps `reports`** (user, 2026-12-21).

## How

### Database (`backend_auth`)

**The new codes** (`ServiceProviderMainPermission`, by ID, from the seed `1795810000000-SeedServiceProviderPermissionCatalog.ts`):

| ID | Old code | New code |
|---|---|---|
| main for Dashboard | `dashboard` | `/service-distributer` |
| `01M99F6D0084EH18WPZV9HRFCV` | `wallet` | `/service-distributer-wallet` |
| `01M99F6D0084EH18WPZV9HRFD1` | `stations` | `/service-distributer-branches` |
| `01M99F6D0084EH18WPZV9HRFDA` | `workers` | `/service-distributer-station-workers` |
| `01M99F6D0084EH18WPZV9HRFDJ` | `delivery_requests` | `/fuel-station-requests` |
| `01M99F6D0084EH18WPZV9HRFDQ` | `operations_log` | `/near-by-fuel` |
| main for Invoices | `invoices` | `/service-distributer-invoices` |
| main for Users | `users` | `/service-distributer-users` |
| main for Shop | `shop` | `/service-distributer-store` |
| main for Customer support | `customer_support` | `/serviceDistributerTechnicalSupport` |
| main for Reports | `reports` | **unchanged** (`reports`): not in Figma, decided later |

(The implementer fills in the IDs marked "main for …" from the seed file.)

- The column is `varchar(50)` (`ServiceProviderMainPermission.ts:30`); the longest new code is 36 characters. The unique index `index_sp_main_permission_code_active` (`1795800000000-CreateServiceProviderJobRoles.ts:76`) still holds: all new codes are different.
- **How the codes change: edit the seed directly**, `src/migrations/1795810000000-SeedServiceProviderPermissionCatalog.ts`, the `code` of each main permission in `CATALOG`. The seed has **never run** on any database (user, 2026-12-21), so no new migration is needed.
- **Already in the working tree:** the user has started editing the seed directly (uncommitted, 2026-12-21). Two of those edits must be fixed, and the other main codes in the table above added: Stations is `'/service-distributer-branches"'` (an extra `"`), and Operations log is `/operations-log` where the front-end list says `/near-by-fuel`.
- No mirror entity changes (no column changes).

### Auth (`backend_auth`)
`src/ServiceProviderUserAccess.service.ts`, `getMyPermissions()`:
- lines 159 and 171 add the literal `'dashboard'` as an always-present page (P005 rule 10). Change both to `'/service-distributer'`.
- `key.split('.')[0]` (line 171) still gives the main code: no route contains a `.`.

`getAuthUser()` builds keys from the database, so it needs no change.

### Microservice (`backend_service_provider`)
`src/modules/job-role/job-role.service.ts:258`, the Wallet rule (P004 rule 4): `sub.mainPermission.code === 'wallet'` → `'/service-distributer-wallet'`. Without this the rule "Download data needs a Wallet tab" silently stops applying.

### Gateway (`backend_bf_connection`)
- `src/Common/Enums/SpPermission.enum.ts` (T029): every value takes the new main code, e.g. `StationsAdd = '/service-distributer-branches.add'`. The 4 Reports values stay `reports.…`. **Member names stay the same**, so code using them (T030's `SpPermissionEnum.StationsAdd`) doesn't change. Recheck the 52 values against the seed, as T029 did.
- Swagger examples:
  - `src/Modules/ServiceProvider/job-role/entities/permission-catalog.entity.ts:37`: example `'stations'` → `'/service-distributer-branches'`.
  - `src/Modules/ServiceProvider/access/entities/my-permissions.entity.ts`: `pages` and `permissions` examples use the new codes.

### i18n keys
None.

### Docs updated
- [ERD](../Database/JobRolesAndPermissions/erd.md): §3.3 and §3.4 examples, §6 main codes, decision 17 (main codes are the front-end routes; Reports keeps `reports`). P002 shows no codes, so it doesn't change.

## Built (2026-12-21)
Built as written:
- **`backend_auth`:**
  - the seed `1795810000000` now has the 10 route codes, found by ID; the user's Stations typo is fixed and Operations log is `/near-by-fuel`
  - the seed's header comment is updated
  - `getMyPermissions()` adds `'/service-distributer'` instead of `'dashboard'`
- **`backend_service_provider`:** the Wallet rule in `job-role.service.ts` compares with `'/service-distributer-wallet'`.
- **`backend_bf_connection`:**
  - all 52 `SpPermissionEnum` values take the new main codes; member names are unchanged, so T030 compiles as is
  - Swagger examples in `permission-catalog.entity.ts` and `my-permissions.entity.ts` are updated

Checks:
- typecheck passes in all three services
- the enum's 52 keys match the seed's exactly
- the longest code is 36 characters, within `varchar(50)`
- no old `main.sub` literals are left in the gateway
- lint didn't run: it's disabled in `backend_auth`, and ESLint ignores every file in the other two
- not run against a database: the seed hasn't run yet

