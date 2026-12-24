# P005 — Service Provider: Access Based on Job Role

**Status:** Ready for review

## Rules

1. A user's permissions come **only from their Active job roles**. If they have several, they get **all permissions from all of them combined**. An **Inactive** role gives nothing until it is Active again (see [P001](P001-create-edit-job-role.md) rule 12 and [P006](P006-assign-job-roles-to-users.md)).
2. The **main account** always has **full access** to every screen and action, without needing a job role.
3. **Dashboard is special:** it is **always shown** to every user, even with no Dashboard permissions. Widgets the user isn't allowed to see are **shown empty, with no data**.
4. Any other screen where the user has **no permission at all** (for example Wallet) **disappears completely** from that user's account.
5. A page (main permission) is available to the user if their roles include **at least one of its sub-permissions** (see [P003](P003-select-main-permission.md) rule 1). Because of the View rule ([P004](P004-view-permission-dependency.md)), this works out as:
   - **View**, for pages that have View (Wallet included)
   - at least one **report**, for Reports
6. Inside a screen, the user can see only the sections and do only the actions their roles allow. How the screen shows actions they can't do is left to the front-end team and is not part of these rules.
7. **Every action is checked**, not just the screen. An action the user isn't allowed to do is refused, even when someone goes around the screen, and no data changes.
8. A refused action returns one **generic message**, in Arabic and English: *"You don't have permission to perform this action."* / *"ليس لديك صلاحية لتنفيذ هذا الإجراء."* (Arabic: user, 2026-12-15). It never says which permission is missing.
9. Changes take effect **immediately**. This applies when a role is edited, assigned, removed, or made Active or Inactive. If a user is inside a screen when they lose access to it, their **next action or page load is refused**, and the app then sends them back to the Dashboard. Nothing is pushed to the user's screen at the moment of the change (user, 2026-12-14).
10. A user with **no roles** sees only the Dashboard, with every widget empty.
11. **Branches limit where.** A user's job roles say what they can do; their branches say where. A user sees and acts only on the data of their own branches that **aren't deleted**; a deleted branch gives nothing, and a paused one still counts ([P006](P006-assign-job-roles-to-users.md) rules 17–21, user, 2026-12-13; paused changed 2026-12-22). With **no branch left** (none yet, or all deleted), a sub-user **keeps their job roles' permissions**: every endpoint their permissions allow still allows them; endpoints limited by branch just return no branch data for them (for example, Add station still creates the provider's first station) (user, 2026-12-21; replaces "no active branch ⇒ no permissions"). On company-wide pages a sub-user sees only their branches' part: on the Wallet, only their branches' order operations and never the company-wide balance; on Invoices, only their branches' invoice lines (P006 rule 22). The Users screens are the exception: they aren't limited by branch (P006 rule 23). Other company-wide pages: P006 Open Question 12.
12. When the **main account is disabled or deleted**, all its users are blocked too: they can't sign in, and every request they make is refused (user, 2026-12-14).
13. Users need their **main account to be approved**: while the main account isn't approved by Petrolife (pending, under review, rejected, or moved back to one of these), its users **can't sign in at all** and get an error, and any request they make is refused (user, 2026-12-14).

## Acceptance Criteria

- **Given** a user has no permission under **Wallet**, **when** they use the account, **then** Wallet doesn't appear and cannot be opened.
- **Given** a user has no Dashboard permissions, **when** they sign in, **then** the Dashboard is shown with every widget empty.
- **Given** a user has only **Station status** and **Fuel sales** under Dashboard, **when** they open the Dashboard, **then** only those two widgets show data and the rest are empty.
- **Given** a user has only **View** under **Delivery requests**, **when** they try to accept, reject, change status or download, **then** each action is refused with the generic message and nothing changes.
- **Given** a user has View and **Add station** under Stations, **when** they add a station, **then** it is saved. **When** they try to archive, pause or delete a station, **then** they are refused.
- **Given** a user has role A (Stations → View) and role B (Stations → View + Delete station), **when** they delete a station, **then** it is allowed, because their permissions are combined.
- **Given** a user is on the Stations screen, **when** the main account removes their access to Stations, **then** the user is immediately sent back to the Dashboard.
- **Given** the main account, **when** it uses any screen or action, **then** it is always allowed.

## Open Questions

1. ~~**Arabic text of the generic message**~~ Closed 2026-12-15 (user): "ليس لديك صلاحية لتنفيذ هذا الإجراء." (rule 8).
2. ~~**"Sent back to the Dashboard at that moment"**~~ Closed 2026-12-14 (user): the next action is refused, and the app returns to the Dashboard; no push (rule 9).
3. ~~**Disabled or deleted service provider.**~~ Closed 2026-12-14 (user): yes, its users are blocked from signing in and from every request (rule 12).
