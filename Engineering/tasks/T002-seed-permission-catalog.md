# T002 — Fill the permission catalog

**Status:** Done
**Implements:** P002 (catalog), ERD §6
**Depends on:** T001
**Owning service:** backend_auth (migration)

## What

Insert the 11 main permissions and their 52 sub-permissions into `ServiceProviderMainPermission` and `ServiceProviderSubPermission`, with their `code`, `kind` and labels in English, Arabic and Urdu. After this task the role form has a complete catalog to show.

## Why

- P002 rule 7: the catalog is complete for now, and P002's acceptance criteria require all 11 main permissions with exactly their sub-permissions.
- ERD decision 9: the catalog is seeded by an Auth migration, and decision 16: no user ever writes these rows.

## How

### Database

One Auth migration (`backend_auth/src/migrations/`) that inserts:
- the 11 main permissions, with `code` from ERD §6 and labels (English, Arabic, Urdu) from the P002 catalog
- every sub-permission listed in ERD §6 (52 in total), with its `code`, `kind` (V/S/A) and labels from P002
- fixed ULIDs written in the migration, so the rows are the same in every environment

The migration's `down` deletes exactly the rows it inserted.

No entity changes, so no mirror entity changes.

### Gateway (backend_bf_connection)

No change.

### Microservice

No change.

### i18n keys

None.

## Decisions (2026-12-08)

- The catalog follows the user's permission list (Arabic), plus Reports: Wallet gets a **View**, and the Dashboard widget **Least-consuming stations** is removed. "Select all" in that list is the front-end checkbox (P003 rule 7), not a permission.
- Wallet follows the normal View rule (P004 rule 1): its tabs and Download data need Wallet View. Download data still needs at least one tab (P004 rule 4).
- Urdu labels were translated from the user's Arabic list and recorded in P002.

## Updates (2026-12-08)

- The seed migration is `backend_auth/src/migrations/1795810000000-SeedServiceProviderPermissionCatalog.ts` (11 main permissions, 52 sub-permissions, fixed ULIDs). It runs right after T001's migration and has not run anywhere yet.
- The catalog changes it already contains (Wallet View added, Least-consuming stations removed, Urdu labels) are listed in the ERD change log.
