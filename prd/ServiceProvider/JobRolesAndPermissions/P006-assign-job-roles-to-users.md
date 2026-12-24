# P006 — Service Provider: Assign Job Roles to Users

**Status:** Ready for review

## Rules

1. Permissions are **never given to a user directly**. A user gets permissions only through the job roles assigned to them.
2. A user can have **zero, one or many** job roles. With several roles, their permissions are **combined**.
3. **Only the main account** can assign job roles to users and remove them.
4. **No job role can ever allow** assigning or removing job roles, or creating or editing job roles. This holds even for a role with every Users (المستخدمون) permission.
5. The **Users** permissions cover **user details only**:
   - **Users → Add**: create a new user.
   - **Users → Edit**: change an existing user's details, such as name, phone, email and password.
6. The **main account is protected**. No other user can edit its details (email, password, …) or delete it, whatever their permissions.
7. A user with Users → Edit **can edit their own details**, including their password. This is safe because Users permissions can never change roles.
8. The other Users sub-permissions (**View**, **Delete**, **Download**) stay as listed in [P002](P002-permission-structure.md). None of them touches job roles either.
9. **Every new user starts with no roles**, whoever creates them (the main account or a user with Users → Add). Creating a user never assigns roles; the main account assigns them afterwards. Until then the user sees only the Dashboard, with every widget empty.
10. Only roles belonging to the same service provider can be assigned.
11. Assigning or removing a role takes effect **immediately** (see [P005](P005-access-by-job-role.md)).
12. A user with **no roles** sees only the Dashboard, with every widget empty.
13. Only **Active** roles can be newly assigned. If a role a user already has becomes Inactive, the user keeps it assigned (it just grants nothing, see [P005](P005-access-by-job-role.md) rule 1), and saving the user's roles may keep it.
14. **User details** (the same rules as a branch employee's account):
    - **Name**: required, 3–25 characters, letters, digits, spaces and `. ' _ -`.
    - **Phone**: required, a Saudi mobile number (`05xxxxxxxx` or `+9665xxxxxxxx`).
    - **Email**: required, a valid email address.
    - **Password**: required, 8–25 characters, with at least one uppercase letter, one lowercase letter, one digit and one special character, entered twice (password and confirm password).
    - **Image**: optional, on create and on edit, uploaded as a file. Only the edit changes it: add, replace or remove. A replaced or removed image is deleted, and so is the image of a deleted user (user, 2026-12-24; [T040](../../../Engineering/tasks/T040-sub-user-image.md)).

15. A user's **email and phone must be unused by every other user of any service provider, and by every service provider main account** (deleted ones don't count). It works both ways: a main account can't sign up with, or change to, an email or phone a user already has. Email is compared **ignoring letter case**. Other account types (companies, workers…) are not checked (user, 2026-12-08; main accounts added 2026-12-14).
16. When a user's **password is changed**, whoever changes it, that user is **signed out** and must sign in again with the new password. This is the same as a branch employee's account.
17. **Every user works in branches.** When the main account creates a user, it must assign **at least one branch**, or **all branches** (rule 26). A user can have **many branches**, and must **always keep at least one**: the main account can't remove a user's last branch (user, 2026-12-13).
18. Only the service provider's **own active branches** can be assigned: not deleted and not paused. This holds on **every save**: unlike an Inactive job role (rule 13), a branch the user already has can't stay once it is paused; the main account removes it first (user, 2026-12-13).
19. After the user is created, **only the main account** changes the user's branches, with its own action, the same way as job roles (rule 3). No job role can allow it (user, 2026-12-13).
20. **Branches say where, job roles say what.** A user sees and acts only on the data of **their branches**, and there only what their job roles allow (user, 2026-12-13; see [P005](P005-access-by-job-role.md) rule 11).
21. A **deleted branch gives nothing**: the user sees and acts only on their branches that aren't deleted. A **paused** branch is still theirs: it appears and works for them normally, and they can resume it with Pause temporarily ([P010](../Stations/P010-pause-resume-station.md) rule 2) (user, 2026-12-22; replaces "a deleted or paused branch gives nothing", 2026-12-13). Rule 18 still applies: a paused branch can't be newly assigned or kept on save. With **no branch left** (their only branch, or every one of them, is deleted, or the provider has no branch yet), a sub-user **keeps their job roles' permissions**: every endpoint their permissions allow still allows them; endpoints limited by branch just return no branch data for them. Branches limit where, never what (user, 2026-12-21; replaces "no active branch ⇒ no permissions", 2026-12-13).
22. **Company-wide pages show only the user's part.** On the **Wallet**, a sub-user sees only the operations of their active branches' orders, and **never** the company-wide balance. On **Invoices**, they see only the invoice lines of their active branches' orders, not the whole company invoice (user, 2026-12-13). The main account still sees everything (P005 rule 2). Other company-wide pages: Open Question 12.
23. **The Users endpoints aren't limited by branch.** A sub-user with a Users permission (View, Edit, Delete, Download) works on **all** the service provider's users, whatever their branches, including with no active branch. Without Users → View, the list and details endpoints refuse them (user, 2026-12-21; replaces the 2026-12-13 exception "rule 21 wins").
24. A sub-user with **Users → Add** can give the new user **only their own active branches**, and at least one (rule 17). The main account can give any of the provider's active branches (user, 2026-12-13).
25. **The user list** is paginated and can be searched by **email** or **phone**. The list shows each user's **job roles**, and a user's details show their **job roles and branches** (user, 2026-12-13; the list stopped showing branches 2026-12-15, user).
26. **All branches.** Instead of choosing branches, the main account can give a user **all branches**. That means every branch of the service provider, **now and in the future**: a branch opened later is included automatically. As with chosen branches, only active branches count (rule 21). It is set when the user is created, and changed later only in the main account's branches action (rule 19), where the main account either gives all branches or chooses a list. **Only the main account** can give all branches: a sub-user with Users → Add never can (user, 2026-12-13).
27. The user list and a user's details show whether the user has **all branches** (user, 2026-12-13).
28. A user with **Users → Delete** can delete **their own account** too. They are then signed out and can't sign in again (owner's decision, via user, 2026-12-13).
29. **Sign in.** Users sign in on the **same service-provider login screen** as the main account, with **email and password**. The system recognises whether the email belongs to the main account or to a user, and signs them in as that (user, 2026-12-14).
30. **Forgot password.** A user can reset their own password from the service-provider **forgot-password** screen, with a code sent by **SMS to their phone**. The new password signs them out of any open session (rule 16) (user, 2026-12-14).
31. **User status.** Every user is **Active** or **Inactive**. A new user is **Active** at once; there is no approval step. An **Inactive** user can't sign in, and is refused on every request from then on, so they are signed out (user, 2026-12-14).
32. The status is changed with its **own action**, not in the user's edit. **Only the main account** can do it. A sub-user can **never** activate or deactivate any user, themselves included, and there is no catalog permission for it (user, 2026-12-14; this replaces the earlier Users → Activate / Deactivate permission).

## Acceptance Criteria

- **Given** the main account, **when** it assigns the roles "Accountant" and "Station Supervisor" to a user, **then** the user has both roles, and their permissions are combined.
- **Given** the main account, **when** it removes a role from a user, **then** that user immediately loses any permission that only that role gave them.
- **Given** a user with **every** Users permission, **when** they try to assign a role to anyone (themselves included) or remove one, **then** they are refused with the generic message and nothing changes.
- **Given** a user with **Users → Add**, **when** they create a new user, **then** the user is created with no roles.
- **Given** the main account, **when** it creates a new user, **then** the user is created with no roles, and the main account assigns roles afterwards.
- **Given** a user with the email `Ali@Example.com` exists, **when** a new user is created with `ali@example.com`, **then** creating fails with an error. The same applies to a phone number already used by another user.
- **Given** the password and confirm password don't match, or the password has no special character, **when** a user is created, **then** creating fails with an error.
- **Given** a user with **Users → Edit**, **when** they change another user's name, phone, email or password, **then** the change is saved.
- **Given** a user with every Users permission, **when** they try to edit the main account's details or delete the main account, **then** they are refused with the generic message and nothing changes.
- **Given** a user with **Users → Edit**, **when** they change their own phone or password, **then** the change is saved.
- **Given** a signed-in user, **when** their password is changed, **then** they are signed out and must sign in again with the new password.
- **Given** a user has their only role removed, **when** they use the account, **then** they see only the Dashboard, with every widget empty.
- **Given** service provider B's roles, **when** the main account of service provider A assigns roles, **then** B's roles are never offered.
- **Given** an Inactive role, **when** the main account tries to assign it to a user who doesn't have it, **then** saving fails with an error and nothing changes.
- **Given** a user who has a role that became Inactive, **when** the main account saves that user's roles keeping it, **then** the save succeeds.
- **Given** the main account, **when** it creates a user without any branch, **then** creating fails with an error.
- **Given** the main account, **when** it creates a user with branches "Riyadh" and "Jeddah", **then** the user has both branches.
- **Given** a paused or deleted branch, or another service provider's branch, **when** the main account assigns it to a user, **then** saving fails with an error and nothing changes.
- **Given** a user whose only branch is "Riyadh", **when** the main account tries to remove it, **then** saving fails with an error and the user keeps "Riyadh".
- **Given** a user with "Riyadh" and "Jeddah", and "Jeddah" is now paused, **when** the main account saves the user's branches keeping both, **then** saving fails with an error; it succeeds once "Jeddah" is removed.
- **Given** a user with "Riyadh" (active) and "Jeddah" (paused), **when** they use the account, **then** they see the data of both, with Jeddah shown as paused (user, 2026-12-22).
- **Given** a user with "Riyadh" (active) and "Jeddah" (deleted), **when** they use the account, **then** they see only Riyadh's data.
- **Given** a user with only "Riyadh" and Wallet → View, **when** they open the Wallet, **then** they see only the operations of Riyadh's orders, and no company-wide balance.
- **Given** a user with only "Riyadh" and Invoices → View, **when** they open a monthly invoice, **then** they see only the lines of Riyadh's orders.
- **Given** a sub-user with only "Riyadh" and Users → View, **when** they open the user list, **then** they see all the provider's users, from every branch.
- **Given** the main account, **when** it creates a user with **all branches**, and later opens a new branch "Dammam", **then** the user works in Dammam too, without any change to the user.
- **Given** a user with all branches, **when** the main account sets their branches to "Riyadh" only, **then** the user works only in Riyadh.
- **Given** a sub-user with Users → Add, **when** they try to create a user with all branches, **then** they are refused.
- **Given** the main account, **when** it searches the user list for `0501234567` or part of an email, **then** it gets one page of the matching users, each with their job roles (branches are shown in a user's details, not in the list).
- **Given** a sub-user with Users → View whose only branch "Riyadh" is deleted, **when** they open the user list, **then** the list endpoint returns all the provider's users.
- **Given** a user with the email `ahmed@x.com`, **when** a new service provider signs up with `ahmed@x.com` (or the same phone), **then** signing up fails with an error; and the other way round.
- **Given** a user, **when** they enter their email and password on the service-provider login screen, **then** they are signed in as that user, not as the main account.
- **Given** a user who forgot their password, **when** they verify the SMS code sent to their phone and set a new password, **then** they can sign in with it.
- **Given** an Active user, **when** the main account sets them Inactive, **then** their next request is refused and they can't sign in until they are Active again.
- **Given** a sub-user, whatever their job roles, **when** they try to activate or deactivate any user (their own account included), **then** they are refused.
- **Given** a sub-user with Users → Delete, **when** they delete their own account, **then** it is deleted and they are signed out.
- **Given** a sub-user with only "Riyadh" and Users → Add, **when** they create a user with "Jeddah", **then** creating fails with an error; with "Riyadh" it succeeds.
- **Given** a user whose only branch "Riyadh" is deleted, **when** they sign in, **then** they keep their job roles' permissions, and endpoints limited by branch return no station data for them.
- **Given** a provider with no stations and a sub-user with all branches and Stations → View + Add station, **when** the sub-user creates a station, **then** it is created.
- **Given** a user with branches "Riyadh" and "Jeddah" and the role "Accountant", **when** they use the account, **then** they see and act only on Riyadh's and Jeddah's data, and there only what "Accountant" allows.

## Open Questions

1. ~~**How users sign in.**~~ Closed 2026-12-14 (user): email + password on the service-provider login screen (rule 29); forgot password by SMS to their phone (rule 30).
2. ~~**User details rules.**~~ Closed 2026-12-08 (user): the same rules as a branch employee, with email required (rule 14).
3. ~~**Roles at creation.**~~ Closed 2026-12-08 (user): never in the same step; every new user starts with no roles, and the main account assigns them afterwards (rule 9).
4. ~~**Unique email and phone.**~~ Closed 2026-12-08 (user): unique among service-provider users only, email ignoring case (rule 15).
5. ~~**Password change.**~~ Closed 2026-12-13 (user): the user is signed out (rule 16).
6. ~~**Deleting yourself.**~~ Closed 2026-12-13 (user, owner's decision): allowed; they are signed out (rule 28).
7. ~~**The user list.**~~ Closed 2026-12-13 (user): paginated, searched by email or phone, and the list and details show roles and branches (rule 25).
8. **Users → Download.** Which file format and which columns? Blocks [T015](../../../Engineering/tasks/T015-download-sub-users.md).
9. **A user's branches are deleted or paused later.** ~~Can the main account remove all of a user's branches?~~ Closed 2026-12-13 (user): no, at least one always (rule 17). ~~If a user's only branch (or all of them) is later deleted or paused, what can they see?~~ Closed 2026-12-13 (user): nothing; they sign in to the empty Dashboard. **Changed 2026-12-21 (user):** they keep their job roles' permissions; endpoints limited by branch return no branch data for them (rule 21).
10. **A paused branch the user still has.** ~~May it stay when the user's branches are saved?~~ Closed 2026-12-13 (user): no, every branch saved must be active (rule 18). ~~Until it is removed, does a paused branch still count for what the user can see?~~ Closed 2026-12-13 (user): no, a paused or deleted branch gives nothing (rule 21). **Changed 2026-12-22 (user):** a paused branch still counts; only a deleted one gives nothing (rule 21). It still can't be kept on save (rule 18).
11. ~~**Users endpoints and branches.**~~ Closed 2026-12-13 (user): the Users screens aren't limited by branch, only by permission (rule 23); a sub-user creating a user can give only their own active branches (rule 24).
12. **Data that isn't tied to a branch.** ~~Wallet and Invoices?~~ Closed 2026-12-13 (user): only the user's active branches' part, no company-wide total (rule 22). Still open: the same question for the other company-wide pages (for example Reports, Shop, Customer support and the Dashboard widgets), to be asked when each page is opened to sub-users.
