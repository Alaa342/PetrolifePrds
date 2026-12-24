# T022 — "All branches" on create and set branches

**Status:** Done
**Implements:** P006 rules 17, 19, 26
**Depends on:** T019, T020, T021
**Owning service:** backend_service_provider

## What

The two endpoints that set a sub-user's branches now also accept **all branches**:
- **Create**, `POST /api/v1/dashboard/service-provider-user` (T019): send `allBranches: true` **instead of** `branchIds`.
- **Set branches**, `PUT /api/v1/dashboard/service-provider-user/:id/branches` (T020): send either `{ "allBranches": true }` or `{ "allBranches": false, "branchIds": [...] }`.

The user returned by create, edit (T012) and set branches carries `allBranches`. Both endpoints and their microservice methods exist; this task changes them. T018–T020 are Done and stay the record of what they built.

## Why

- P006 rule 26 (user, 2026-12-13): a user can have all branches, meaning every branch of the provider, now and in the future. It is set on creation and changed later only in the main account's branches action.
- P006 rule 26: only the main account can give all branches. Both endpoints are main-account only today (`@Auth({ Role: [ServiceProvider] })`); for create, T017 must refuse it to a sub-user caller (ERD §4).
- P006 rule 17: without all branches, a chosen list still needs at least one branch.
- ERD decision 25: while `allBranches` is true the user has **no** `ServiceProviderUserBranch` rows, so there is one source of truth. Setting it deletes the rows, and choosing a list clears it.
- The request shapes are the user's (2026-12-13): `{ allBranches: true }` or `{ allBranches: false, branchIds }`. Sending both all branches and a list is refused, rather than one silently winning. This follows the branch-employee edit, which refuses `branchIds` together with `clearBranches` (`backend_bf_connection/src/Modules/BranchEmployee/dto/branch-employee.dto.ts:121-126`, `notWithClearBranches`).
- `allBranches` is optional and means `false` when left out, so a create request built for T019 (with `branchIds` only) keeps working.
- ERD §3.2: `updatedById` is set on every edit of the user row, and changing the flag is such an edit.

## How

### Database

No change here: the column comes from T021, the link table from T018.

### Gateway (backend_bf_connection)

- **Routes and access:** unchanged (`POST` and `PUT :id/branches`, `@Auth({ Role: [UserTypesEnum.ServiceProvider] })`).
- **Proto** (`service-provider-user.proto`, both copies identical):
  - `CreateServiceProviderUserRequest`: add `optional bool allBranches = 8;`
  - `SetUserBranchesRequest`: add `optional bool allBranches = 4;`
  - `ServiceProviderUser` (the user returned by create and edit): add `bool allBranches = 8;`
  - `UserBranches`: add `bool allBranches = 3;`
- **DTOs:**
  - `CreateServiceProviderUserDto`:
    - add `allBranches?: boolean`: `@IsOptional()`, `@IsBoolean()` (`validation.ALL_BRANCHES_MUST_BE_BOOLEAN`), `@ApiPropertyOptional`
    - `branchIds` keeps its T019 rules, plus `@ValidateIf((dto) => dto.allBranches !== true)`, so it is required (at least one) only without all branches
    - add a `@ValidateBy` rule `notWithBranchIds` on **`allBranches`**: when it is `true`, `branchIds` must be absent (`validation.BRANCH_IDS_NOT_WITH_ALL_BRANCHES`). The rule sits on `allBranches`, not `branchIds`, because the `ValidateIf` on `branchIds` would skip it exactly when `allBranches` is true (built 2026-12-13). In the microservice, `branchIds` is a repeated proto field and arrives as `[]` when not sent, so there the rule checks that the list is empty.
  - `SetUserBranchesDto` (T020, `PickType(CreateServiceProviderUserDto, ['branchIds'])`): pick `['allBranches', 'branchIds']`, so it gets exactly the same rules.
  - `UpdateServiceProviderUserDto` (T012): add `'allBranches'` to its `OmitType` list, so edit never takes it (P006 rule 19).
- **Response entities:**
  - `ServiceProviderUserEntity`: add `allBranches: boolean` (`@ApiProperty({ example: false })`)
  - `UserBranchesEntity`: add `allBranches: boolean`. With all branches, `branchIds` is `[]`.
- **Interface:** no change; the request types derive from the DTOs.
- **Swagger:**
  - Create: describe `allBranches` (every branch, including ones opened later; only the main account can give it), that `allBranches` and `branchIds` can't be sent together, and that without it at least one branch is needed.
  - Set branches: the same two body shapes.
  - Both: add to the 400 description sending both, or neither.

### Microservice (backend_service_provider)

- **DTO** `CreateServiceProviderUserDto` gets the same `allBranches` and `branchIds` rules, with `@IsOptional() @IsBoolean()` and the same `ValidateIf` / not-together rule. `SetUserBranchesDto` picks `allBranches` too. `UpdateServiceProviderUserDto` picks named fields, so it doesn't get it.
- **`createServiceProviderUser`**, in its existing transaction:
  1. The email and phone checks, unchanged.
  2. **If `allBranches`:** skip the branch load.
     **Otherwise:** the branch check from T019, unchanged.
  3. Save the user with `allBranches: allBranches === true`.
  4. Insert the branch links only when not `allBranches`.
- **`setUserBranches`**, in its existing transaction:
  1. Lock the user, unchanged.
  2. **If `allBranches`:**
     - hard-delete all of the user's `ServiceProviderUserBranch` rows
     - set `user.allBranches = true` and `updatedById = serviceProviderId`, and save
  3. **Otherwise:**
     - the active-branch check from T020, unchanged
     - delete and re-insert the links
     - set `user.allBranches = false` and `updatedById = serviceProviderId`, and save
  4. Return `{ userId, allBranches, branchIds }`, where `branchIds` is `[]` with all branches.
- **`toUserEntity()`:** add `allBranches`.

### i18n keys

- validation (both services, ar + en): `ALL_BRANCHES_MUST_BE_BOOLEAN`, `BRANCH_IDS_NOT_WITH_ALL_BRANCHES`

## Docs updated

- See [T021](T021-sub-user-all-branches-column.md): P006 rules 17, 26–27 and ERD decisions 25–26 were added together for this feature.

## Later change (user, 2026-12-14)

Create (`POST`), edit (`PATCH :id`) and set status (`PATCH :id/status`) now also return the user's `branchIds` (empty when `allBranches` is true): `repeated string branchIds = 10` on the proto `ServiceProviderUser` message (both copies), `IServiceProviderUserEntity` / gateway `ServiceProviderUserEntity.branchIds`. Create takes them from the request; edit and set status read the user's `ServiceProviderUserBranch` links inside their transaction. List and details (T014) are unchanged: they already return `branches` (id, name, active), so their types omit `branchIds` (`toUserFields()` in the service, `OmitType` in the gateway).
