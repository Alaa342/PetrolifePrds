# T032 — Sub-user login returns their pages and permissions

**Status:** Done
**Implements:** P006 rule 29 (sign in), P005 rules 1, 5, 11 (the permission set); user decision 2026-12-22
**Depends on:** T007, T008
**Owning service:** backend_auth

## What

When a sub-user signs in through `POST /api/v1/auth/login/service-provider`, the response's `user` object also carries their `pages` and `permissions`. These are the same two lists `GET /api/v1/profile/service-provider-user/permissions` returns (T008), so the front end has them right after login without a second call.

The main account's login doesn't change. Nothing is added to the token, and the backend still loads and checks the current set on every request (T008, T009).

## Why

- User, 2026-12-22: "I need to put inside the logged-in user his permissions." Agreed shape: `pages` and `permissions` inside the sub-user's `user` profile of the login response, filled from `getMyPermissions`.
- P005 rules 1, 5 and 11 (changed 2026-12-21): a sub-user's permissions are the `main.sub` keys of their Active roles, with or without an active branch. `getMyPermissions` (T008) already builds exactly this set, and the per-request check (`getAuthUser`) uses the same code (ERD decision 27). Reusing it keeps login, `/permissions` and the guard from ever disagreeing.
- P005 rule 9: changes take effect on the **next request**, so the login lists are a **snapshot from login time**. After a 403 the front end still reloads them from `/permissions` (T008 Swagger). The backend never reads the login lists back.
- P005 rule 2: the main account always has full access, and the front end can tell it apart by `userType: service_provider`, so its login is unchanged (user, 2026-12-22).

## How

### Database

No change. The task only reads data through `getMyPermissions`, which T008 already built. Checked ERD §5 (effective permissions) and `backend_auth/src/DataBase_Schema/ServiceProviderUser.ts`.

### Microservice (backend_auth)

- **RPC:** `AuthService.LoginServiceProvider`. Unchanged signature; the sub-user path is `ServiceProviderUserAccessService.login()` (`backend_auth/src/ServiceProviderUserAccess.service.ts`, called from `Auth.service.ts:830`).
- **Proto** `backend_auth/Proto/ServiceProvider.proto`, message `ServiceProviderUserLoginProfile`: add two fields after `serviceProviderId = 5`.
  - `repeated string pages = 6;`: main-permission codes (front-end routes, T031); always includes the Dashboard, `/service-distributer`.
  - `repeated string permissions = 7;`: `main.sub` keys, e.g. `/service-distributer-branches.add`.
- **Type** `IServiceProviderUserLogin` (same service file): add `pages: string[]` and `permissions: string[]` to `user`.
- **`login()` steps:**
  1. Unchanged: load the user, check the password, `status`, and the owner (not disabled, approved); create the `sessionId` and the credentials.
  2. New: `const { pages, permissions } = await this.getMyPermissions(UserTypesEnum.ServiceProviderUser, user.id)`. This is the same method `/permissions` uses, so it inherits every rule: Active roles only, soft-deleted catalog rows skipped, no branch gate (P005 rule 11).
  3. Return `user` with the existing five fields plus `pages` and `permissions`.

  No new checks and no new errors. Step 1 has already refused an Inactive user or an unusable owner, so `getMyPermissions` finds the user. Its existing `NotFoundException` (`test.ACCOUNT_NOT_FOUND`) stays as it is.

### Gateway (backend_bf_connection)

- **Route:** unchanged, `POST /api/v1/auth/login/service-provider` (`Modules/ServiceProvider/auth/service-provider-auth.controller.ts`). It passes the gRPC response through, so no controller change.
- **Access:** unchanged (public, throttled).
- **Proto:** mirror the two fields into `src/Proto/Auth/ServiceProvider.proto`, message `ServiceProviderUserLoginProfile`, with the same numbers (6, 7).
- **Interface:** `ServiceProviderUserLoginProfile` in `src/Common/Interfaces/Auth.interface.ts` gets `pages: string[]` and `permissions: string[]`.
- **Response entity:** `ServiceProviderUserLoginProfileDto` in `src/Common/swagger/Auth/auth.swagger.dto.ts` gets:
  - `pages`: `string[]`, example `['/service-distributer', '/service-distributer-branches']`
  - `permissions`: `string[]`, example `['/service-distributer-branches.view', '/service-distributer-branches.add']`
- **Swagger** (`ApiServiceProviderLoginDocs()` in `src/Common/swagger/Auth/login.swagger.ts`): replace "then load the pages and permissions the user may see" with:
  - `user.pages` and `user.permissions` are the user's pages and permission keys **at login**, the same lists as `GET /api/v1/profile/service-provider-user/permissions`
  - after any 403, reload them from that endpoint (P005 rule 9)
  - the main account's response has no such lists: it has every page and key

### i18n keys

None.

## Docs updated

None. No PRD rule, TRD decision or ERD table changes. The login response shape is recorded in this task. T008's "call it after login" stays true for reloads after a 403.
