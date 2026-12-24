# T017 — Open the Users endpoints to sub-users

**Status:** Ready
**Implements:** P006 rules 5–8, 16, 19, 21, 23, 24, 26, 28, 32; P002 (Users: View, Add, Edit, Delete, Download); P005 rules 7–8
**Depends on:** T007, T009, T011, T012, T013, T014, T015, T019, T022, T026
**Owning service:** backend_bf_connection (gateway access); backend_service_provider (the create checks)
**Last groomed:** 2026-12-13

## What

T011–T015 build the Users endpoints for the **main account only**: create, edit, delete, list/details, download. This task lets a **sub-user** call each of them too, when their job roles give the matching Users permission.

Most of it is a gateway change:
- the sub-user type in `@Auth`
- `@SpPermission(...)` on each endpoint
- `@ServiceProviderId()` for the owner

The protos of create, edit and delete already carry `actorId` (built by T011, T012, T013). One microservice change is needed, in **create**: a sub-user can give only their own active branches, and never all branches.

## Why

- User, 2026-12-08: the Users endpoints were built for the main account first, and the sub-user side is added once the guard exists (T009).
- P006 rule 5: Users → Add creates a user and Users → Edit changes a user's details. P006 rule 8 + P002: View, Delete and Download stay as listed.
- P006 rules 7 and 16: a sub-user with Users → Edit can edit their own details, including their password. Changing their own password signs them out (T012 clears `sessionId`).
- P006 rule 28 (user, owner's decision, 2026-12-13): a sub-user with Users → Delete can delete **their own account**. They are then signed out, because Auth's sub-user lookup skips deleted users (T007). So delete needs no "self" check.
- P006 rule 32 (user, 2026-12-14, updated the same day): only the main account changes a user's status. A sub-user never can, themselves included, and there is no catalog permission for it. So `PATCH …/:id/status` (T026) stays main-account only.
- P006 rule 6: the main account is protected. It isn't a `ServiceProviderUser` row, so these endpoints can never reach it (ERD §4).
- P006 rules 3–4 and 19: no Users permission ever allows assigning roles or branches. `PUT …/:id/job-roles` (T010) and `PUT …/:id/branches` (T020, T022) stay main-account only.
- P006 rule 23 (user, 2026-12-13): the Users screens aren't limited by branch: they filter only by `serviceProviderId`, as T014 built.
- P006 rules 21, 23 (changed 2026-12-21, user): a sub-user with no active branch keeps their permissions, so each Users endpoint is allowed by its Users permission alone, on all the provider's users. Create still applies rule 24 to the branches sent.
- P006 rule 24 (user, 2026-12-13): a sub-user creating a user can give **only their own active branches**, at least one. "Their own" means the sub-user's branches as ERD decision 26 defines them. With `allBranches`, that is every active branch of the provider.
- P006 rule 26 (user, 2026-12-13): only the main account can give **all branches**. A sub-user's create with `allBranches: true` is refused.
- P005 rules 7–8: every action is checked, and a refused one gets the one generic message (T009, `auth.NO_PERMISSION`).

## How

### Database

No change: checked ERD §3.2, §3.8 and decisions 25–26.

### Gateway (backend_bf_connection)

On `src/Modules/ServiceProvider/service-provider-user/service-provider-user.controller.ts`:

| Endpoint | Built by | Access after this task |
|---|---|---|
| `POST /api/v1/dashboard/service-provider-user` | T011, T019, T022 | `@SpPermission('users.add')` |
| `PATCH /api/v1/dashboard/service-provider-user/:id` | T012 | `@SpPermission('users.edit')` |
| `DELETE /api/v1/dashboard/service-provider-user/:id` | T013 | `@SpPermission('users.delete')` |
| `GET /api/v1/dashboard/service-provider-user` and `GET …/:id` | T014 | `@SpPermission('users.view')` |
| download (T015 route) | T015 | `@SpPermission('users.download')` |
| `PUT …/:id/job-roles`, `PUT …/:id/branches`, `PATCH …/:id/status` | T010, T020, T022, T026 | **not opened**: stay `@Auth({ Role: [UserTypesEnum.ServiceProvider] })` |

- **Access:** on each opened endpoint, `@Auth({ Role: [UserTypesEnum.ServiceProvider, UserTypesEnum.ServiceProviderUser] })` (the user type from T007).
- **Owner and actor:**
  - `serviceProviderId` comes from `@ServiceProviderId()` (T009) instead of `currentUser.id`
  - `actorId` stays `currentUser.id`, which is now the sub-user's ID when a sub-user calls
- **Swagger** of each opened endpoint:
  - "main account, or a sub-user with Users → X"
  - 403 with the generic message (T009) when the sub-user lacks the permission
  - **Create:** a sub-user can give only their own active branches and never `allBranches`
  - **Edit:** own account included; changing your own password signs you out
  - **Delete:** own account included; deleting yourself signs you out

### Microservice (backend_service_provider)

**`createServiceProviderUser`** (`service-provider-user.service.ts`). The caller is a sub-user when `actorId !== serviceProviderId`; the main account's ID is the `serviceProviderId` (ERD decision 2). In that case, inside the existing transaction and before saving:
1. If `allBranches` is true → `BadRequestException` `spUser.ALL_BRANCHES_NOT_ALLOWED` (P006 rule 26).
2. Load the actor: the `ServiceProviderUser` with `id = actorId`, the same `serviceProviderId`, and `deletedAt IS NULL`.
3. Find the actor's own active branches (ERD decision 26):
   - if the actor has `allBranches`: every `Branch` of the provider that isn't deleted or paused, and the existing T019 check already guarantees that
   - otherwise: the actor's `ServiceProviderUserBranch` rows joined to active `Branch` rows
4. Any sent `branchId` not among them → `BadRequestException` `spUser.BRANCH_NOT_ALLOWED` (P006 rule 24).

Then the T019/T022 steps run unchanged. Nothing else in the microservice changes:
- edit, delete, list and details already scope by `serviceProviderId` and record `actorId`
- delete has no self check (P006 rule 28)

### i18n keys

- `spUser.ALL_BRANCHES_NOT_ALLOWED`: only the main account can give all branches (ar + en)
- `spUser.BRANCH_NOT_ALLOWED`: you can give only your own branches (ar + en)

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rule 23 gets the rule 21 exception, new rule 28 (deleting yourself is allowed), 2 acceptance criteria; Open Question 6 closed (user, 2026-12-13).
- [ERD §4](../Database/JobRolesAndPermissions/erd.md): a sub-user with no active branch keeps their Users permissions (P006 rule 21, changed 2026-12-21).
