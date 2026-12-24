# T019 — Create a sub-user with their branches

**Status:** Done
**Implements:** P006 rules 17, 18
**Depends on:** T011, T018
**Owning service:** backend_service_provider

## What

Creating a sub-user (`POST /api/v1/dashboard/service-provider-user`, built by T011) now also takes the user's branches: at least one, and only the provider's own active branches. The user and their branch links are saved together. T011 is Done and stays the record of what it built; this task changes that endpoint. The response doesn't change.

## Why

- P006 rule 17 (user, 2026-12-13): when the main account creates a user, it must assign at least one branch, and it can assign many.
- P006 rule 18 (user, 2026-12-13): only the provider's own active branches, meaning not deleted and not paused. ERD decision 23: active = `deletedAt IS NULL AND disabledAt IS NULL`, as `backend_dashboard/src/modules/branch/services/branch.service.ts:595-597` filters them.
- ERD decision 22: `createdById` on a link is whoever creates the user. That is `actorId`, which is the main account today and a sub-user after T017.
- Writing the user and the links is now two tables, so it runs in one transaction.

## How

### Database

No change here: the table and the mirror entities come from T018.

### Gateway (backend_bf_connection)

- **Route:** unchanged, `POST /api/v1/dashboard/service-provider-user` in `src/Modules/ServiceProvider/service-provider-user/service-provider-user.controller.ts`. The controller already strips `confirmPassword` and passes the rest of the body, so it needs no change.
- **Access:** unchanged, `@Auth({ Role: [UserTypesEnum.ServiceProvider] })`.
- **Proto** (`service-provider-user.proto`, both copies identical): add `repeated string branchIds = 7;` to `CreateServiceProviderUserRequest`. The `ServiceProviderUser` response message is unchanged; it is also T012's response.
- **DTO:** add `branchIds: string[]` to `CreateServiceProviderUserDto` (`dto/create-service-provider-user.dto.ts`). Validators:
  - `@IsArray` (`validation.BRANCH_IDS_MUST_BE_ARRAY`)
  - `@ArrayNotEmpty` (`validation.BRANCH_IDS_REQUIRED`)
  - `@ArrayUnique` (`validation.BRANCH_IDS_UNIQUE`)
  - `@IsULID({ each: true })` (`validation.INVALID_ULID`), as in `set-user-job-roles.dto.ts`
  - `@ApiProperty({ type: [String] })`, described as: at least one; your own active branches only; changed later only with the branches endpoint (T020)
- **Edit stays unchanged:** `UpdateServiceProviderUserDto` (T012) is `PartialType(OmitType(CreateServiceProviderUserDto, ['confirmPassword']))`. Add `'branchIds'` to that `OmitType` list, so editing never takes branches (P006 rule 19).
- **Interface:** none. `CreateServiceProviderUserRequest` is built from the DTO, so it gets `branchIds` automatically.
- **Swagger** (`ApiCreateServiceProviderUserDocs` in `src/Common/swagger/ServiceProviderUser/service-provider-user.swagger.ts`):
  - Add to the description: at least one branch; your own active branches only (not deleted, not paused); the user then works only in those branches, with what their job roles allow; changed later only by the main account (T020).
  - Add to the 400 description: missing branches, or a branch that isn't yours or isn't active.

### Microservice (backend_service_provider)

- **DTO:** in `CreateServiceProviderUserDto`, add `branchIds` with the same rules. Use `Length(26, 26)` + `Matches(ULID_PATTERN)` with `{ each: true }` instead of `IsULID`, as in `set-user-job-roles.dto.ts`. `UpdateServiceProviderUserDto` picks named fields with `PickType`, so it doesn't get `branchIds`.
- **RPC:** `ServiceProviderUserService.CreateServiceProviderUser`, in `createServiceProviderUser()`. The whole method now runs in **one** `dataSource.transaction(...)`:
  1. The email and phone checks, unchanged (`spUser.EMAIL_TAKEN`, `spUser.PHONE_TAKEN`).
  2. Load the `Branch` rows where `id IN branchIds` + `serviceProviderId` + `deletedAt IS NULL` + `disabledAt IS NULL`, with `lock: { mode: 'pessimistic_read' }`, so a branch being deleted or paused at the same moment waits (as T010 does for roles). If fewer come back than were sent → `BadRequestException` `spUser.BRANCH_NOT_FOUND` (P006 rule 18). The DTO's `ArrayUnique` makes that count check exact.
  3. Save the user, unchanged from T011.
  4. Insert one `ServiceProviderUserBranch` row per `branchId`, with `userId = user.id` and `createdById = actorId` (ERD decision 22).
  5. Return `toUserEntity(user)`, unchanged.

### i18n keys

- `spUser.BRANCH_NOT_FOUND`: one or more branches don't exist, aren't yours, or aren't active (ar + en)
- validation (both services, ar + en): `BRANCH_IDS_MUST_BE_ARRAY`, `BRANCH_IDS_REQUIRED`, `BRANCH_IDS_UNIQUE`

## Docs updated

- See [T018](T018-sub-user-branches-table.md): P006 rules 17–20, P005 rule 11 and ERD §3.8 were added together for this feature.
