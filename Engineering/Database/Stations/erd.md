# ERD — Stations (Branch) audit columns

The `Branch` table holds **service-provider stations** and **company branches** (user, 2026-12-22). This ERD covers who changed a row and what kind of account they are ([T035](../../tasks/T035-station-audit-columns.md) for the schema, [T036](../../tasks/T036-record-station-actor.md) for the writes). The station rules themselves are in [P007](../../../prd/ServiceProvider/Stations/P007-create-edit-station.md)–[P012](../../../prd/ServiceProvider/Stations/P012-station-list-and-details.md).

Master entity: `backend_auth/src/DataBase_Schema/Branch.ts`. Migrations only in `backend_auth`.

## 1. Decisions

| # | Decision | Source |
|---|---|---|
| 1 | Every write records **who acted** (an id) and **what kind of account** they are (a type): created, last edited, paused, deleted. | User 2026-12-22 |
| 2 | **Columns that already hold "who" stay as they are**: `CreatedById`, `disabledBy`, `deletedBy`. Only the missing columns are added: `createdByType`, `updatedById`, `updatedByType`, `updatedAt`, `disabledByType`, `deletedByType`. New columns are camelCase. | User 2026-12-22 |
| 3 | The "who" columns hold **the person who acted**, never the owner. A sub-user's action stores the sub-user, and a branch employee's action stores the branch employee. **Ownership is `companyId` / `serviceProviderId` only**; no query checks ownership through `CreatedById`. | User 2026-12-22 (T036) |
| 4 | The type is a new enum **`branch_actor_type_enum`**: `petrolife_admin`, `service_provider`, `service_provider_user`, `branch_employee`, `company`. `drivers_createdbytype_enum` isn't reused: it has no `service_provider_user` and belongs to the drivers. | User 2026-12-22 |
| 5 | **"Updated" means field edits only**: details, location, Always open, service and prices through `PATCH /branch`. Pause and resume write only `disabledBy` / `disabledByType`; shifts are their own table. `updatedAt` is a plain column set on those edits, **not** `@UpdateDateColumn`, which would also change on a pause. | User 2026-12-22 |
| 6 | `createdByType` is **NOT NULL**, like `CreatedById`. The other new columns are nullable: `updated*` before the first edit, `disabled*` while active, `deleted*` while not deleted. Resuming clears `disabledBy` and `disabledByType`. | T035 |
| 7 | **Backfill:** every existing `CreatedById`, `disabledBy` and `deletedBy` was written from the owner's id (`backend_dashboard/src/modules/branch/services/branch.service.ts:232, 1028, 1683`). So each existing type is `company` when `companyId` is set, else `service_provider`. `updated*` stay NULL, since there is no record of past edits. | T035 |
| 8 | Only `backend_dashboard` writes stations, so only its mirror (`Branch.schema.ts`) gets the new columns. Nothing is renamed or dropped, so the other mirrors (administration, payments, service provider) are unaffected. | T035 |

## 2. Diagram

```mermaid
erDiagram
    Branch {
        varchar id PK
        varchar companyId "nullable: owner, company branch"
        varchar serviceProviderId "nullable: owner, station"
        varchar CreatedById "who created it (existing)"
        branch_actor_type_enum createdByType "NOT NULL (new)"
        varchar updatedById "nullable (new)"
        branch_actor_type_enum updatedByType "nullable (new)"
        timestamp updatedAt "nullable, field edits only (new)"
        timestamp disabledAt "nullable: paused"
        varchar disabledBy "who paused it (existing)"
        branch_actor_type_enum disabledByType "nullable (new)"
        timestamp deletedAt "nullable: deleted"
        varchar deletedBy "who deleted it (existing)"
        branch_actor_type_enum deletedByType "nullable (new)"
    }
```

The ids have **no FK**: depending on the type they point to `petrolife`, `service_provider`, `ServiceProviderUser`, `BranchEmployee` or `company`.

## 3. Audit columns

| Column | Type | Null | Notes |
|---|---|---|---|
| `CreatedById` | `varchar(26)` | no | Existing. Who created the row (decision 3) |
| `createdByType` | `branch_actor_type_enum` | no | New, backfilled (decision 7) |
| `updatedById` | `varchar(26)` | yes | New. Who last edited a field |
| `updatedByType` | `branch_actor_type_enum` | yes | New |
| `updatedAt` | `timestamp` | yes | New. When the last field edit happened; set explicitly (decision 5) |
| `disabledBy` | `varchar(26)` | yes | Existing. Who paused it; cleared on resume |
| `disabledByType` | `branch_actor_type_enum` | yes | New; cleared on resume |
| `deletedBy` | `varchar(26)` | yes | Existing. Who deleted it |
| `deletedByType` | `branch_actor_type_enum` | yes | New |

## 4. Where each rule is enforced

| Rule | Where |
|---|---|
| The id and type are the real caller, never a client value | **Gateway**: sets `actorId` / `actorType` from the token; the request DTOs reject them from clients (`@IsEmpty`) (T036) |
| Create writes `CreatedById` + `createdByType` | **Dashboard** `createBranch` (T036) |
| Only field edits write `updated*` | **Dashboard** `updateBranch`: only when a field other than `isDisabled` is sent (T036) |
| Pause writes `disabledBy` + `disabledByType`; resume clears both | **Dashboard** `updateBranch` (T036) |
| Delete writes `deletedBy` + `deletedByType` | **Dashboard** `deleteBranch`, on the station's own row (T036) |
| Ownership is `companyId` / `serviceProviderId` | **Dashboard**: `getBranchById` and the shift queries match the owner on either column, never on `CreatedById` (T036) |
| Type values | **Database** enum `branch_actor_type_enum`, and `@IsEnum` in the dashboard DTOs |
