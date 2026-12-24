# T023 — Sub-user forgot password (through the service-provider flow)

**Status:** Done
**Implements:** P006 rules 16, 30; ERD decision 29
**Depends on:** T007, T024
**Owning service:** backend_auth

## What

A sub-user who forgot their password resets it on the **same service-provider forgot-password flow** as the main account, with an SMS code to their phone (user, 2026-12-14):
1. `SendOtp` (purpose `forgot-password`, user type `service_provider`)
2. `VerifyOtp` → `idToken`
3. `POST /api/v1/auth/forgot-password/service-provider` with `{ idToken, newPassword }`

Today step 3 only finds a main account by the verified phone. After this task, when no main account has that phone, it finds the **sub-user** with it, sets their new password and signs them out of any open session. Steps 1–2 already accept a sub-user's phone after T024. No new route or request shape.

## Why

- P006 rule 30 (user, 2026-12-14): a sub-user can reset their own password from the service-provider forgot-password screen, with an SMS code to their phone.
- ERD decision 29: like login, the main account is looked up first, then the sub-user. Decision 6 / T024 (user, 2026-12-14: phones unique across both) guarantee one match.
- T024 makes `phoneExistsForUserType(…, ServiceProvider)` also find sub-users, so `SendOtp` for forgot-password accepts a sub-user's phone (it requires "used"). Without T024, step 1 would refuse the sub-user's phone.
- P006 rule 16: a password change signs the user out. The reset sets `sessionId = null`, as T012 does, so `checkUserDecodedToken` refuses any token from before.
- T011 stores sub-user passwords as bcrypt with `SALT`, the same as `GenerateHash` (`backend_auth/src/Utilis/Hash.ts`), so the new password works with T007's login.
- Sub-user phones are stored as `+9665XXXXXXXX` (`normalizeSaPhone`). The verified phone is compared in both forms, `+9665…` and `05…`, so the lookup doesn't depend on the form the OTP was sent with.

## How

### Database

No change: checked `backend_auth/src/DataBase_Schema/ServiceProviderUser.ts` (`phoneNumber`, `password`, `sessionId`, `deletedAt`).

### Microservice (backend_auth)

**`ServiceProviderForgotPassword`** (`Auth.service.ts:2150`). Built 2026-12-14: steps 3–6 for the sub-user live in `ServiceProviderUserAccessService.forgotPassword(phoneNumber, newPassword)` (T007's access service, ERD decision 27), which the method calls when no main account has the phone. The response type is `IServiceProvider | IServiceProviderUserResetProfile`:
1. Verify `idToken` (unchanged) → `phoneNumber`.
2. Find the main account by phone, unchanged. If found, continue exactly as today.
3. **Otherwise**, find the `ServiceProviderUser` with `phoneNumber IN (+9665…, 05…)` and `deletedAt IS NULL`. If none → the existing `test.ACCOUNT_NOT_FOUND`.
4. Its main account must be active (`disabledAt IS NULL`, `deletedAt IS NULL`), the same check as login (P005 rule 12). If not → `ForbiddenException` `test.ACCOUNT_DISABLED`.
5. Set `password = GenerateHash(newPassword)` and `sessionId = null`. If the update affected nothing → the existing `test.PASSWORD_UPDATE_FAILED`.
6. Return the response in the existing `ServiceProviderLoginProfile` shape, with only `id`, `name`, `email` and `phoneNumber` filled for a sub-user. The main-account fields (brand, city, documents, status) stay empty.

No proto change: the request (`ForgotPasswordRequest`) and response (`ServiceProviderForgotPasswordResponse`) stay as they are.

### Gateway (backend_bf_connection)

- No code change: the route `POST /api/v1/auth/forgot-password/service-provider` (`service-provider-auth.controller.ts:103`) and its DTO stay.
- **Swagger** (`ApiServiceProviderForgotPasswordDocs`), and the `SendOtp` docs for `service_provider`, must say:
  - it works for the main account and for its users, found by the verified phone
  - for a user, the new password signs them out of any open session
  - a user whose main account is disabled is refused

### i18n keys

None new. Reused: `test.ACCOUNT_NOT_FOUND`, `test.ACCOUNT_DISABLED`, `test.PASSWORD_UPDATE_FAILED`.

## Docs updated

- See [T007](T007-sub-user-login.md): P006 rules 29–30 and ERD decision 29 were added together for sign-in and forgot password.
