# T027 — Name every View permission after its page

**Status:** Done
**Implements:** P002 rule 9
**Depends on:** T002
**Owning service:** backend_auth (catalog data)

## What

In the permission catalog, every page's View sub-permission was named just "View" / "الاطلاع" / "دیکھیں", so in a job role the 9 Views looked the same. Each is now named after its page, for example **"Workers view" / "الاطلاع على العمال" / "کارکنان دیکھیں"** (user, 2026-12-14). Only the three labels change; the `code` (`workers.view`, …) and the IDs stay, so no permission check or saved job role is affected.

## Why

- User, 2026-12-14: "name every view with the main it belongs to, like workers view", with the names in the table below confirmed.
- The T002 seed is committed (ERD §8) and may have run on a database, so editing it would not change those databases: a **new** migration updates the rows by their fixed IDs.
- No code reads the labels: the catalog checks use `kind` and `code` (checked 2026-12-14: no `'View'` / `'الاطلاع'` literal outside migrations).

## How

### Database

No schema change. Data only, in a new Auth migration `backend_auth/src/migrations/1795860000000-NameViewPermissionsByPage.ts`:
- **up:** `UPDATE "ServiceProviderSubPermission" SET "nameEn", "nameAr", "nameUrd", "updatedAt" = now() WHERE "id" = …` for each row below
- **down:** sets the 9 rows back to "View" / "الاطلاع" / "دیکھیں"

| Page | ID (T002 seed) | English | Arabic | Urdu |
|---|---|---|---|---|
| Wallet | `01M99F6D0084EH18WPZV9HRFCZ` | Wallet view | الاطلاع على المحفظة | والیٹ دیکھیں |
| Stations | `01M99F6D0084EH18WPZV9HRFD8` | Stations view | الاطلاع على المحطات | اسٹیشنز دیکھیں |
| Workers | `01M99F6D0084EH18WPZV9HRFDG` | Workers view | الاطلاع على العمال | کارکنان دیکھیں |
| Delivery requests | `01M99F6D0084EH18WPZV9HRFDN` | Delivery requests view | الاطلاع على طلبات التوصيل | ڈیلیوری کی درخواستیں دیکھیں |
| Operations log | `01M99F6D0084EH18WPZV9HRFDR` | Operations log view | الاطلاع على سجل العمليات | آپریشنز کا ریکارڈ دیکھیں |
| Invoices | `01M99F6D0084EH18WPZV9HRFDW` | Invoices view | الاطلاع على الفواتير | انوائسز دیکھیں |
| Users | `01M99F6D0084EH18WPZV9HRFE0` | Users view | الاطلاع على المستخدمين | صارفین دیکھیں |
| Shop | `01M99F6D0084EH18WPZV9HRFE7` | Shop view | الاطلاع على المتجر | اسٹور دیکھیں |
| Customer support | `01M99F6D0084EH18WPZV9HRFEB` | Customer support view | الاطلاع على الدعم الفني | کسٹمر سپورٹ دیکھیں |

Written by hand (no database was reachable). **Not run yet**: `npm run migration:run` in `backend_auth`.

### Gateway (backend_bf_connection)

No change: the catalog endpoint (T003) returns the new labels by itself.

### Microservice

No change.

### i18n keys

None.

## Docs updated

- [P002](../../prd/ServiceProvider/JobRolesAndPermissions/P002-permission-structure.md): the 9 View rows renamed; rule 9 notes the naming.
- [ERD §8](../Database/JobRolesAndPermissions/erd.md): change-log row.
