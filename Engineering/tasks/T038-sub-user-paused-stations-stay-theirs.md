# T038 — A sub-user's paused stations stay theirs

**Status:** Done
**Implements:** P006 rule 21, P005 rule 11, P012 rule 1, P010 rule 4 (as changed by the user, 2026-12-22)
**Depends on:** T008
**Owning service:** backend_auth

## What

A sub-user's stations (`branchIds`, loaded by Auth on every request) become their stations that **aren't deleted**, paused ones included. Only a deleted station drops out. So a paused station stays in their list, opens normally, and can be resumed (T037).

Assigning stays as it is: a paused station still can't be newly given to a user, or kept when the user's branches are saved (P006 rule 18).

## Why

- **User, 2026-12-22:** "what I meant by active [is] not deleted". A paused station "appears normally" for a sub-user who is assigned to it: it is listed and can be opened, "only if they are assigned to that station".
- **User, 2026-12-22:** P006 rule 18 "is right": only active (not deleted, not paused) stations can be assigned, on every save. Asked again with the consequence (a paused station the user already has must be removed before their branches are saved, and they then lose it), the user kept it as it is.
- This replaces "a deleted or paused branch gives nothing" (P006 rule 21, user 2026-12-13) with "a deleted branch gives nothing".
- T037 needs it: a sub-user with Pause temporarily resumes their own paused station, which the gateway can only check if the station is still in their list.
- **Code today:** `getAuthUser` loads only stations with `deletedAt IS NULL AND disabledAt IS NULL`, both with all branches and through `ServiceProviderUserBranch` (`backend_auth/src/ServiceProviderUserAccess.service.ts:112-125`, ERD decision 26).
- Every gateway check that limits a sub-user by station reads that one list (`currentUser.assignedBranchIds`, from `branchIds`): station list and details (T034), station edit, shifts (T030), Wallet and Orders (`wallet.controller.ts`, `order.controller.ts`). So changing the list changes all of them at once, which is what the user asked for ("appears normally").

## How

### Database

No change. Checked `backend_auth/src/DataBase_Schema/Branch.ts` (`disabledAt`, `deletedAt`) and `ServiceProviderUserBranch`: only the query changes.

### Auth (backend_auth)

- `ServiceProviderUserAccess.service.ts`, `getAuthUser`, the `branchRows` queries (lines 112-125):
  1. with `allBranches`: every `Branch` with the user's `serviceProviderId` and `deletedAt IS NULL` (drop `AND b."disabledAt" IS NULL`)
  2. otherwise: the user's `ServiceProviderUserBranch` rows joined to a `Branch` with `deletedAt IS NULL` (drop `AND b."disabledAt" IS NULL`)
  3. update the comment above them: the user's stations that aren't deleted, paused ones included (P006 rule 21, user 2026-12-22)
- Login (T007, T032) and every request go through `getAuthUser`, so both get the new list.
- Assigning is unchanged: create with branches (T019) and set branches (T020) still accept only `deletedAt IS NULL AND disabledAt IS NULL` (ERD decision 23, P006 rule 18).

### Gateway (backend_bf_connection)

No change. Station list and details (T034) already filter by `assignedBranchIds`, and the dashboard returns `disabledAt`, so a paused station shows as paused (P012 rule 3).

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rule 21 (only a deleted branch gives nothing), acceptance criteria, Open Question 10.
- [P005](../../prd/ServiceProvider/JobRolesAndPermissions/P005-access-by-job-role.md): rule 11.
- [P010](../../prd/ServiceProvider/Stations/P010-pause-resume-station.md): rules 2 and 4.
- [P012](../../prd/ServiceProvider/Stations/P012-station-list-and-details.md): rule 1 and the paused-station acceptance criterion.
- [Job roles ERD](../Database/JobRolesAndPermissions/erd.md): decision 26 and the `ServiceProviderUserBranch` notes.
