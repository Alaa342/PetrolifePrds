# T033 — Sub-user login returns their Active job roles

**Status:** Done
**Implements:** P006 rule 29 (sign in), P005 rule 1 / P001 rule 12 (only Active roles count); user decision 2026-12-22
**Depends on:** T032
**Owning service:** backend_auth

## What

When a sub-user signs in through `POST /api/v1/auth/login/service-provider`, the response's `user` object also carries `jobRoles`: the user's **Active** job roles, each with `id`, `nameAr`, `nameEn` and `nameUrd`. These are the roles the `permissions` list (T032) comes from.

The main account's login doesn't change. Like `pages` and `permissions`, the list is a snapshot from login time.

## Why

- User, 2026-12-22: "I need also to return its job roles". Asked which roles; answered **Active roles only**.
- P005 rule 1, P001 rule 12: only Active roles give permissions. An Inactive role stays assigned but grants nothing. Returning only Active roles keeps `jobRoles` consistent with `permissions` from the same response (T032). Deleted roles are never returned (ERD §5).
- P005 rule 9: roles can change after login, so the list is a login-time snapshot. The backend never reads it back; the per-request check (T008) always uses the current roles.
- Shape: the same role fields the sub-user details endpoint uses (`UserJobRoleRef` in `backend_service_provider/proto/service-provider-user.proto`: `id`, `nameAr`, optional `nameEn`, optional `nameUrd`), without a status, because every returned role is Active.

## How

### Database

No change. The task reads `ServiceProviderUserJobRole` joined to `ServiceProviderJobRole`, already in Auth's master entities (`backend_auth/src/DataBase_Schema/ServiceProviderUserJobRole.ts`, `ServiceProviderJobRole.ts`; `nameEn` and `nameUrd` are nullable, `status` is `sp_job_role_status_enum`).

### Microservice (backend_auth)

- **RPC:** `AuthService.LoginServiceProvider`, unchanged. The sub-user path is `ServiceProviderUserAccessService.login()` (`backend_auth/src/ServiceProviderUserAccess.service.ts`).
- **Proto** `backend_auth/Proto/ServiceProvider.proto`:
  - new message `ServiceProviderUserLoginJobRole { string id = 1; string nameAr = 2; optional string nameEn = 3; optional string nameUrd = 4; }`
  - `ServiceProviderUserLoginProfile` gets `repeated ServiceProviderUserLoginJobRole jobRoles = 8;`
- **Type** `IServiceProviderUserLogin.user` gets `jobRoles: { id: string; nameAr: string; nameEn?: string; nameUrd?: string }[]`.
- **`login()`**, after the `getMyPermissions` call from T032:
  1. Load the roles inline, with a raw query like the other queries in this file: `ServiceProviderUserJobRole ujr` JOIN `ServiceProviderJobRole jr` ON `jr.id = ujr.jobRoleId AND jr.deletedAt IS NULL AND jr.status = 'active'`, WHERE `ujr.userId = $1`, selecting `jr.id`, `jr.nameAr`, `jr.nameEn` and `jr.nameUrd`, ordered by `jr.nameAr`.
  2. Map a `null` `nameEn` / `nameUrd` to `undefined`, so the optional proto fields are left unset.
  3. Return them as `user.jobRoles`. A user with no Active role gets `[]`.

  No new checks and no new errors.

### Gateway (backend_bf_connection)

- **Route:** unchanged, `POST /api/v1/auth/login/service-provider`, a pass-through. No controller change.
- **Proto:** mirror the new message and field 8 into `src/Proto/Auth/ServiceProvider.proto`, field for field.
- **Interface:** `ServiceProviderUserLoginProfile` in `src/Common/Interfaces/Auth.interface.ts` gets `jobRoles: { id: string; nameAr: string; nameEn?: string; nameUrd?: string }[]`.
- **Response entity:** in `src/Common/swagger/Auth/auth.swagger.dto.ts`:
  - a new `ServiceProviderUserLoginJobRoleDto` with `id`, `nameAr`, and optional `nameEn` and `nameUrd`
  - `ServiceProviderUserLoginProfileDto.jobRoles` with `type: [ServiceProviderUserLoginJobRoleDto]`
- **Swagger** (`ApiServiceProviderLoginDocs()` in `src/Common/swagger/Auth/login.swagger.ts`): add that `user.jobRoles` lists the user's **Active** job roles at login, the roles `permissions` come from. Inactive roles aren't listed.

### i18n keys

None.
