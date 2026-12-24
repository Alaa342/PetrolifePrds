# P014 — Service Provider: Worker Status, Password and Sign-in

**Status:** Draft (from current code)

## Rules

### Status

1. Every worker is **Active** or **Inactive**. A new worker is Active.
2. **Who can change it:** the main account, and a sub-user with **Workers → Activate** or **Workers → Deactivate**, for workers in their own stations ([P002](../JobRolesAndPermissions/P002-permission-structure.md)). It is changed from the worker's edit ([P013](P013-add-edit-delete-worker.md) rule 8).
3. An **Inactive** worker **can't sign in**, and **every request** they make is refused, so they are effectively signed out at once.

### Password

4. **Who can change a worker's password:** the main account (for sub-users, see Open Question 3).
5. The new password: 8–25 characters, with at least one upper-case letter, one lower-case letter, one digit and one special character, entered twice (password and confirm password).

### Sign in

6. A worker signs in to the **worker app** with their **phone number and password**.
7. A wrong phone or a wrong password gives the same error ("invalid credentials"). An Inactive worker gets an "account inactive" error.
8. Signing in on a new device **signs them out** of the previous one: a worker has **one session** at a time.
9. A deleted worker can't sign in.

## Acceptance Criteria

- **Given** an Active worker, **when** they sign in with the right phone and password, **then** they are signed in.
- **Given** a worker signed in on phone A, **when** they sign in on phone B, **then** their next request from phone A is refused.
- **Given** a signed-in worker, **when** the main account sets them Inactive, **then** their next request is refused, and they can't sign in until they are Active again.
- **Given** a new password `password1`, **when** the main account saves it, **then** saving fails with an error.
- **Given** a new password and a different confirm password, **when** saved, **then** saving fails with an error.
- **Given** a wrong password, **when** a worker signs in, **then** they get the "invalid credentials" error.

## Open Questions

1. **Password change and open sessions.** Today a worker stays signed in after their password is changed. Should a password change sign them out, like a sub-user ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rule 16)?
2. **Forgot password.** A worker has no way to reset their own password. Is that intended (only the main account resets it)?
3. **Sub-user permission for passwords.** Which permission lets a sub-user change a worker's password: Workers → Edit?
4. **The service provider is blocked.** Today a worker can still sign in and work when their service provider's main account is disabled, deleted or not yet approved by Petrolife. Should workers be blocked then, like sub-users ([P005](../JobRolesAndPermissions/P005-access-by-job-role.md) rules 12–13)?
5. **Worker at a paused or deleted station.** See [P010](../Stations/P010-pause-resume-station.md) Open Question 1.
