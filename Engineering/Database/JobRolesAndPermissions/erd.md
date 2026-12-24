# ERD — Service Provider Job Roles and Permissions

**Implements:** [P001–P006](../../../prd/index.md#job-roles-and-permissions)
**Tasks:** [T001–T015](../../tasks/README.md) (T001 creates these tables, T002 fills the catalog)
**Follows:** [D001 PostgreSQL](../../../trd/D001-postgresql.md), [D004 TypeORM](../../../trd/D004-typeorm.md), [Architecture §4: shared schema, migrations in Auth](../../architecture.md)

---

## 1. Decisions

| # | Decision | Source |
|---|---|---|
| 1 | Service-provider sub-users get a **new `ServiceProviderUser` table**. `BranchEmployee` and `Worker` are not reused. | Q&A |
| 2 | The **main account is the existing `service_provider` row**. It has no `ServiceProviderUser` row and no job role, and it always has full access. | Q&A, P005 |
| 3 | The permission catalog is stored in **new seeded tables**, separate from the Petrolife-admin `Permissions` and `AccountPermissions` tables. | Q&A |
| 4 | A job role stores **only its selected sub-permissions**. A main permission (a page) is never saved: a user can open it if their roles include at least one of its sub-permissions. The main checkbox (select all / unselect all) is front-end behaviour only. | Q&A, P003 |
| 5 | `ServiceProviderJobRole`, `ServiceProviderUser` and the two catalog tables (`ServiceProviderMainPermission`, `ServiceProviderSubPermission`) are **soft-deleted** (`deletedAt`). Uniqueness applies only to rows that aren't deleted. The junction tables (`ServiceProviderJobRoleSubPermission`, `ServiceProviderUserJobRole`) are **hard-deleted**. | Q&A, user review 2026-12-08 |
| 6 | `ServiceProviderUser` email and phone are **unique across all service providers' users and all `service_provider` main accounts** (user 2026-12-14), because they are login identifiers on the same login screen (P006 rules 15, 29). Other account types aren't checked. The partial unique indexes cover sub-users; uniqueness against `service_provider` spans two tables, so it is an **app check** wherever either side is written (T024). Email is compared ignoring case: it is **stored in lower case** (trimmed and lower-cased on input), so the plain unique index covers it. | Q&A; user 2026-12-08 (P006 rule 15) |
| 7 | `ServiceProviderUser` has `sessionId` for login, and **no** `deviceToken` (no push notifications). It **does** have a `status` since 2026-12-14 (decision 30). | Q&A; user 2026-12-14 |
| 8 | IDs are **ULID `varchar(26)`** and timestamps are `timestamptz`, like every other table. | D001, D004 |
| 9 | Entities and migrations live in **`backend_auth`** (`src/DataBase_Schema/`, `src/migrations/`). The catalog is seeded by an Auth migration. | Architecture §4 |
| 10 | The **business logic** (job roles, sub-users, role assignment) is owned by **`backend_service_provider`**, which declares mirror entities for these tables. | Q&A |
| 11 | Role-name uniqueness **ignores letter case**. | Q&A |
| 12 | Soft-deleting a `ServiceProviderUser` also **hard-deletes their `ServiceProviderUserJobRole` rows** in the same transaction. | Q&A |
| 13 | On save, the backend **rejects** an invalid set of permissions (empty, an unknown or soft-deleted sub-permission, a break of the View rule or the Wallet Download rule). It never silently fixes the set. | Q&A, P001, P004 |
| 14 | A job role's name is stored in **three languages**: `nameEn`, `nameAr`, `nameUrd`. **Only `nameAr` is required**; `nameEn` and `nameUrd` are nullable. Each is at most 50 characters and, when filled in, unique per service provider within its own language, ignoring letter case. | User review 2026-12-08, P001 r4 |
| 15 | Audit columns are named `createdById` / `updatedById` / `deletedById`. `ServiceProviderJobRole` has all three and `ServiceProviderUserJobRole` has `createdById`; these point to `service_provider.id`, because only the main account manages and assigns roles. `ServiceProviderUser` has all three with **no FK**, because the main account or a sub-user with the Users permissions can create, edit or delete users. | User review 2026-12-08, P001 r2, P006 |
| 16 | The catalog tables have **no** `createdById` / `updatedById` / `deletedById`: their rows are written only by Auth migrations, never by a user. | User review 2026-12-08 |
| 17 | Catalog rows keep a **`code`**: the fixed key that permission checks use (e.g. `/service-distributer-branches.add`). A **main** permission's code is the **front-end route** of its page, for the pages in the Figma job-role form (user, 2026-12-21, T031); Reports, not in Figma, keeps `reports` for now, because IDs differ per database and labels get translated. There is **no `sortOrder`**: the display order of the catalog is the front end's. Labels are stored in three languages (`nameEn`, `nameAr`, `nameUrd`). | User review 2026-12-08 |
| 18 | `ServiceProviderUserJobRole` has **no `serviceProviderId`**. The backend checks, in the assign transaction, that the user and the role belong to the same service provider. | User review 2026-12-08 |
| 19 | `ServiceProviderJobRole` has a **`status`** column, enum `sp_job_role_status_enum` (`active`, `inactive`), default `active`. It is separate from `deletedAt`: `deletedAt` is the soft delete, `status` switches a role off without deleting it. The role list shows roles that aren't deleted, both active and inactive. | User decision 2026-12-08 (while building T005; created by T001's migration) |
| 20 | An **inactive role grants nothing**: its sub-permissions don't count for its users until it is active again (§5). Users keep it assigned. Only **active** roles can be newly assigned (P006); a role a user already has may stay. Status is changed by its own endpoint (T016). | User decision 2026-12-08 |
| 21 | A sub-user's branches are a new junction table, **`ServiceProviderUserBranch`** (user ↔ existing `Branch`), many-to-many, **hard-deleted** like the other junction tables (decision 5). `BranchEmployeeBranches` is not reused: it belongs to branch employees and allows one manager per branch. | User 2026-12-13 (P006 rules 17–20) |
| 22 | `ServiceProviderUserBranch.createdById` has **no FK**: the main account sets branches, but when T017 lets a sub-user with Users → Add create a user, that sub-user writes the first links. Same reasoning as decision 15 for `ServiceProviderUser`. | P006 rules 17, 19; decision 15 |
| 23 | Like decision 18, the link has **no `serviceProviderId`**. The backend checks, in the same transaction, that each branch has the caller's `serviceProviderId` and is **active**: `deletedAt IS NULL AND disabledAt IS NULL` (how `backend_dashboard` filters active branches, `branch.service.ts:595-597`). | P006 rule 18 |
| 24 | Soft-deleting a `ServiceProviderUser` also **hard-deletes their `ServiceProviderUserBranch` rows** in the same transaction, like decision 12. | Decision 12 |
| 25 | **All branches** is a flag on the user, `ServiceProviderUser.allBranches` (boolean, default `false`), not a link per branch, because it covers branches opened later too. While it is `true` the user has **no** `ServiceProviderUserBranch` rows: setting it deletes them, and choosing a list sets it back to `false`. So there is one source of truth either way. Only the main account sets it. | User 2026-12-13 (P006 rule 26) |
| 26 | **A user's branches**, for every check that limits data by branch: if `allBranches`, every branch of the user's `serviceProviderId` that isn't deleted; otherwise the branches linked in `ServiceProviderUserBranch` that aren't deleted (`deletedAt IS NULL`). Paused branches are included (user, 2026-12-22, [T038](../../tasks/T038-sub-user-paused-stations-stay-theirs.md)); assigning still needs active (decision 23). | P006 rules 20, 21, 26 |
| 27 | A sub-user's **effective permissions and branches are computed only in `backend_auth`**: on every request (`GetUser`, which the gateway calls through `checkUserDecodedToken`) and in the "my permissions" endpoint, with one shared piece of code. No other service repeats the §5 query. Same shape as the Petrolife admins' permissions, which `GetUser` already loads. | User 2026-12-14 (T008) |
| 28 | A sub-user whose **main account is disabled, deleted or not approved** (`status` not `approved`; P005 rule 13, user 2026-12-14) is refused at login and treated as not found on every request, as branch employees are when their owner isn't active. | User 2026-12-14 (P005 rule 12) |
| 29 | Sub-users sign in through the **main account's login** (`LoginServiceProvider`): the main account is looked up first, then the sub-user, by email; a sub-user gets the user type `service_provider_user` and its own token keys. Forgot password works the same way by phone (P006 rules 29–30). Decision 6 guarantees one match. | User 2026-12-14 (T007, T023) |
| 30 | `ServiceProviderUser.status`, enum `sp_user_status_enum` (`active`, `inactive`), default `active`, separate from `deletedAt` (like decision 19 for roles). Inactive users are refused at login and on every request; the values match Auth's `StatusEnum.ACTIVE` / `INACTIVE`, so `checkUserDecodedToken`'s existing inactive check covers them. Changed by its own endpoint, by the main account only; no sub-user can ever change it, so there is no catalog permission for it. | User 2026-12-14 (P006 rules 31–32) |
| 31 | When a **sub-user creates a station**, `backend_dashboard` inserts a `ServiceProviderUserBranch` row for them (`userId` = `createdById` = the sub-user) in the same transaction as the station, so it becomes one of their stations. Skipped for a sub-user with `allBranches` (decision 25). `backend_dashboard` has a mirror entity of the table for this. | User 2026-12-20 (P007 rule 11, T030) |

---

## 2. Diagram

```mermaid
erDiagram
    service_provider ||--o{ ServiceProviderUser : "has sub-users"
    service_provider ||--o{ ServiceProviderJobRole : "owns"

    ServiceProviderMainPermission ||--|{ ServiceProviderSubPermission : "contains"

    ServiceProviderJobRole ||--o{ ServiceProviderJobRoleSubPermission : "grants"
    ServiceProviderSubPermission ||--o{ ServiceProviderJobRoleSubPermission : "selected in"

    ServiceProviderUser ||--o{ ServiceProviderUserJobRole : "has"
    ServiceProviderJobRole ||--o{ ServiceProviderUserJobRole : "assigned via"

    ServiceProviderUser ||--|{ ServiceProviderUserBranch : "works in"
    Branch ||--o{ ServiceProviderUserBranch : "assigned via"

    service_provider {
        varchar id PK "existing table, main account"
        varchar email
        varchar password
        varchar phoneNumber
        timestamptz deletedAt
    }

    ServiceProviderUser {
        varchar id PK "ULID"
        varchar serviceProviderId FK "service_provider.id"
        varchar name
        varchar email UK "unique where deletedAt IS NULL"
        varchar phoneNumber UK "unique where deletedAt IS NULL"
        varchar password "hashed"
        boolean allBranches "default false, every branch now and later"
        text image "nullable, public URL of the user image (T040)"
        enum status "active | inactive, default active"
        varchar sessionId "nullable, login session"
        varchar createdById "SP or SP-user id, no FK"
        varchar updatedById "SP or SP-user id, no FK, nullable"
        timestamptz createdAt
        timestamptz updatedAt
        timestamptz deletedAt "soft delete"
        varchar deletedById "SP or SP-user id, no FK, nullable"
    }

    ServiceProviderMainPermission {
        varchar id PK "ULID"
        varchar code UK "e.g. stations, unique where deletedAt IS NULL"
        varchar nameEn
        varchar nameAr
        varchar nameUrd
        timestamptz createdAt
        timestamptz updatedAt
        timestamptz deletedAt "soft delete"
    }

    ServiceProviderSubPermission {
        varchar id PK "ULID"
        varchar mainPermissionId FK
        varchar code "unique per main where deletedAt IS NULL, e.g. add"
        enum kind "view | section | action"
        varchar nameEn
        varchar nameAr
        varchar nameUrd
        timestamptz createdAt
        timestamptz updatedAt
        timestamptz deletedAt "soft delete"
    }

    ServiceProviderJobRole {
        varchar id PK "ULID"
        varchar serviceProviderId FK "service_provider.id"
        varchar nameAr "max 50, unique per SP (case-insensitive) where deletedAt IS NULL"
        varchar nameEn "nullable, same rule when set"
        varchar nameUrd "nullable, same rule when set"
        enum status "active | inactive, default active"
        varchar createdById FK "service_provider.id"
        varchar updatedById FK "service_provider.id, nullable"
        varchar deletedById FK "service_provider.id, nullable"
        timestamptz createdAt
        timestamptz updatedAt
        timestamptz deletedAt "soft delete"
    }

    ServiceProviderJobRoleSubPermission {
        varchar id PK "ULID"
        varchar jobRoleId FK
        varchar subPermissionId FK
        timestamptz createdAt
    }

    ServiceProviderUserJobRole {
        varchar id PK "ULID"
        varchar userId FK
        varchar jobRoleId FK
        varchar createdById FK "service_provider.id"
        timestamptz createdAt
    }

    Branch {
        varchar id PK "existing table, owned by backend_dashboard"
        varchar serviceProviderId FK
        timestamp deletedAt "soft delete"
        timestamp disabledAt "paused when set"
    }

    ServiceProviderUserBranch {
        varchar id PK "ULID"
        varchar userId FK
        varchar branchId FK "Branch.id"
        varchar createdById "SP or SP-user id, no FK"
        timestamptz createdAt
    }
```

---

## 3. Tables

### 3.1 `service_provider` (existing, unchanged)

This row is the **main account**. The ERD shows only the columns that matter here. No new columns are needed.

### 3.2 `ServiceProviderUser`: a service provider's sub-users

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | `varchar(26)` | no | PK, ULID |
| `serviceProviderId` | `varchar(26)` | no | FK → `service_provider.id` |
| `name` | `varchar(255)` | no | |
| `email` | `varchar(255)` | no | |
| `phoneNumber` | `varchar(255)` | no | |
| `password` | `varchar(255)` | no | Hashed on insert, like other account tables |
| `allBranches` | `boolean` | no | Default `false`. `true` = every branch of the provider, now and in the future; the user then has no `ServiceProviderUserBranch` rows (decision 25, P006 rule 26) |
| `image` | `text` | yes | Public URL of the user's image in Firebase Storage, uploaded by the gateway (T040). `text` because the URL holds the original file name. Optional (user, 2026-12-24): NULL = no image. The old file is deleted when it is replaced or deleted |
| `status` | enum `sp_user_status_enum` (`active`, `inactive`) | no | Default `active`. Inactive = can't sign in, refused on every request (decision 30). Not the soft delete |
| `sessionId` | `varchar(26)` | yes | Current login session. Set to NULL when the password changes, which signs the user out (P006 rule 16, T012) |
| `createdById` | `varchar(26)` | no | ID of the main account **or** of the sub-user who created this user (Users → Add). No FK, because it can point at either table. |
| `updatedById` | `varchar(26)` | yes | Same rule as `createdById` (Users → Edit). Set on every edit; NULL until the first edit |
| `createdAt` / `updatedAt` | `timestamptz` | no | |
| `deletedAt` | `timestamptz` | yes | Soft delete |
| `deletedById` | `varchar(26)` | yes | Same rule as `createdById` (Users → Delete). Set together with `deletedAt` |

**Constraints:**
- `UNIQUE (email) WHERE "deletedAt" IS NULL`: emails are stored in lower case (decision 6), so this also blocks case-only duplicates
- `UNIQUE (phoneNumber) WHERE "deletedAt" IS NULL`: phones are stored normalized (`normalizeSaPhone`), so `05…` and `+9665…` forms of one number match
- `INDEX (serviceProviderId) WHERE "deletedAt" IS NULL`

### 3.3 `ServiceProviderMainPermission`: catalog, 11 rows

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | `varchar(26)` | no | PK, ULID |
| `code` | `varchar(50)` | no | The fixed key permission checks use. For pages in the Figma job-role form it is the **front-end route**, e.g. `/service-distributer-branches` (decision 17, T031) |
| `nameEn` / `nameAr` / `nameUrd` | `varchar(255)` | no | Labels shown in the role form |
| `createdAt` / `updatedAt` | `timestamptz` | no | |
| `deletedAt` | `timestamptz` | yes | Soft delete |

Rows are written only by Auth migrations, so there are no `createdById` / `updatedById` / `deletedById` columns.

**Constraints:**
- `UNIQUE (code) WHERE "deletedAt" IS NULL`

### 3.4 `ServiceProviderSubPermission`: catalog

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | `varchar(26)` | no | PK, ULID |
| `mainPermissionId` | `varchar(26)` | no | FK → `ServiceProviderMainPermission.id` |
| `code` | `varchar(50)` | no | e.g. `add`. The full key is `<main>.<sub>`, e.g. `/service-distributer-branches.add` |
| `kind` | enum `sp_sub_permission_kind_enum` (`view`, `section`, `action`) | no | Drives the View rule (P004) |
| `nameEn` / `nameAr` / `nameUrd` | `varchar(255)` | no | |
| `createdAt` / `updatedAt` | `timestamptz` | no | |
| `deletedAt` | `timestamptz` | yes | Soft delete |

Rows are written only by Auth migrations, so there are no by-id columns.

**Constraints:**
- `UNIQUE (mainPermissionId, code) WHERE "deletedAt" IS NULL`
- `UNIQUE (mainPermissionId) WHERE kind = 'view' AND "deletedAt" IS NULL`: at most one View per main permission

**Soft-deleted catalog rows:** a role that already selected a soft-deleted sub-permission keeps its `ServiceProviderJobRoleSubPermission` row, but that row stops counting in permission checks (§5), and a save that includes it is rejected (§4). Soft-deleting a main permission hides all of its sub-permissions in the same way.

### 3.5 `ServiceProviderJobRole`

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | `varchar(26)` | no | PK, ULID |
| `serviceProviderId` | `varchar(26)` | no | FK → `service_provider.id` |
| `nameEn` | `varchar(50)` | yes | P001: optional, max 50 characters |
| `nameAr` | `varchar(50)` | no | P001: required, max 50 characters |
| `nameUrd` | `varchar(50)` | yes | Same as `nameEn` |
| `createdById` | `varchar(26)` | no | FK → `service_provider.id`. Only the main account manages roles (P001 r2) |
| `updatedById` | `varchar(26)` | yes | FK → `service_provider.id`. Set on every edit; NULL until the first edit |
| `createdAt` / `updatedAt` | `timestamptz` | no | |
| `deletedAt` | `timestamptz` | yes | Soft delete |
| `deletedById` | `varchar(26)` | yes | FK → `service_provider.id`. Set together with `deletedAt` |
| `status` | enum `sp_job_role_status_enum` (`active`, `inactive`) | no | Default `active`. An inactive role grants nothing (decision 20). Not the soft delete: that is `deletedAt` |

**Constraints:**
- `UNIQUE (serviceProviderId, lower("nameEn")) WHERE "deletedAt" IS NULL`
- `UNIQUE (serviceProviderId, lower("nameAr")) WHERE "deletedAt" IS NULL`
- `UNIQUE (serviceProviderId, lower("nameUrd")) WHERE "deletedAt" IS NULL`

These are case-insensitive expression indexes (P001 r4); TypeORM can't express them in a decorator, so write them by hand in the Auth migration. PostgreSQL treats NULLs as distinct, so any number of roles can leave `nameEn` / `nameUrd` empty.

### 3.6 `ServiceProviderJobRoleSubPermission`: what a role grants

One row per selected sub-permission. This is the **only** record of a role's permissions. Main permissions are not stored; the page list is worked out from these rows (see §5).

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | `varchar(26)` | no | PK, ULID |
| `jobRoleId` | `varchar(26)` | no | FK → `ServiceProviderJobRole.id` |
| `subPermissionId` | `varchar(26)` | no | FK → `ServiceProviderSubPermission.id`. An unknown ID is rejected by the FK. |
| `createdAt` | `timestamptz` | no | |

- `UNIQUE (jobRoleId, subPermissionId)`

**Saving a role's permissions:** in one transaction, check the whole set (§4), then hard-delete the role's existing rows and insert the new set. The soft delete happens on the role itself, not on these rows.

### 3.7 `ServiceProviderUserJobRole`: user ↔ role (many-to-many, P006)

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | `varchar(26)` | no | PK, ULID |
| `userId` | `varchar(26)` | no | FK → `ServiceProviderUser.id` |
| `jobRoleId` | `varchar(26)` | no | FK → `ServiceProviderJobRole.id` |
| `createdById` | `varchar(26)` | no | FK → `service_provider.id`. Only the main account assigns roles (P006) |
| `createdAt` | `timestamptz` | no | |

There's no `updatedById` / `updatedAt`: rows are only inserted and hard-deleted, never updated.

- `UNIQUE (userId, jobRoleId)`
- **Same provider (P001 rule 11, P006 rule 10):** there's no `serviceProviderId` here, so the database doesn't enforce it. The backend loads the user and the role in the assign transaction and rejects the request unless both have the caller's `serviceProviderId`.
- `INDEX (jobRoleId)`, used for "does any user have this role?" before deleting it

**Saving a user's roles** (T010): in one transaction, check the list sent (§4), then hard-delete all of the user's rows and insert one row per role sent, the same way §3.6 saves a role's permissions. A role the user keeps gets a new row, so `createdAt` is the time of the last save, not of the first assignment (user, 2026-12-13). **All of a user's rows are also hard-deleted when that user is soft-deleted**, in the same transaction. A user may have zero rows (P006).

### 3.8 `ServiceProviderUserBranch`: user ↔ branch (many-to-many, P006 rules 17–20)

Rows are written by the main account's "set branches" and "create user" (T019, T020) and, since T030, when a sub-user creates a station (decision 31).

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | `varchar(26)` | no | PK, ULID |
| `userId` | `varchar(26)` | no | FK → `ServiceProviderUser.id` |
| `branchId` | `varchar(26)` | no | FK → `Branch.id` (existing table, owned by `backend_dashboard`) |
| `createdById` | `varchar(26)` | no | Who set the branches: the main account, or (after T017) the sub-user who created the user. No FK (decision 22) |
| `createdAt` | `timestamptz` | no | |

There's no `updatedById` / `updatedAt`: rows are only inserted and hard-deleted, never updated.

- `UNIQUE (userId, branchId)`
- `INDEX (branchId)`
- **Same provider and active (P006 rule 18):** checked by the backend in the same transaction (decision 23).
- A user always has **at least one** row, **unless `allBranches` is true**, in which case they have none (decision 25). On create (T019) and on saving a user's branches (T020), a chosen list is never empty (P006 rule 17, user 2026-12-13). A branch deleted or paused from the branch screens doesn't remove the link. A deleted branch gives nothing: only links whose branch isn't deleted (`deletedAt IS NULL`) count as the user's branches (`branchIds`); a paused one still counts (user, 2026-12-22, T038). With none left the user keeps their roles' permissions, and branch-limited queries return nothing for them (P006 rule 21, user 2026-12-21).
- **Saving a user's branches** (T020): in one transaction, check that every branch sent is the provider's and active, then hard-delete all of the user's rows and insert the list sent, like §3.7. A paused branch can't be kept (P006 rule 18).
- All of a user's rows are **hard-deleted when that user is soft-deleted** (decision 24).

---

## 4. Where Each Rule Is Enforced

| Rule | Enforced by |
|---|---|
| Sub-permission exists in the catalog (P001 r5) | **DB**: FK on `subPermissionId`. **Backend**, on save: reject soft-deleted sub-permissions (or ones whose main permission is soft-deleted) |
| Role name unique per provider, ignoring case, in each language (P001 r4) | **DB**: three partial unique indexes on `lower(nameEn)`, `lower(nameAr)`, `lower(nameUrd)` |
| Role and user belong to the same provider (P001 r11, P006 r10) | **Backend**, in the assign transaction: reject (no DB constraint) |
| Only active roles can be newly assigned (P006 r13) | **Backend**, in the assign transaction: reject a newly added inactive role; one the user already has may stay |
| An inactive role grants nothing (P005 r1) | **Query** in §5: `jr.status = 'active'` |
| Unique email / phone for sub-users | **DB**: partial unique indexes |
| Email / phone unique between sub-users and main accounts (P006 r15) | **App**, wherever either side is written: sub-user create/edit (`backend_service_provider`), main-account sign-up and the OTP phone check (`backend_auth`), main-account email and phone change (`backend_user`) (T024) |
| A role has ≥ 1 sub-permission (P001 r5) | Backend, on save: **reject** |
| Any non-View sub needs View in the same main (P004 r1) | Backend, on save: **reject** (never auto-add) |
| Wallet "Download data" needs ≥ 1 Wallet tab (P004 r4) | Backend, on save: **reject** |
| Main checkbox = select all / unselect all; auto-tick View; untick View clears dependents (P003, P004) | **Front end only**. The backend has no endpoint or check for these. |
| Role name format, per language (P001 r4) | App (DTO, class-validator): each name in its own script, with digits and spaces |
| Delete a role only if no users have it (P001 r10) | App: check `ServiceProviderUserJobRole` before setting `deletedAt` |
| Deleting a sub-user removes their role links | App: same transaction as the user's soft delete |
| Only the main account manages and assigns roles (P001, P006) | Gateway authorization (Architecture §5) |
| Main account can't be edited or deleted by sub-users (P006 r6) | App: it's not in `ServiceProviderUser`, so Users endpoints never reach it |
| A user has ≥ 1 branch (P006 r17) | App: DTO `ArrayNotEmpty` on create (T019) and on saving branches (T020) |
| Branch belongs to the same provider and is active (P006 r18), on every save | **Backend**, in the same transaction (decision 23). No DB constraint |
| Only the main account changes a user's branches (P006 r19) | Gateway authorization: the branches endpoint is main-account only (T020) |
| Only the main account gives all branches (P006 r26) | Gateway: the branches endpoint is main-account only; on create, a sub-user caller (T017) is refused `allBranches = true` |
| All branches ⇒ no branch rows (decision 25) | **Backend**, in the same transaction that sets or clears the flag (T022) |
| A user acts only on their active branches' data (P006 r20–21, P005 r11) | Each feature endpoint a sub-user can call filters by the user's branches. Not built yet; see P006 Open Questions 11–12 |
| Deleting a sub-user removes their branch links | App: same transaction as the user's soft delete (decision 24) |
| Users endpoints aren't limited by branch (P006 r23) | App: the Users endpoints filter only by `serviceProviderId` (T014, T017), also for a sub-user caller with no active branch (P006 r21, r23; user 2026-12-21) |
| A sub-user creating a user gives only their own active branches (P006 r24) | **Backend**, on create when the caller is a sub-user (T017): each branch must also be one of the caller's active `ServiceProviderUserBranch` links |

---

## 5. A User's Effective Permissions (P005)

Computed in `backend_auth` only (decision 27). One gate:
1. The user's main account (`service_provider`) must be active, not disabled or deleted (P005 rule 12, decision 28). Otherwise the user is blocked.

The user's active branches (decision 26) don't gate the permissions: a user with no active branch keeps them; only their `branchIds` is empty (P006 rule 21, user 2026-12-21; this replaces the earlier "no active branch ⇒ empty set" gate).

Then the user's permissions are the **combination** of every sub-permission in all their roles that aren't deleted and are **active**, skipping soft-deleted catalog rows:

```sql
SELECT DISTINCT mp.code AS main_code, sp.code AS sub_code
FROM "ServiceProviderUserJobRole"         ujr
JOIN "ServiceProviderJobRole"             jr  ON jr.id = ujr."jobRoleId" AND jr."deletedAt" IS NULL AND jr."status" = 'active'
JOIN "ServiceProviderJobRoleSubPermission" jrs ON jrs."jobRoleId" = jr.id
JOIN "ServiceProviderSubPermission"       sp  ON sp.id = jrs."subPermissionId" AND sp."deletedAt" IS NULL
JOIN "ServiceProviderMainPermission"      mp  ON mp.id = sp."mainPermissionId" AND mp."deletedAt" IS NULL
WHERE ujr."userId" = $1;
```

The result is a set of keys such as `stations.view` and `stations.add`. For a user with no roles, the set is empty, and they see only the empty Dashboard. The main account (`service_provider`) skips this check entirely.

**Pages the user can open** are the distinct `main_code` values in that result: any main permission with at least one granted sub-permission (P003 rule 1). The Dashboard is always added. The front end uses this list to decide which pages and tabs to show.

---

## 6. Catalog Seed (from P002)

`kind`: **V** = view, **S** = section, **A** = action.

| Main `code` | Sub `code` (kind) |
|---|---|
| `/service-distributer` | `general_indicators` (S), `fuel_distribution` (S), `station_status` (S), `fuel_sales` (S), `fuel_sales_by_city` (S), `sales` (S), `most_consuming_stations` (S), `latest_operations` (S) |
| `/service-distributer-wallet` | `sales` (S), `financial_operations_log` (S), `transfer_request_settlements` (S), `view` (V), `download_data` (A) |
| `/service-distributer-branches` | `view` (V), `add` (A), `edit` (A), `archive` (A), `delete` (A), `archive_log` (S), `pause` (A), `download` (A) |
| `/service-distributer-station-workers` | `view` (V), `add` (A), `edit` (A), `activate` (A), `deactivate` (A), `delete` (A), `download` (A) |
| `/fuel-station-requests` | `view` (V), `accept_reject` (A), `change_status` (A), `download` (A) |
| `/near-by-fuel` | `view` (V), `download` (A), `report_problem` (A) |
| `/service-distributer-invoices` | `view` (V), `download` (A), `upload` (A) |
| `/service-distributer-users` | `view` (V), `add` (A), `edit` (A), `delete` (A), `download` (A) |
| `/service-distributer-store` | `view` (V), `buy_products` (A) |
| `/serviceDistributerTechnicalSupport` | `view` (V), `create_ticket` (A), `edit` (A) |
| `reports` | `financial_report` (S), `sales_report` (S), `workers_performance_report` (S), `stations_performance_report` (S). Each one allows viewing and downloading that report. |

11 main permissions, 52 sub-permissions. The English, Arabic and Urdu labels come from the catalog in [P002](../../../prd/ServiceProvider/JobRolesAndPermissions/P002-permission-structure.md). Changed on 2026-12-08 (user's permission list): Wallet gained `view`, and `dashboard.least_consuming_stations` was removed.

---

## 7. Open Questions

1. ~~**Urdu labels for the catalog.**~~ Closed 2026-12-08: the labels are in P002, translated from the user's Arabic list.
2. ~~**Allowed characters in each role name.**~~ Closed 2026-12-08: each name in its own script, with digits and spaces (P001 r4). Decided at the same time: `nameEn` and `nameUrd` are nullable and `nameAr` is required (decision 14), created that way by T001's migration.

---

## 8. Change Log

What changed in this schema and catalog after the first ERD review, and where it lives. **No migration had run anywhere** when these changes were made, so schema changes were folded into the two original migrations instead of adding new ones:
- `backend_auth/src/migrations/1795800000000-CreateServiceProviderJobRoles.ts` (T001): the six tables, both enums, FKs and indexes
- `backend_auth/src/migrations/1795810000000-SeedServiceProviderPermissionCatalog.ts` (T002): the catalog rows

Once these migrations have run on any database, a schema change needs a **new** migration; don't edit these two again. They were committed on 2026-12-13, so later changes (from `ServiceProviderUserBranch` on) get their own migration.

| Date | Change | Why | Where |
|---|---|---|---|
| 2026-12-08 | Catalog: Wallet gets a **View** (`wallet.view`); Dashboard widget `least_consuming_stations` removed. Still 11 pages and 52 sub-permissions | The user's permission list (P002) | T002 seed, §6 |
| 2026-12-08 | Catalog: **Urdu labels** (`nameUrd`) for every page and sub-permission | Translated from the user's Arabic list (P002) | T002 seed |
| 2026-12-08 | Wallet follows the View rule; Download data still needs a Wallet tab | User decision (P004 rule 4) | No schema change: backend rule (T004) |
| 2026-12-08 | `ServiceProviderJobRole`: **`nameAr` required**; `nameEn` and `nameUrd` **nullable** | User decision (P001 rule 4, decision 14). First recorded as "English required", corrected the same day | T001 migration (first written as a separate T004 migration, folded in) |
| 2026-12-08 | `ServiceProviderJobRole`: new **`status`** column, enum `sp_job_role_status_enum` (`active`, `inactive`), default `active`, separate from `deletedAt` | User decision (P001 rule 12, decisions 19–20) | T001 migration (first written as a separate T005 migration, folded in) |
| 2026-12-08 | Effective permissions count only **active** roles | Decision 20 | No schema change: query in §5 (T008) |
| 2026-12-13 | New table **`ServiceProviderUserBranch`** (§3.8, decisions 21–24) | User: a sub-user works in one or more branches (P006 rules 17–20) | New Auth migration (T018) |
| 2026-12-13 | `ServiceProviderUser`: new **`allBranches`** column (boolean, default `false`), decisions 25–26 | User: a user can have all branches, now and in the future (P006 rule 26) | New Auth migration (T021) |
| 2026-12-14 | `ServiceProviderUser.status` (enum `sp_user_status_enum`, default `active`), decision 30 | User: deactivate / activate users (P006 rules 31–32, P002) | New Auth migrations (T025) |
| 2026-12-14 | Catalog labels: every **View** sub-permission is named after its page ("Workers view" / "الاطلاع على العمال" / "کارکنان دیکھیں"); codes unchanged | User: tell the 9 Views apart (P002 rule 9) | New Auth migration (T027) |
| 2026-12-14 | `users.activate_deactivate` dropped before it was ever run: only the main account changes a user's status (decision 30) | User: P006 rule 32 | T025's seed migration deleted (never committed or run) |
