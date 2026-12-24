# T009 — Gateway permission guard for service-provider endpoints

**Status:** Done
**Implements:** P005 rules 2, 7–8; P006 rules 3–4, 19, 21, 32
**Depends on:** T007, T008
**Owning service:** backend_bf_connection
**Last groomed:** 2026-12-15

## What

A reusable decorator, `@SpPermission(...keys)`, that a service-provider endpoint uses **instead of** `@Auth` to say which sub-permission it needs (for example `stations.add`):
- the **main account** always passes
- a **sub-user** passes only if they have **every** required key
- anyone else is refused by the role check, as today
- a refused sub-user gets one generic message in the request's language

Plus a param decorator, `@ServiceProviderId()`, that gives controllers the acting service provider's ID for both kinds of caller.

Nothing uses them yet: T017 applies them to the Users endpoints, and each other screen gets its own follow-up task. Gateway only; no microservice or database change.

## Why

- P005 rule 2: the main account has full access without a role.
- P005 rule 7: every action is checked, not just the screen, and a refused action changes nothing. The guard runs before the gRPC call, so nothing is sent to a microservice.
- P005 rule 8 (Arabic: user, 2026-12-15): one generic message that never names the missing permission: *"You don't have permission to perform this action."* / *"ليس لديك صلاحية لتنفيذ هذا الإجراء."*
- Architecture §5: authorization happens only in the gateway; microservices trust it.
- T008 (built): on every request a sub-user's `currentUser` carries `permissions: string[]` (`main.sub` keys of their active roles), `serviceProviderId` and `branchIds`. Since 2026-12-21 (user, P006 rule 21) a sub-user with no active branch keeps their `permissions`; only `branchIds` is empty, so branch-limited endpoints return no branch data for them.
- P006 rules 3–4, 19, 32: no permission can open the job-role endpoints (T003–T006, T016), role assignment (T010), set branches (T020, T022) or set status (T026). They keep `@Auth({ Role: [UserTypesEnum.ServiceProvider] })`.
- Existing controllers use `currentUser.id` as the service provider's ID; for a sub-user it's `currentUser.serviceProviderId` (T008), so controllers need one place that picks the right one.

## How

### Database

No change: the guard reads what T008 already loads.

### Gateway (backend_bf_connection)

- **Guard** `src/Common/Guards/SpPermission.Guard.ts`, `SpPermissionGuard`:
  1. Read the required keys from the metadata the decorator sets (`Reflector.getAllAndOverride`, handler then class). None → allow.
  2. `request.Credentials.decoded.UserType === UserTypesEnum.ServiceProvider` → allow (P005 rule 2).
  3. `UserTypesEnum.ServiceProviderUser` → allow if **every** required key is in `request.Credentials.user.permissions` (`string[]`).
  4. Otherwise → `ForbiddenException` with `test.NO_PERMISSION`, translated with the injected `I18nService` and the `accept-language` header (default `ar`), as `I18nThrottler.guard.ts:31-34` does. Never name the key.
  - Unlike the admins' `PermissionGuard` (`src/Common/Guards/Permission.Guard.ts`), `permissions` here are plain strings, not `{ path }` objects. That guard and `@Permission` stay unchanged.
- **Decorator** `src/Common/Decoratores/SpPermission.decorator.ts`:
  ```ts
  export const SpPermissionKeysName = 'SpPermissionKeys';
  export const SpPermission = (...keys: string[]) =>
    applyDecorators(
      Auth({ Role: [UserTypesEnum.ServiceProvider, UserTypesEnum.ServiceProviderUser] }),
      SetMetadata(SpPermissionKeysName, keys),
      UseGuards(SpPermissionGuard),
    );
  ```
  It **replaces** `@Auth` on the endpoint, so `AuthGuard` always runs before the permission check. Method-level guards run in the order the decorators apply (bottom to top), so a separate `@SpPermission` written under `@Auth` would run before the user is loaded. `@Permission` (`PermissionGuard.decorator.ts`) avoids the same problem by including `AuthGuard`.
- **Param decorator** `src/Common/Decoratores/ServiceProviderId.decorator.ts`, `@ServiceProviderId()`: `request.Credentials.user.id` for `ServiceProvider`, `request.Credentials.user.serviceProviderId` for `ServiceProviderUser`. The acting user (`actorId`) still comes from `@actor()` (`Actor.decorator.ts`), whose `id` is the sub-user's own ID.
- **Swagger:** nothing per endpoint here. Endpoints that adopt `@SpPermission` document the 403 with the generic message in their own `ApiXDocs()` (T017, per-screen tasks).
- Applying `@SpPermission` to existing screens (Stations, Workers, Wallet, …) is **not** part of this task: each needs a mapping of endpoints to sub-permissions and becomes its own follow-up task.

### Built (2026-12-15)

- The metadata key `SpPermissionKeysName` lives in `SpPermission.Guard.ts` and the decorator imports it, so the decorator and the guard don't import each other.
- Checked with a scratch script (not a repo test): on a method with `@SpPermission('users.add')` the guards run `AuthGuard → RolesGuard → AccountStatusGuard → BranchScopeGuard → SpPermissionGuard`. Main account → allowed; sub-user with the key → allowed; sub-user without it, or with empty permissions → 403 `test.NO_PERMISSION`.

### Microservice

No change.

### i18n keys

- `test.NO_PERMISSION` in `backend_bf_connection/src/i18n/en/test.json` ("You don't have permission to perform this action.") and `ar/test.json` ("ليس لديك صلاحية لتنفيذ هذا الإجراء."). The gateway has no `auth.json`; its general messages, including the guards', are in `test.json`.

## Docs updated

- [P005](../../prd/ServiceProvider/JobRolesAndPermissions/P005-access-by-job-role.md): rule 8 now has the Arabic text; Open Question 1 closed (user, 2026-12-15).
