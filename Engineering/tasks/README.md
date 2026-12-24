# Tasks

Planned backend tasks. Each one has What → Why → How and is built with the implement-task skill once it is **Ready**.
Business rules: [prd](../../prd/index.md) · Technical decisions: [trd](../../trd/index.md) · [Architecture](../architecture.md)

Rows are in **build order** (`#`): build top to bottom. Task IDs never change, so an ID out of sequence is expected; the order comes from `#` and **Depends on**.

| # | ID | Task | Status | Depends on |
|---|------|------|--------|------------|
| 1 | [T001](T001-job-roles-tables.md) | Create the six job-roles and permissions tables (Auth entities + migration) and their mirror entities in Service Provider | Done | none |
| 2 | [T002](T002-seed-permission-catalog.md) | Fill the permission catalog (11 main permissions and their 52 sub-permissions) with an Auth migration | Done | T001 |
| 3 | [T003](T003-get-permission-catalog.md) | Endpoint: main account gets the permission catalog for the job role form | Done | T001 |
| 4 | [T004](T004-create-edit-job-role.md) | Endpoints: main account creates and edits a job role, with the permission-set checks | Done | T001 |
| 5 | [T005](T005-list-get-job-roles.md) | Endpoints: main account lists its job roles and gets one | Done | T001 |
| 6 | [T016](T016-job-role-status.md) | Endpoint: main account sets a job role Active or Inactive | Done | T005 |
| 7 | [T006](T006-delete-job-role.md) | Endpoint: main account deletes a job role that no user has | Done | T001 |
| 8 | [T011](T011-create-sub-user.md) | Endpoint: main account creates a sub-user | Done | T001 |
| 9 | [T010](T010-assign-job-roles.md) | Endpoint: main account sets the job roles of a sub-user (assign / remove) | Done | T001, T011 |
| 10 | [T012](T012-edit-sub-user.md) | Endpoint: main account edits a sub-user's details (a password change signs the user out) | Done | T010, T011 |
| 11 | [T018](T018-sub-user-branches-table.md) | Create the sub-user ↔ branch table (Auth entity + migration) and the mirror entities in Service Provider | Done | T001 |
| 12 | [T019](T019-create-sub-user-with-branches.md) | Creating a sub-user now requires at least one of the provider's active branches | Done | T011, T018 |
| 13 | [T020](T020-set-sub-user-branches.md) | Endpoint: main account sets the branches of a sub-user (at least one, all active) | Done | T010, T018, T019 |
| 14 | [T021](T021-sub-user-all-branches-column.md) | Add the "all branches" flag (`ServiceProviderUser.allBranches`) with an Auth migration and the mirror column | Done | T018 |
| 15 | [T022](T022-all-branches-on-create-and-set.md) | Create and set branches accept "all branches" instead of a branch list; the user returns `allBranches` | Done | T019, T020, T021 |
| 16 | [T013](T013-delete-sub-user.md) | Endpoint: main account soft-deletes a sub-user and removes their role and branch links | Done | T010, T011, T018 |
| 17 | [T014](T014-list-view-sub-users.md) | Endpoints: main account lists its sub-users (paged, search by email/phone; roles and `allBranches`) and gets one (roles, branches and `allBranches`) | Done | T010, T011, T018, T022 |
| 18 | [T015](T015-download-sub-users.md) | Endpoint: main account downloads the sub-users list | Draft | T014 |
| 19 | [T024](T024-unique-email-phone-across-main-and-sub-users.md) | Email and phone unique across service-provider main accounts and sub-users (create/edit sub-user, sign-up, OTP phone check, profile email/phone change) | Done | T011, T012, T019 |
| 20 | [T025](T025-sub-user-status-and-permission.md) | Sub-user `status` column (active/inactive), Auth migration; status is changed by the main account only | Done | T001, T002 |
| 21 | [T026](T026-set-sub-user-status.md) | Endpoint: main account sets a sub-user Active or Inactive (inactive signs them out); users return `status` | Done | T013, T014, T025 |
| 22 | [T007](T007-sub-user-login.md) | Sub-user login through the service-provider login (main account first, then sub-user); new user type service_provider_user | Done | T001, T011, T025 |
| 23 | [T023](T023-sub-user-forgot-password.md) | Sub-user forgot password through the service-provider flow (SMS code to their phone); signs them out | Done | T007, T024 |
| 24 | [T008](T008-sub-user-effective-permissions.md) | Load a sub-user's effective permissions and active branches on every request (in Auth), and an endpoint returning the user's pages and permission keys | Done | T007, T018, T021, T025 |
| 25 | [T009](T009-permission-guard.md) | Gateway @SpPermission guard (replaces @Auth on an endpoint): main account always allowed, sub-user needs every key, generic refusal message; @ServiceProviderId() | Done | T007, T008 |
| 26 | [T017](T017-users-endpoints-for-sub-users.md) | Open the Users endpoints (T011–T015) to sub-users with the matching Users permission; a sub-user creates users only in their own branches | Ready | T007, T009, T011, T012, T013, T014, T015, T019, T022, T026 |
| 27 | [T027](T027-name-view-permissions-by-page.md) | Catalog: name every View permission after its page (e.g. "Workers view"); labels only, codes unchanged | Done | T002 |
| 28 | [T028](T028-wallet-for-sub-users.md) | Open the service-provider Wallet screen to sub-users: @SpPermission per endpoint, @ServiceProviderId(), only their branches' orders, never the company balance | Draft | T008, T009 |
| 29 | [T029](T029-sp-permission-key-enum.md) | Gateway enum of every service-provider permission key (`stations.add`, …); `@SpPermission` accepts only its values | Done | T009 |
| 30 | [T030](T030-sub-user-create-station.md) | Sub-users with Add station: create a station (with its prices) and add its shifts, through `POST /branch` and `POST /branch/shifts` | Done | T008, T009, T029 |
| 31 | [T031](T031-main-permission-codes-as-routes.md) | Main-permission codes become the front-end routes (e.g. `/service-distributer-branches`); enum, Wallet rule and Dashboard page updated to match | Done | T029 |
| 32 | [T032](T032-sub-user-login-returns-permissions.md) | Sub-user login returns their `pages` and `permissions` in `user` (same lists as `/permissions`, snapshot at login); main account login unchanged | Done | T007, T008 |
| 33 | [T033](T033-sub-user-login-returns-job-roles.md) | Sub-user login also returns their **Active** job roles (`id`, names) in `user.jobRoles`; snapshot at login | Done | T032 |
| 34 | [T034](T034-sub-user-station-list-and-details.md) | Sub-users with Stations view list and open only their own active stations; deleted stations never counted (`total`) or opened by id | Done | T008, T009, T029, T030 |
| 35 | [T035](T035-station-audit-columns.md) | Station audit columns: add `createdByType`, `updatedById`, `updatedByType`, `updatedAt`, `disabledByType`, `deletedByType` (new `branch_actor_type_enum`); `CreatedById`, `disabledBy`, `deletedBy` stay | Done | none |
| 36 | [T036](T036-record-station-actor.md) | Record the real caller (id + type) on station create, edit, pause and delete; ownership checks move off `CreatedById` | Done | T035 |
| 37 | [T038](T038-sub-user-paused-stations-stay-theirs.md) | A sub-user's paused stations stay theirs: Auth's `branchIds` = their stations that aren't deleted (paused included); assigning still needs active | Done | T008 |
| 38 | [T037](T037-pause-resume-station-endpoint.md) | Pause and resume a station through its own endpoint, `PATCH /branch/:branchId/status` (Pause temporarily only; sub-users resume their own); `PATCH /branch` no longer takes `isDisabled`; a station with an order in progress can't be paused | Done | T029, T030, T036, T038 |
| 39 | [T039](T039-sub-user-station-shifts.md) | Shift endpoints: company, provider and sub-user via `@SpPermissionWithRoles` (Add creates, Edit changes/deletes), no branch employees; View lists them; a sub-user only touches shifts of their own stations (403) | Done | T009, T029, T030, T038 |
| 40 | [T040](T040-sub-user-image.md) | Sub-user image (optional): create and edit take an `image` file as multipart, the old file deleted on replace/delete; the gateway uploads it with Multer; new `ServiceProviderUser.image` column; returned in the sub-user login | In Progress | T011, T012, T013 |
