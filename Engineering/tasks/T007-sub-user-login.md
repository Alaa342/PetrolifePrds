# T007 — Sub-user login (through the service-provider login)

**Status:** Done
**Implements:** P006 rules 29, 31; P005 rules 12, 13; ERD decisions 7, 28, 29, 30
**Depends on:** T001, T011, T025
**Owning service:** backend_auth
**Last groomed:** 2026-12-14

## What

Sub-users sign in on the **same service-provider login** as the main account, `POST /api/v1/auth/login/service-provider`, with email and password (user, 2026-12-14). Auth looks for a main account with that email first; if there's none, it looks for a sub-user. A sub-user gets a token of a new user type, `service_provider_user`, and the response says which type signed in.

After this task the gateway recognises a sub-user's token on every request, and loads the sub-user through Auth (`GetUser`) like the other account types. Refresh token and logout also work for the new type.

**Not** in this task:
- loading permissions and branches (T008, which extends what this task creates)
- forgot password (T023)
- unique emails and phones across both tables (T024)
- the `x-branch-id` header: sub-users don't use it, because they see all their branches at once (user, 2026-12-14: unlike company branch employees; P006 rules 20, 22)

## Why

- P006 rule 29 (user, 2026-12-14): one service-provider login screen. The system recognises whether the email is the main account's or a sub-user's. ERD decision 29: main account first, then sub-user. Decision 6 / T024 make sure there is only one match.
- P006 rule 14, ERD decision 6: sub-user emails are stored in lower case, so the lookup lower-cases the input and matches exactly.
- T011 hashes sub-user passwords with bcrypt and `SALT`, the way Auth's `GenerateHash` does (`backend_auth/src/Utilis/Hash.ts`), so `CompareHash` verifies them.
- P005 rule 12, ERD decision 28 (user, 2026-12-14): a sub-user whose main account is disabled or deleted can't sign in and is refused on every request. At login this is `ForbiddenException` `test.ACCOUNT_DISABLED`, the same as the branch-employee login when its owner isn't active (`BranchEmployee.service.ts`, `login`).
- P005 rule 13, ERD decision 28 (user, 2026-12-14): while the main account isn't **approved**, its sub-users **can't sign in at all** (an error), and any request is refused, even if it is moved back to pending after they signed in. Auth has no message for this yet, so a new key.
- P006 rule 31, ERD decision 30 (user, 2026-12-14): an **Inactive** sub-user can't sign in and is refused on every request. At login this is `ForbiddenException` `test.ACCOUNT_INACTIVE`, the same as an inactive branch employee (`BranchEmployee.service.ts`, `login`). On every request, `checkUserDecodedToken` already refuses `status = inactive` for drivers, workers and branch employees (`Auth.service.ts:2005-2012`), and sub-users join that list (the values match, decision 30).
- ERD decision 7: `ServiceProviderUser` has `sessionId` for login, and no `deviceToken`. A new login sets a new `sessionId` (one active session, as for the other types). That is also why a password change (T012) or a delete (T013) signs the user out: `checkUserDecodedToken` refuses a stale `sessionId` and `GetUser` skips deleted users.
- ERD decision 27: everything about loading a sub-user lives in one Auth service, `ServiceProviderUserAccess.service.ts`. This task creates it with the user and owner checks; T008 adds branches and permissions.

## How

### Database

No change: checked ERD §3.2 and `backend_auth/src/DataBase_Schema/ServiceProviderUser.ts` (`email`, `password`, `sessionId`, `serviceProviderId`, `deletedAt`).

### Microservice (backend_auth)

- **User type and token signature:**
  - `UserTypesEnum.ServiceProviderUser = 'service_provider_user'` (`src/Enums/UserTypesEnum.ts`)
  - `SignatureLevelEnum.serviceProviderUser = 'serviceProviderUser'` (`src/Enums/TokenEnums.ts`)
  - `Utilis/Token.Service.ts`: map the type to the signature (next to `:43`), and the signature to `SERVICE_PROVIDER_USER_ACESS_TOKEN_KEY` / `SERVICE_PROVIDER_USER_REFRESH_TOKEN_KEY` (next to `:86`)
  - add both keys to `src/config/.env.dev`, `.env.dev.server` and `.env.test`. **Not done by Claude:** `backend_auth/CLAUDE.md` forbids reading or editing `.env` files, so the user adds them (built 2026-12-14)
- **New** `src/ServiceProviderUserAccess.service.ts`, registered in `Auth.module.ts`, with `getAuthUser(userId)`:
  1. Load the `ServiceProviderUser` with `id` and `deletedAt IS NULL`, selecting `id`, `name`, `email`, `phoneNumber`, `serviceProviderId`, `allBranches`, `status` and `sessionId`. If it's missing → `null`.
  2. Load its main account: `ServiceProvider` with `id = serviceProviderId`, `disabledAt IS NULL`, `deletedAt IS NULL` and `status = StatusEnum.APPROVED`. If it's missing → `null`, so `checkUserDecodedToken` refuses the request (P005 rules 12–13).
  3. Return the user. T008 adds branches and permissions here.
- **`GetUser`** (`Auth.service.ts:1822`): add `case UserTypesEnum.ServiceProviderUser: return this.serviceProviderUserAccessService.getAuthUser(UserId);`, like the `BranchEmployee` case.
- **`LoginServiceProvider`** (the existing RPC). Built 2026-12-14 as `loginServiceProvider` calling `ServiceProviderUserAccessService.login()` when no main account has the email, the same way `loginCompany` calls `branchEmployeeService.login()`. Steps 2–5 live in that `login()`:
  1. Look up the main account by email, exactly as today. If found, continue unchanged.
  2. **Otherwise**, find the `ServiceProviderUser` with `email = lower(trim(input))` and `deletedAt IS NULL`. If none, or the password doesn't match (`CompareHash`) → the existing `test.INVALID_CREDENTIALS`, the same message as for the main account.
  3. If the user's `status` is `inactive` → `ForbiddenException` `test.ACCOUNT_INACTIVE` (P006 rule 31). Then load the main account (`deletedAt IS NULL`):
     - missing or disabled (`disabledAt` set) → `ForbiddenException` `test.ACCOUNT_DISABLED` (P005 rule 12)
     - `status` isn't `approved` → `ForbiddenException` `test.OWNER_NOT_APPROVED` (P005 rule 13)
  4. Set a new `sessionId` on the user, and sign access and refresh tokens with `UserType = service_provider_user`. Use the same token payload fields the other logins use.
  5. Return `{ credentials, userType: 'service_provider_user', user: { id, name, email, phoneNumber, serviceProviderId } }`.

  A main-account login now also returns `userType: 'service_provider'`.
- **`checkUserDecodedToken`** (`Auth.service.ts:2005-2012`): add `UserTypesEnum.ServiceProviderUser` to the types whose `status === StatusEnum.INACTIVE` is refused with `test.ACCOUNT_INACTIVE`.
- **`logout`** (`Auth.service.ts:2443` switch): add the `ServiceProviderUser` case. It resets `sessionId` on `ServiceProviderUser`, the way the other cases do.
- **Refresh token:** it goes through `GetUser` and `sessionId` with no per-type switch (`Auth.service.ts`, `refreshToken`), so it needs no change (checked 2026-12-14).
- **Proto** (`proto/ServiceProvider.proto`, `ServiceProviderLoginData`):
  - add `string userType = 3;`
  - add `ServiceProviderUserLoginProfile user = 4;`, where `ServiceProviderUserLoginProfile { string id; string name; string email; string phoneNumber; string serviceProviderId; }`
  - `serviceProvider` (field 2) stays empty for a sub-user

### Gateway (backend_bf_connection)

- **Enums:** `UserTypesEnum.ServiceProviderUser` (`src/Common/Enums/UserTypeEnum.ts`) and `SignatureLevelEnum.serviceProviderUser` (`SignatureEnum.ts`), with the same values as Auth.
- **Token keys:** `Common/Utilis/TokenService.ts` `GetTokenKeys` gets the new case (next to `:80`). Add the same two keys to `src/config/.env.dev` and `.env.dev.server`.
- **Swagger token map:** `Common/swagger/setup/swagger-access.ts`, the new type → signature (next to `:35`).
- **Shared auth:** add `UserTypesEnum.ServiceProviderUser` to the `@Auth` roles of `logout` and `refresh-token` in `Modules/Shared/auth/shared-auth.controller.ts` (`:121`, `:154`).
- **Review status:** `AccountStatus.Guard.ts` needs no change. A sub-user whose main account isn't approved never gets past login or `GetUser` (P005 rule 13).
- **Proto:** the same `ServiceProviderLoginData` change in `src/Proto/Auth/ServiceProvider.proto`.
- **Login route:** unchanged, `POST /api/v1/auth/login/service-provider` (`Modules/ServiceProvider/auth/service-provider-auth.controller.ts:74`). Its response entity gets:
  - `userType` (`'service_provider' | 'service_provider_user'`)
  - an optional `user` (`ServiceProviderUserLoginProfileEntity`)
  - `serviceProvider` documented as present only for the main account
- **Swagger** of that login:
  - main accounts and their users sign in here with email and password
  - `userType` says which one signed in
  - a user then calls the "my permissions" endpoint (T008) to know their pages
  - a user can't sign in while their main account is disabled or not approved (an error)
  - send the token with the new signature prefix

Feature screens (stations, wallet, …) aren't opened to the new type here: that is T009 and the per-screen follow-ups.

### i18n keys

- `test.OWNER_NOT_APPROVED` (backend_auth, ar + en): en "Your service provider's account is not approved yet.", ar "حساب مقدم الخدمة لم تتم الموافقة عليه بعد."
- Reused: `test.INVALID_CREDENTIALS`, `test.ACCOUNT_DISABLED`, `test.ACCOUNT_INACTIVE` (backend_auth).

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rules 29–30 and acceptance criteria; Open Question 1 closed (user, 2026-12-14).
- [ERD](../Database/JobRolesAndPermissions/erd.md): decision 29 (sub-users sign in through the main account's login).
