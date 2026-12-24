# T024 — Email and phone unique across main accounts and sub-users

**Status:** Done
**Implements:** P006 rule 15; ERD decision 6
**Depends on:** T011, T012, T019
**Owning service:** backend_service_provider, backend_auth, backend_user

## What

An email or phone number can belong to **either** a service-provider main account **or** a sub-user, never both (user, 2026-12-14). Today sub-users are checked only against other sub-users, and main accounts only against other main accounts. After this task, every place that sets or changes one of them also checks the other table:

| Where | Service | Today checks | Adds a check against |
|---|---|---|---|
| Create sub-user (`createServiceProviderUser`, T011/T019/T022) | backend_service_provider | sub-users | main accounts (email, phone) |
| Edit sub-user (`updateServiceProviderUser`, T012) | backend_service_provider | sub-users | main accounts (email, phone) |
| Main-account sign-up (`ServiceProviderSignUp`, `Auth.service.ts:346`) | backend_auth | main accounts (email) | sub-users (email) |
| OTP phone check (`phoneExistsForUserType`, `Otp.service.ts`) for `service_provider` | backend_auth | main accounts | sub-users (phone) |
| Main-account profile email change (`updateServiceProviderProfile`, `service-provider.service.ts:92`) | backend_user | main accounts | sub-users (email) |
| Main-account phone change (`changeServiceProviderPhoneNumber`, `service-provider.service.ts:236`) | backend_user | main accounts | sub-users (phone) |

No endpoint or request shape changes.

## Why

- P006 rule 15, ERD decision 6 (user, 2026-12-14): email and phone are unique across sub-users **and** main accounts, both ways, because both sign in on the same service-provider login screen (P006 rule 29) and reset their password by phone (P006 rule 30). One email or phone must lead to one account (ERD decision 29).
- ERD decision 6: the partial unique indexes only cover the sub-user table. Uniqueness across two tables can't be a DB constraint, so it is an app check in each place either side is written (ERD §4).
- Deleted accounts don't count (`deletedAt IS NULL`), as in each existing check. Email is compared ignoring case: sub-user emails are stored in lower case (decision 6), and main-account emails are compared with `ILike`, as the existing checks do (`service-provider.service.ts:124`, `Auth.service.ts` sign-up).
- Phones: sub-user phones are stored as `+9665XXXXXXXX` (`normalizeSaPhone`). Main-account phones are compared in **both** forms, `+9665XXXXXXXX` and `05XXXXXXXX`, so the check doesn't depend on how a main account's phone was stored.
- The OTP phone check is shared by sign-up, change-phone and forgot-password for `service_provider`. If it also finds sub-users:
  - sign-up and change-phone **refuse** a phone a sub-user has (they require "not used")
  - forgot-password (T023) **accepts** it (it requires "used")

## How

### Database

No change: checked ERD §3.2 and `backend_auth/src/DataBase_Schema/ServiceProvider.ts` / `ServiceProviderUser.ts`.

Mirror entities, no DB change:
- `backend_service_provider/src/database/schema/ServiceProvider.schema.ts`, a new mirror of `service_provider` with `id`, `email`, `phoneNumber`, `deletedAt`. Register it in `app.module.ts` and export it from `schema/index.ts`. Today this service has no mirror for it (`ServiceProviderUser.schema.ts` comment).
- `backend_user/src/DataBase_Schema/ServiceProviderUser.ts`, a new mirror of `ServiceProviderUser` with `id`, `email`, `phoneNumber`, `deletedAt`, registered in `backend_user`'s TypeORM entities.

### Microservice (backend_service_provider)

- **`createServiceProviderUser`**, inside its transaction, after the existing sub-user checks:
  - a `ServiceProvider` with `email ILIKE <email>` and `deletedAt IS NULL` → `BadRequestException` `spUser.EMAIL_TAKEN`
  - a `ServiceProvider` with `phoneNumber IN (+9665…, 05…)` and `deletedAt IS NULL` → `spUser.PHONE_TAKEN`
- **`updateServiceProviderUser`**: the same two checks, for the fields that were sent.
- The existing keys mean "another user already uses this", which also fits a main account.

### Microservice (backend_auth)

- **`ServiceProviderSignUp`** (`Auth.service.ts:346`), after the existing duplicate check: a `ServiceProviderUser` with that email (lower-cased) **or** that phone (both forms), with `deletedAt IS NULL` → `ConflictException` with `test.EMAIL_ALREADY_EXISTS` / `test.PHONE_NUMBER_ALREADY_EXISTS`, the same as the main-account duplicates there. The phone is also checked here, not only by the OTP step, because the sign-up can skip phone verification (`skipPhoneVerification`) (built 2026-12-14).
- A shared helper `saPhoneForms(phone)` returns both forms (`+9665…`, `05…`). It is identical in each service's `regix.ts` (`backend_service_provider/src/common/Utilis`, `backend_auth/src/Utilis`, `backend_user/src/Utilis`).
- **`phoneExistsForUserType`** (`Otp.service.ts`), `UserTypesEnum.ServiceProvider` case: return `true` when a `service_provider` **or** a `ServiceProviderUser` with that phone and `deletedAt IS NULL` exists. Compare the sub-user in its stored `+9665…` form. The callers stay unchanged; see Why.

### Microservice (backend_user)

- **`updateServiceProviderProfile`**: when `email` is sent, also check for a `ServiceProviderUser` with that email (lower-cased) and `deletedAt IS NULL` → the existing `test.EMAIL_ALREADY_EXISTS`.
- **`changeServiceProviderPhoneNumber`**: next to the existing check at `:257`, a `ServiceProviderUser` with the new phone and `deletedAt IS NULL` → the existing `test.PHONE_NUMBER_ALREADY_EXISTS`.

### Gateway (backend_bf_connection)

No change. Swagger for create and edit sub-user: add "or a service provider account" to the 400 for an email or phone that is already used. For sign-up and profile change: "or a service-provider user".

### i18n keys

None new. Reused: `spUser.EMAIL_TAKEN`, `spUser.PHONE_TAKEN` (backend_service_provider), `test.EMAIL_ALREADY_EXISTS`, `test.PHONE_NUMBER_ALREADY_EXISTS` (backend_auth, backend_user).

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rule 15 now covers main accounts, both ways; acceptance criterion (user, 2026-12-14).
- [ERD](../Database/JobRolesAndPermissions/erd.md): decision 6 (unique across both, as an app check), decision 29, a §4 row.
