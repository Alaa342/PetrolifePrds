# T011 — Create a sub-user

**Status:** Done
**Implements:** P006 rules 9, 14, 15; ERD §3.2, decision 6 (sub-user callers: T017)
**Depends on:** T001
**Owning service:** backend_service_provider
**Last groomed:** 2026-12-08

## What

An endpoint that creates a service-provider sub-user with name, phone, email and password. In this task only the **main account** can call it; letting a sub-user with Users → Add call it too is T017, after the permission guard (T009) exists (user, 2026-12-08: users are created before anything about their login or permissions is built). A new user always starts with no roles; the main account assigns them afterwards with T010. Nothing of this exists yet: no route, RPC, proto file, DTO or `spUser` i18n file. The table and both entities exist from T001.

## Why

- P006 rule 5: Users → Add creates a new user; P002 lists Add under Users. That caller is added by T017; the request already carries `actorId`, so T017 changes only the gateway access.
- P006 rule 9 (user, 2026-12-08): every new user starts with no roles, whoever creates them; creating never assigns roles.
- P006 rule 14 (user, 2026-12-08): the field rules are the same as a branch employee's account (`backend_bf_connection/src/Modules/BranchEmployee/dto/branch-employee.dto.ts`, `CreateBranchEmployeeDto`), with email required (ERD §3.2: `email` is `NOT NULL`).
- P006 rule 15 + ERD decision 6 (user, 2026-12-08): email and phone are unique among all providers' sub-users that aren't deleted, and only among them; email is compared ignoring case.
- ERD §3.2: `createdById` is the main account's or the sub-user's ID (no FK); the password is stored hashed.
- The sub-user will log in through Auth (T007, built later), which verifies passwords with `bcrypt` (`backend_auth/src/Utilis/Hash.ts`, `CompareHash`), so the hash written here must be a bcrypt hash. Not a build dependency: T007 reads what this task writes.

## How

### Database

No change: checked ERD §3.2 and `backend_auth/src/DataBase_Schema/ServiceProviderUser.ts`. Emails are stored in lower case and phones normalized (below), so the existing `UNIQUE (email)` / `UNIQUE (phoneNumber) WHERE "deletedAt" IS NULL` indexes already block case-only and format-only duplicates (ERD decision 6, updated).

The Service Provider mirror entity (`backend_service_provider/src/database/schema/ServiceProviderUser.schema.ts`) has no password hashing (only Auth's master entity hashes in `@BeforeInsert`), so the service hashes explicitly.

### Gateway (backend_bf_connection)

- **Route:** `POST /api/v1/dashboard/service-provider-user`
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })` on the method, like `job-role.controller.ts`. The gateway adds `serviceProviderId = currentUser.id` and `actorId = currentUser.id`. (T017 later adds the sub-user type, `@SpPermission('users.add')` and `@ServiceProviderId()`.)
- **Module:** `src/Modules/ServiceProvider/service-provider-user/` (controller, module, `dto/` one class per file + `index.ts`, `entities/`), imported in `service-provider.module.ts`, like `job-role/`.
- **Proto:** `service-provider-user.proto` (package `service_provider`, service `ServiceProviderUserService`). T010 uses the same file: whichever task is built first creates it, adds it to the service's `proto/index.proto`, and adds it to the `SERVICE_PROVIDER_PACKAGE` client's `protoPath` list in `src/Modules/client.module.ts`.
  - RPC `CreateServiceProviderUser(CreateServiceProviderUserRequest) returns (ServiceProviderUserResponse)`
  - `CreateServiceProviderUserRequest { serviceProviderId, actorId, name, email, phoneNumber, password }` (all required; `confirmPassword` is checked in the gateway only and not sent)
  - `ServiceProviderUser { id, serviceProviderId, name, email, phoneNumber, createdAt, updatedAt }`; `ServiceProviderUserResponse { message, statusCode, ServiceProviderUser data }`
- **DTO** `CreateServiceProviderUserDto` (`dto/create-service-provider-user.dto.ts`), the rules of `CreateBranchEmployeeDto` with email required:
  - `name`: trim; `@IsSafeString('name')`; 3–25 (`validation.NAME_MIN_LENGTH` / `NAME_MAX_LENGTH`); required (`validation.NAME_REQUIRED`)
  - `phoneNumber`: `@Transform(normalizeSaPhone)`; `SA_PHONE_PATTERN` (`validation.PHONE_SA`); required (`validation.PHONE_REQUIRED`)
  - `email`: trim + lower-case transform; `@IsEmail` (`validation.INVALID_EMAIL`); `@MaxLength(255)` (column length, ERD §3.2); required (`validation.EMAIL_REQUIRED`)
  - `password`: `@NewPasswordPolicy()` (8–25, upper, lower, digit, special)
  - `confirmPassword`: required, `@Match('password')` (`validation.PASSWORD_MATCH`)
  - All these keys already existed in the gateway's `src/i18n/*/validation.json` except `validation.EMAIL_MAX_LENGTH` (for `@MaxLength(255)`), added in both languages.
- **Response entity:** `ServiceProviderUserEntity { id, serviceProviderId, name, email, phoneNumber, createdAt, updatedAt }` + `ServiceProviderUserResponseEntity { message, statusCode, data }`. Never the password or `sessionId`.
- **Interface:** `src/Common/Interfaces/ServiceProvider/service-provider-user.interface.ts`: `CreateServiceProviderUserRequest = Omit<CreateServiceProviderUserDto, 'confirmPassword'> & { serviceProviderId, actorId }`.
- **Swagger:** main account only (for now); the user starts with **no roles** and only the main account assigns them (T010, P006 rules 3–4); email and phone must be unused by every other sub-user, email ignoring case; email is saved in lower case and phone as `+9665…`; 400 for validation or an email/phone already used; 401; 403 (not a service-provider main account).

### Microservice (backend_service_provider)

- **Module:** `src/modules/service-provider-user/` (service, controller, module, `dto/`, `entities/`), registered in `app.module.ts`, like `job-role/`.
- **Dependency:** add `bcrypt` (`^6.0.0`, the version Auth uses) and `@types/bcrypt`. Hash cost from the `SALT` env var, read the same way as Auth's `GenerateHash` (`Number(process.env.SALT)`); `SALT` must be set in this service's env (`src/config/.env.*`).
- **DTO** `CreateServiceProviderUserDto`: `serviceProviderId`, `actorId` (ULIDs, `Length(26,26)` + `Matches(ULID_PATTERN)` as in this service) + the same `name`, `phoneNumber`, `email`, `password` rules as the gateway (this service has no `IsSafeString` / `NewPasswordPolicy`; use the same patterns: `SA_PHONE_PATTERN`, `normalizeSaPhone`, `SAFE_TEXT_PATTERN` (the regex inside the gateway's `IsSafeString`) and the four `PASSWORD_*_PATTERN`s were copied into `src/common/Utilis/regix.ts`). Keys with the same names as the gateway, added to `src/i18n/{en,ar}/validation.json`, except the name's character rule, which uses `validation.NAME_INVALID` (the gateway's `UNSAFE_INPUT_FIELD` depends on its `FIELDS` map, which this service doesn't have; same text, "Name contains invalid characters").
- **RPC:** `ServiceProviderUserService.CreateServiceProviderUser`
1. If a `ServiceProviderUser` with `deletedAt IS NULL` has this `email` (already lower-case) → `BadRequestException` `spUser.EMAIL_TAKEN`; this `phoneNumber` → `spUser.PHONE_TAKEN` (P006 rule 15). The unique indexes are the backstop.
2. Hash the password with `bcrypt.hash(password, Number(process.env.SALT))`.
3. Insert the user (`serviceProviderId`, `name`, `email`, `phoneNumber`, hashed `password`, `createdById = actorId`). One row, no transaction.
4. Return the user without `password` and `sessionId`.

### i18n keys

- `spUser.CREATED`: success message (`src/i18n/{en,ar}/spUser.json`, new)
- `spUser.EMAIL_TAKEN`, `spUser.PHONE_TAKEN`
- Service Provider `validation.json`: `NAME_REQUIRED`, `NAME_MIN_LENGTH`, `NAME_MAX_LENGTH`, `NAME_INVALID`, `PHONE_REQUIRED`, `PHONE_SA`, `EMAIL_REQUIRED`, `INVALID_EMAIL`, `EMAIL_MAX_LENGTH`, `PASSWORD_REQUIRED`, `PASSWORD_MUST_BE_STRING`, `PASSWORD_MIN_LENGTH`, `PASSWORD_MAX_LENGTH`, `PASSWORD_NO_UPPERCASE`, `PASSWORD_NO_LOWERCASE`, `PASSWORD_NO_DIGIT`, `PASSWORD_NO_SPECIAL` (texts copied from the gateway)

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rule 9 (every new user starts with no roles), new rules 14 (user details) and 15 (uniqueness), three acceptance checks; Open Questions 2–4 closed.
- [ERD](../Database/JobRolesAndPermissions/erd.md): decision 6 (only sub-users checked; email stored lower-case), §3.2 constraint notes.
