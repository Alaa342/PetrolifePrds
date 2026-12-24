# P013 — Service Provider: Add, Edit and Delete Worker

**Status:** Draft (from current code)

## Rules

1. A **worker** (عامل) is a person at a station who serves orders ([P019](../../Orders/P019-serve-an-order.md)). A worker uses the worker app; they aren't a sub-user and have no job roles.
2. A worker belongs **only** to the service provider that added them.
3. **Who can add, edit and delete workers:** the main account, and a sub-user with **Workers → Add**, **Workers → Edit** or **Workers → Delete**, only for workers in **their own stations** ([P002](../JobRolesAndPermissions/P002-permission-structure.md), [P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rule 20).
4. **Worker details:**
   - **Name**: required, at least 3 characters: letters, digits, spaces and `. ' _ -`.
   - **Phone**: required, a Saudi mobile number (`05xxxxxxxx`, `9665xxxxxxxx` or `+9665xxxxxxxx`). It is saved as `+9665xxxxxxxx`.
   - **Password**: required when adding, at least 6 characters.
   - **City**: required, must be a city that exists.
   - **Address**: optional.
   - **Photo**: optional, an image up to 2 MB.
   - **Station**: optional, one of the service provider's own stations ([P015](P015-assign-workers-to-stations.md)).
5. A worker's **phone** must be unused by every other worker that isn't deleted, **of any service provider**.
6. A worker's **name** must be unused by every other worker of the **same service provider** that isn't deleted, across all its stations. Two different service providers can each have a worker with the same name (user, 2026-12-16). Today the name is checked against every provider's workers.
7. A new worker is **Active** ([P014](P014-worker-status-password-sign-in.md)). The main account gets a **"worker added"** notification.
8. **Editing** changes only the fields sent: name, phone, city, address, photo, station and status. The rules in 4–6 apply to each one. The photo can also be **removed** on its own.
9. **Deleting** a worker is a soft delete: they can't sign in or be found, and their name and phone become free again. Their past orders keep the worker's name and phone as they were. The main account gets a **"worker removed"** notification.

## Acceptance Criteria

- **Given** the main account, **when** it adds a worker "Ahmed" with phone `0501234567`, a password and a city, **then** the worker is created, Active, with phone `+966501234567`, and the main account is notified.
- **Given** a worker of **another** service provider already has the phone `0501234567`, **when** the main account adds a worker with it, **then** adding fails with an error.
- **Given** a worker named "Ahmed" exists at the same service provider, at any of its stations, **when** another worker "Ahmed" is added, **then** adding fails with an error.
- **Given** a worker named "Ahmed" exists at **another** service provider, **when** the main account adds a worker "Ahmed", **then** it is saved.
- **Given** a deleted worker had the phone `0501234567`, **when** a new worker is added with it, **then** it is saved.
- **Given** a phone `0601234567`, or a name of 2 characters, **when** a worker is added, **then** adding fails with an error.
- **Given** another provider's station, **when** a worker is added to it, **then** adding fails with an error.
- **Given** service provider B's worker, **when** service provider A tries to view, edit or delete them, **then** it is refused.
- **Given** a worker, **when** the main account deletes them, **then** they can no longer sign in, and their past orders still show their name.

## Open Questions

1. ~~**Name unique across every provider.**~~ Closed 2026-12-16 (user): unique within one service provider (rule 6).
2. **Password rules.** When adding, any password of 6+ characters is accepted; when changing it later, it needs 8–25 characters with upper case, lower case, a digit and a special character ([P014](P014-worker-status-password-sign-in.md)). Should adding use the same stricter rule?
3. **Name length.** Is there a maximum length?
4. **Deleting a worker who is serving an order.** Today a worker can be deleted in the middle of an order, and that order can then never be finished by them. Should deleting be refused while the worker has an order in progress?
5. **Two ways to add a worker.** There is also an older "create worker" action on the service provider's sign-in area. Should it be removed, so there is one way to add a worker?
6. **Branch managers.** The worker screens also accept a branch manager (a company feature), limited to their branch. Do branch managers apply to service providers, now that sub-users exist ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md))?
7. **Sub-users aren't allowed yet.** Today only the main account can manage workers. Rule 3 is the target, from the permission catalog.
