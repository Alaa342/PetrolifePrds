# P001 — Service Provider: Create, Edit and Delete Job Role

**Status:** Ready for review

## Rules

1. Job roles are managed from the **Users** (المستخدمون) area of the service provider account.
2. **Only the main account** can create, edit and delete job roles, and assign them to users (see [P006](P006-assign-job-roles-to-users.md)). No permission exists that lets any other user do this, not even every Users permission.
3. A job role has:
   - a **role name** (اسم الدور الوظيفي) in up to **three languages**: Arabic (required), English and Urdu (optional), for example "محاسب" (Accountant)
   - a set of **permissions** (الصلاحيات), chosen from the catalog in [P002](P002-permission-structure.md), following the selection rules in [P003](P003-select-main-permission.md) and [P004](P004-view-permission-dependency.md)
4. **Role name rules** (each applies to the English, Arabic and Urdu name separately):
   - The **Arabic name is required**. The English and the Urdu name are **optional**.
   - Each name that is filled in must be unique among the same service provider's roles in its own language, ignoring letter case.
   - Each can be at most 50 characters.
   - Each name is written in **its own script**, with digits and spaces:
     - English: English letters, digits `0-9`, spaces
     - Arabic: Arabic letters, digits `0-9` and `٠-٩`, spaces
     - Urdu: Urdu letters, digits `0-9` and `۰-۹`, spaces
   - Once a name is set, it can be **changed but never removed**. This applies to all three names: the English and the Urdu name are optional only until they are first filled in.
5. **On save, the backend rejects an invalid set of permissions** with an error, whoever calls it:
   - no sub-permission selected
   - a sub-permission that isn't in the catalog
   - a set that breaks the View rule or the Wallet Download rule ([P004](P004-view-permission-dependency.md))

   A role is saved as its selected sub-permissions only (see [P003](P003-select-main-permission.md)).
6. The permission picker shows a **count of selected sub-permissions**, for example "10 selected" (10 محدد). Main checkboxes are not counted.
7. The form has **Save changes** (حفظ تغييرات) and **Cancel** (إلغاء). Cancel, or leaving the form any other way, drops unsaved changes **without a warning**.
8. When a role is opened for editing, its current name and permissions are already filled in.
9. When a role is edited and saved, the change applies **immediately** to every user who has that role (see [P005](P005-access-by-job-role.md)).
10. A role can be **deleted only if no users have it**. If any users have it, deleting fails with an error asking to move those users to another role first.
11. A job role belongs **only** to the service provider that created it. Other service providers can never see or use it.
12. A job role has a **status**: **Active** or **Inactive**. A new role is Active. The main account can switch a role between Active and Inactive at any time; this is not the same as deleting it.
    - An **inactive role grants nothing**: users who have it lose its permissions until it is Active again, but keep it assigned (see [P005](P005-access-by-job-role.md)).
    - An inactive role **can't be newly assigned** to a user (see [P006](P006-assign-job-roles-to-users.md)).
13. **The job role list** shows all of the service provider's roles that aren't deleted, Active and Inactive, in one list (no paging, no search). For each role it shows: the names, the status, the number of permissions, the number of users who have it, and the creation date.

## Acceptance Criteria

- **Given** the main account, **when** it enters a valid Arabic name, selects at least one sub-permission and presses Save, **then** the job role is created, with or without an English and an Urdu name.
- **Given** any user other than the main account, **when** they try to create, edit or delete a job role, **then** they are refused, whatever their permissions.
- **Given** a role with the English name "Accountant" already exists for this service provider, **when** the main account saves another role with the English name "accountant", **then** saving fails with an error. The same applies to the Arabic and the Urdu name, each in its own language.
- **Given** the Arabic name is empty, or any name is longer than 50 characters, **when** the main account saves, **then** saving fails with an error.
- **Given** the Arabic name contains English letters (or the English name contains Arabic letters, and so on), **when** the main account saves, **then** saving fails with an error.
- **Given** a role with an English name, **when** the main account saves an edit that leaves the English name out, **then** the English name is kept.
- **Given** a role with an English name, **when** the main account tries to save it with an empty English name, **then** saving fails with an error. The same applies to the Urdu name.
- **Given** a role with no Urdu name, **when** the main account adds one on edit, **then** the role has that Urdu name.
- **Given** a role, **when** the main account tries to save it with the Arabic name removed, **then** saving fails with an error.
- **Given** no sub-permission is selected, **when** the main account saves, **then** saving fails with an error.
- **Given** a save request that includes a sub-permission not in the catalog, **when** the backend receives it, **then** saving fails with an error and nothing is saved.
- **Given** an existing job role, **when** the main account opens it for editing, **then** its names and current permissions are shown.
- **Given** the main account has changed a role, **when** it presses Cancel or leaves the form, **then** nothing is saved and no warning appears.
- **Given** 3 sub-permissions are selected, **when** the count is shown, **then** it reads "3 selected", however many main checkboxes are ticked.
- **Given** a role that no users have, **when** the main account deletes it, **then** it is deleted.
- **Given** a role that at least one user has, **when** the main account tries to delete it, **then** deleting fails with an error asking to move those users first.
- **Given** service provider A has created a job role, **when** service provider B views or assigns roles, **then** A's role is never shown.
- **Given** the main account creates a role, **when** it is saved, **then** its status is Active.
- **Given** an Active role that 3 users have, **when** the main account makes it Inactive, **then** those users immediately lose the permissions that only this role gave them, and the role is still assigned to them.
- **Given** an Inactive role, **when** the main account makes it Active again, **then** its users get its permissions back.
- **Given** the main account has 2 Active roles, 1 Inactive role and 1 deleted role, **when** it opens the role list, **then** it sees the 3 roles that aren't deleted, each with its status, number of permissions, number of users and creation date.

## Open Questions

1. ~~**Allowed characters in each name.**~~ Closed 2026-12-08: each name in its own script, with digits and spaces (rule 4). Decided at the same time: only the Arabic name is required (first recorded as "English required"; corrected by the user the same day), and once set, a name can be changed but never removed (user, 2026-12-08; replaces an earlier "the English or Urdu name can be removed").
2. ~~**The job role list.**~~ Closed 2026-12-08: the full list, no search; each role shows names, status, number of permissions, number of users and creation date (rule 13). Decided at the same time: a role has a status, Active or Inactive (rule 12).
