# T012 — Edit a sub-user's details

**Status:** Done
**Implements:** P006 rules 5, 6, 14, 15, 16; P002 (Users → Edit). Sub-user callers and editing your own account come with T017.
**Depends on:** T010, T011
**Owning service:** backend_service_provider
**Last groomed:** 2026-12-13

## What

An endpoint that changes a sub-user's name, phone, email or password. In this task only the **main account** can call it. Letting a sub-user with Users → Edit call it, own account included, is T017 (user, 2026-12-08: build the main-account side of the Users endpoints first). It never changes job roles.

Nothing of it is built yet. It adds to the existing `service-provider-user` module in both services and reuses what T011 and T010 built:
- `ServiceProviderUserIdParamDto` (gateway, T010)
- `spUser.NOT_FOUND` (T010)
- the proto message `ServiceProviderUserResponse` and the gateway `ServiceProviderUserResponseEntity` (T011)

## Why

- P006 rule 5: Users → Edit changes an existing user's details (name, phone, email, password). That caller, and P006 rule 7 (editing your own details), come with T017. The request already carries `actorId` for it.
- P006 rule 14: the same field rules as create (T011). All four fields are required, so an edit can change them but never remove one. The columns are NOT NULL (ERD §3.2).
- P006 rule 15, ERD decision 6: email and phone stay unused by every other sub-user that isn't deleted. Email is compared ignoring case and stored in lower case.
- P006 rule 16 (user, 2026-12-13): changing a user's password signs that user out. This works the same way as a branch employee's account (`backend_auth/src/BranchEmployee.service.ts:220-222`), which P006 rule 14 says sub-user details follow.
- P006 rule 6: no one else can edit the main account. It isn't a `ServiceProviderUser` row, so this endpoint can never reach it (ERD §4).
- P006 rule 4, P002 Users row: Users permissions never touch job roles. Roles are changed only by T010.
- ERD §3.2: `updatedById` is set on every edit, to whoever edits.
- Locking the user while editing works the same way as T010, so an edit, a role save (T010) and a delete (T013) of the same user never interleave.

## How

### Database

No change: checked ERD §3.2, `backend_auth/src/DataBase_Schema/ServiceProviderUser.ts` and the mirror `backend_service_provider/src/database/schema/ServiceProviderUser.schema.ts`. They have `sessionId` (nullable) and `updatedById`, and email and phone are unique among sub-users that aren't deleted.

### Gateway (backend_bf_connection)

- **Route:** `PATCH /api/v1/dashboard/service-provider-user/:id`, on the existing `src/Modules/ServiceProvider/service-provider-user/service-provider-user.controller.ts`. Use the same shape as its other methods: `firstValueFrom` + `@GrpcMetaData() metadata`.
- **Access:** `@Auth({ Role: [UserTypesEnum.ServiceProvider] })` on the method. The gateway adds `serviceProviderId = currentUser.id`, `actorId = currentUser.id` and `id` from the path. T017 later adds the sub-user type, `@SpPermission('users.edit')` and `@ServiceProviderId()`.
- **Proto** (`service-provider-user.proto`, both copies identical):
  - `rpc UpdateServiceProviderUser (UpdateServiceProviderUserRequest) returns (ServiceProviderUserResponse);`
  - `UpdateServiceProviderUserRequest { string serviceProviderId = 1; string actorId = 2; string id = 3; optional string name = 4; optional string email = 5; optional string phoneNumber = 6; optional string password = 7; }`
  - The response reuses `ServiceProviderUserResponse` (T011).
- **DTOs** (`service-provider-user/dto/update-service-provider-user.dto.ts`, exported from `dto/index.ts`):
  - `UpdateServiceProviderUserDto extends PartialType(OmitType(CreateServiceProviderUserDto, ['confirmPassword']))`, with the mapped types from `@nestjs/swagger`. The class carries `@HasAtLeastOneProperty({ message: validation.HAS_AT_LEAST_ONE_PROPERTY })`, so `{}` is rejected, as in `job-role/dto/update-job-role.dto.ts`.
  - `name`, `phoneNumber`, `email` and `password` can't be removed (P006 rule 14). Each keeps its create rules and adds `@ValidateIf((dto) => dto.<field> !== undefined)`, so leaving a field out keeps its value while `null` is validated and rejected (as `update-job-role.dto.ts:26` does for `nameAr`). The create transforms are inherited: trim, lower-case email, `normalizeSaPhone`.
  - `confirmPassword?`: required only when `password` is sent. Use `@ValidateIf((dto) => dto.password !== undefined)` + `@IsNotEmpty` (`validation.CONFIRM_PASSWORD_REQUIRED`) + `@IsString` (`validation.CONFIRM_PASSWORD_MUST_BE_STRING`) + `@Match('password')` (`validation.PASSWORD_MATCH`), as in `BranchEmployee/dto/branch-employee.dto.ts:113-118`. It is checked in the gateway only and not sent.
  - Path: `ServiceProviderUserIdParamDto` (T010).
- **Response entity:** `ServiceProviderUserResponseEntity` (T011), status 200.
- **Interface** (`src/Common/Interfaces/ServiceProvider/service-provider-user.interface.ts`):
  - `UpdateServiceProviderUserRequest = Omit<UpdateServiceProviderUserDto, 'confirmPassword'> & ActorRef & { id: string }`
  - `UpdateServiceProviderUser(request, metadata): Observable<ServiceProviderUserResponseEntity>` on `ServiceProviderUserServiceClient`
- **Swagger:** `ApiUpdateServiceProviderUserDocs()` in `src/Common/swagger/ServiceProviderUser/service-provider-user.swagger.ts`, reusing `LANGUAGE_HEADER` and `AUTH_ERRORS`. The description must say:
  - main account only (for now)
  - send only the fields to change, at least one
  - no field can be removed
  - the same rules as create
  - email and phone must be unused by every other sub-user, email ignoring case
  - `confirmPassword` is required with `password`
  - **changing the password signs the user out**, and they must sign in again with the new password
  - job roles are changed only with `PUT …/:id/job-roles` (T010)

  Responses: 200; 400 (validation, an empty body, or an email or phone already used); 404 (no such user among yours); 401/403.

### Microservice (backend_service_provider)

- **DTO** `UpdateServiceProviderUserDto` (`src/modules/service-provider-user/dto/update-service-provider-user.dto.ts`, exported from `dto/index.ts`), using `@nestjs/mapped-types`:
  - `IntersectionType(PickType(CreateServiceProviderUserDto, ['serviceProviderId', 'actorId']), PartialType(PickType(CreateServiceProviderUserDto, ['name', 'email', 'phoneNumber', 'password'])))`
  - plus `id`, a ULID: `Length(26, 26)` + `Matches(ULID_PATTERN)` with `validation.INVALID_ULID`, as in `set-user-job-roles.dto.ts`
  - The proto fields are `optional`, so an omitted field arrives as `undefined`.
- **RPC:** `ServiceProviderUserService.UpdateServiceProviderUser`. The whole flow runs in **one** `dataSource.transaction(...)`:
  1. Load the `ServiceProviderUser` by `id` + `serviceProviderId` + `deletedAt IS NULL`, with `lock: { mode: 'pessimistic_write' }`. If it's missing → `NotFoundException` `spUser.NOT_FOUND`.
  2. If `email` is sent and another sub-user that isn't deleted has it (`id: Not(id)`, `deletedAt: IsNull()`) → `BadRequestException` `spUser.EMAIL_TAKEN`. The same check for `phoneNumber` → `spUser.PHONE_TAKEN`. These are the existing T011 keys; the partial unique indexes are the backstop.
  3. Set each field that was sent and `updatedById = actorId`. If `password` was sent:
     - hash it the way T011 does (`hash(password, Number(process.env.SALT))`)
     - set `sessionId = null`, which signs the user out (P006 rule 16)
  4. Save, and return the user through the private `toUserEntity()` mapper, which `createServiceProviderUser` now uses too (built 2026-12-13). Never return the password or `sessionId`.
- **Controller:** `@GrpcMethod('ServiceProviderUserService', 'UpdateServiceProviderUser')` returns `SuccessResponse({ data, statusCode: 200, message: spUser.UPDATED })`.

### i18n keys

- `spUser.UPDATED`: success message (ar + en)
- Reused, already present: `spUser.NOT_FOUND`, `spUser.EMAIL_TAKEN`, `spUser.PHONE_TAKEN`. In the gateway's `validation.json`: `HAS_AT_LEAST_ONE_PROPERTY`, `CONFIRM_PASSWORD_REQUIRED`, `CONFIRM_PASSWORD_MUST_BE_STRING`, `PASSWORD_MATCH`, plus the create rules' keys.

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): new rule 16 (changing a user's password signs them out) and an acceptance criterion; Open Question 5 closed (user, 2026-12-13).
- [ERD §3.2](../Database/JobRolesAndPermissions/erd.md): `sessionId` is set to NULL when the password changes.
