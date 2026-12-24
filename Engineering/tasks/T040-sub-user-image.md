# T040 — Sub-user image on create and edit (multipart upload)

**Status:** Done
**Implements:** P006 rule 14 (user details), user decision 2026-12-23
**Depends on:** T011, T012, T013
**Owning service:** backend_auth (column + migration, sub-user login returns it), backend_service_provider (save, return, delete old file), backend_bf_connection (upload, multipart)

## What

Creating and editing a sub-user can each send an image; it is optional in both (user, 2026-12-24). The edit is the only place the image changes: it can add one, replace it (the old file is deleted from Firebase Storage) or remove it (the file is deleted from Firebase Storage). Deleting the sub-user (a soft delete, T013) also deletes their image file. There is no separate endpoint for the image. The client sends it as a file in a field named `image`, with the request as `multipart/form-data`. The backend uploads the file itself with Multer; there is no presigned URL. The image is saved on the sub-user and returned with them.

## Why

- **User, 2026-12-23:** creating and editing a sub-user "turned out" to need an image: "he must upload an image". The field is `image`, the request is multipart, and "we upload it ourselves as the backend, straight to the server, using Multer, not a presigned URL".
- **User, 2026-12-24:** the image is **optional** on create and on edit. If it is deleted it "must be deleted from Firebase", and when it is changed on edit "the old image must be deleted too". This replaces "he must upload an image" (2026-12-23).
- **User, 2026-12-24: where the image changes.** "There is no endpoint of its own that deletes it." Create adds one (optional). Edit can remove it altogether, so the file is deleted, or replace it, so the old file is deleted and the new one takes its place in Firebase. When the main account deletes the sub-user, their image is deleted; the user row stays a soft delete, because the application never hard-deletes data (a cold archive database comes much later, not in this task).
- **User, 2026-12-24: who deletes the old file.** `backend_service_provider` gets Firebase, the way the gateway and the other microservices have it, and deletes the file itself inside the edit and the delete. When the image is removed, `image` becomes NULL: the old URL would point at a deleted file.
- **User, 2026-12-24: file limits.** The same as the worker photo: `fileValidation.image` (jpeg, png, jpg, gif, webp, heic, heif, the real type checked from the file's bytes) and up to 2 MB.
- **User, 2026-12-24: where it is returned.** In the sub-user's own login, in their profile when they get it later, and to the main account wherever it gets the sub-user.
  - The sub-user has no profile endpoint today: `GET /api/v1/profile/service-provider-user/permissions` returns only `isMainAccount`, `pages` and `permissions`, no user fields (`backend_auth/src/ServiceProviderUserAccess.service.ts`, `getMyPermissions`). A sub-user "get my profile" is a new endpoint, not part of this task.
- **User, 2026-12-23: storage.** Firebase Storage, like the worker photo: Multer takes the file, the gateway uploads it with `FirebaseService.uploadFiles`, and the public URL is saved in `image`.
- **Code today:**
  - `POST /api/v1/dashboard/service-provider-user` (create, T011) and `PATCH /api/v1/dashboard/service-provider-user/:id` (edit, T012) take a JSON body: `CreateServiceProviderUserDto` (`name`, `phoneNumber`, `email`, `password`, `confirmPassword`, `allBranches`, `branchIds`) in `backend_bf_connection/src/Modules/ServiceProvider/service-provider-user/dto/`.
  - `ServiceProviderUser` has no image column (`backend_auth/src/DataBase_Schema/ServiceProviderUser.ts`, ERD §3.2).
  - The gateway already uploads files with Multer: `CloudFileUpload` (`src/Common/Utilis/multerService.ts`: memory storage, real type checked from the file's bytes, size limit) and `FirebaseService.uploadFiles` (`src/Common/Utilis/FirebaseService.ts:120`), which saves to Firebase Storage under `folder/userId/` and returns a public URL for the fields in `publicFields`, `image` among them. The worker create and edit use exactly this for their `photo` (`src/Modules/Worker/dashboard/worker-dashboard.controller.ts:44-122`), and `Worker.photo` is `varchar(255) NULL`.
  - In a multipart body every field is text, so `allBranches` and `branchIds` need transforms. The existing multipart DTOs do it: `value === 'true'` for booleans (`Modules/Petrolife/administration/static-data/bank/dto/create-bank.dto.ts:49`) and `split(',')` for id lists (`Modules/Driver/dashboard/dto/create-driver.dto.ts:127`).

## How

### Database

- `ServiceProviderUser.image`: `text NULL`, the public URL; NULL = no image (it is optional, user 2026-12-24). `text`, not `varchar(255)` like `Worker.photo`: the URL contains the uploaded file's original name (`FirebaseService.uploadFile`: `<folder>/<userId>/<uuid>_<time>-<originalname>`), so its length has no fixed limit.
- Auth: add the column to `backend_auth/src/DataBase_Schema/ServiceProviderUser.ts`, then `npm run migration:generate` + `migration:run` in `backend_auth`.
- Mirror: `backend_service_provider/src/database/schema/ServiceProviderUser.schema.ts` gets the same column.

### Gateway (backend_bf_connection)

- **Routes:** unchanged, `POST /api/v1/dashboard/service-provider-user` and `PATCH /api/v1/dashboard/service-provider-user/:id`. Both now take `multipart/form-data`.
- **Access:** unchanged (main account only, `@Auth({ Role: [ServiceProvider] })`).
- **Upload:** `@UseInterceptors(FileFieldsInterceptor([{ name: 'image', maxCount: 1 }], CloudFileUpload({ validation: [...fileValidation.image], fileSize: 2 })))` and `@UploadedFiles()`, then `FirebaseService.uploadFiles({ files, folder: FolderEnum.serviceProviderUser, userId: <the main account's id>, publicFields: ['image'] })`, as the worker endpoints do (user, 2026-12-23). The file lands at `service_provider_user/<service provider id>/<uuid>_<time>-<original name>`, the same shape as `worker/<owner id>/…` (user, 2026-12-24): its own folder, not inside `service_provider`. It returns the public URL, which is sent as `image`.
  - `FolderEnum` (`src/Common/Enums/FolderEnum.ts`) gets `serviceProviderUser = 'service_provider_user'`: each account type has its own folder there (`worker`, `driver`, …).
  - create and edit: the file is optional (user, 2026-12-24).
  - edit: a new `removeImage` field (`'true'` / `'false'`, the same boolean transform) removes the image. The same pattern as `clearBranches` in BranchEmployee: a flag, because multipart can't say "delete the file" by itself. `image` and `removeImage: true` together → `BadRequestException` `test.IMAGE_AND_REMOVE_IMAGE` (both at once make no sense).
  - the old file is deleted from Firebase on replace, remove and user delete, by `backend_service_provider` (user, 2026-12-24). The gateway only uploads.
- **DTOs:** `CreateServiceProviderUserDto`: `allBranches` gets the `'true'`/`'false'` → boolean transform, and `branchIds` the comma-split transform, as the precedents above, so the same rules keep working on text. The file isn't a DTO field (Multer gives it), but Swagger shows `image` as `type: 'string', format: 'binary'` (`ApiBody` schema with `ApiConsumes('multipart/form-data')`).
- **Proto** (`service-provider-user.proto`, both copies): `CreateServiceProviderUserRequest` gets `optional string image`; `UpdateServiceProviderUserRequest` gets `optional string image` and `optional bool removeImage`; `ServiceProviderUser` gets `optional string image` (unset for an old user with none). Every main-account response with a user (create, edit, status, list, details) carries it through `ServiceProviderUser`.
- **Response entity:** `ServiceProviderUserEntity` gets `image` (`@ApiProperty({ nullable: true, example })`), so list and details (T014) get it too.
- **Swagger:** both endpoints are `multipart/form-data`; `image` is an optional file; on edit, a new `image` replaces the old one (the old file is deleted), `removeImage: true` removes it, neither keeps it; deleting the user deletes their image; the allowed types (jpeg, png, jpg, gif, webp, heic, heif) and the 2 MB limit; a larger file or another type is a 400; `branchIds` is sent as one comma-separated value and `allBranches` as `true` / `false`.

### Auth (backend_auth): the sub-user login

- `ServiceProviderUserAccess.service.ts`, `login`: add `image: true` to the user `select`, and return `image: user.image ?? undefined` in `user` (user, 2026-12-24).
- `Proto/ServiceProvider.proto`, `ServiceProviderUserLoginProfile`: `optional string image = 9;` (unset when the user has none). Mirror it in the gateway's `src/Proto/Auth/` copy, and add `image` (nullable) to the login response entity and its Swagger example.

### Microservice (backend_service_provider)

- **Firebase** (user, 2026-12-24), copied from `backend_dashboard/src/common/Utilis/firbaseService.ts`:
  - add `firebase-admin` to `package.json` (the dashboard uses `^14.1.0`)
  - `src/common/Utilis/firebase.service.ts`: the same init (`FIREBASE_STORAGE_BUCKET`; the encrypted key from `FIREBASE_KEY_PATH` + `FIREBASE_ENCRYPTION_KEY` when both are set, else the local `src/config/petrolife-dev-test-firebase-adminsdk-fbsvc-71926b5ba2.json`, which is already in this service) and only `deleteStoredFile(stored)`: turns a public URL into its storage path and deletes it (`ignoreNotFound: true`). Nothing else is copied: this service never uploads.
  - provided in `ServiceProviderUserModule`, as `i18nCustomService` is
  - the same `FIREBASE_*` env vars as `backend_dashboard` go into this service's `src/config/.env.dev`. The user allowed Claude to add them, since this is not production (2026-12-24); if the project's `.claude/settings.json` blocks `.env` access, the user adds them instead.

- **DTOs:** `CreateServiceProviderUserDto` and the update DTO get `image` (`@IsOptional()`, `@IsString`); the update DTO also gets `removeImage` (`@IsOptional()`, `@IsBoolean`).
- **Service:**
  - create: saves `image` on the new row (NULL when none).
  - edit: a new `image` replaces the old URL; `removeImage: true` sets it to NULL (user, 2026-12-24); neither leaves it. When it changed, the old file is deleted with `deleteStoredFile` **after** the transaction commits, so a failed edit never loses the file the row still points at.
  - delete (T013, `deleteServiceProviderUser`): the row stays a soft delete; `image` is set to NULL in the same transaction, and the file is deleted after it commits.
  - a failed Firebase delete is logged and doesn't fail the request: the database is already right, and the file is only left over in storage. `toUserFields()` returns `image ?? undefined`, so every RPC that returns a user carries it.

### i18n keys

- `test.IMAGE_AND_REMOVE_IMAGE` (gateway, ar + en): an image and `removeImage` can't be sent together. Wording: with the remaining answers.

## Built differently from the plan (while implementing, 2026-12-24)

- **Migration written by hand.** `migration:generate` also listed 565 unrelated statements (foreign keys and defaults that drifted between the entities and the database). `1798099818817-AddServiceProviderUserImage.ts` keeps only `ADD COLUMN "image" text`. It was generated and run with the `ts-node` data source (`npm run typeorm -- migration:…`), since `nest build` couldn't clear `dist` while the watch process held it.
- **"At least one field" moved to the controller.** `UpdateServiceProviderUserDto` had `@HasAtLeastOneProperty`, which would refuse an image-only edit (the file isn't a DTO field). The edit endpoint checks it instead: a field, `removeImage`, or a file. Same message, `validation.HAS_AT_LEAST_ONE_PROPERTY`.
- **Uploaded file removed when the RPC fails.** If create or edit fails after the upload (an email taken, say), the gateway deletes the file it just uploaded (`FirebaseService.deleteFile`), so nothing is left behind.
- **Proto:** `image` also went on `ServiceProviderUserDetails` and `ServiceProviderUserListItem` (field 12), the messages list and details use.
- **`removeImage` message key** `validation.REMOVE_IMAGE_MUST_BE_BOOLEAN`, in both services' `validation.json`.
- **Swagger body:** `allOf` of the real DTO plus the `image` binary field, so no Swagger-only copy of the DTO.
- **`.env`:** no change. `backend_service_provider/src/config/.env.dev` already has `FIREBASE_STORAGE_BUCKET`, with the same value as the dashboard, and the local key file is in `src/config`.
- **`firebase-admin`:** npm installed `^14.7.0` (the dashboard has `^14.1.0`; both are 14.x).

## Docs updated

- [P006](../../prd/ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md): rule 14 says a user can have an image, optional on create and edit; only the edit changes it (add, replace, remove); the old file is deleted on replace and remove, and when the user is deleted (user, 2026-12-24).
- [Job roles ERD](../Database/JobRolesAndPermissions/erd.md): §3.2 and the diagram get `ServiceProviderUser.image`.
