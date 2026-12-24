# P003 — Service Provider: Selecting Permissions (Main, Sub, Select All)

**Status:** Ready for review

## Rules

### What a main permission means

1. A main permission is a **page**, such as Stations or Wallet. A user can open that page if their job roles include **at least one** of its sub-permissions. The Dashboard is the exception and is always shown (see [P005](P005-access-by-job-role.md)).
2. A role is saved as its **selected sub-permissions only**. The main checkbox is a shortcut in the form, not something that is saved.

### Form behavior (handled by the front end)

3. Sub-permissions can be selected **one at a time**, without ticking their main permission.
4. Ticking a main permission **selects all** of its sub-permissions.
5. Unticking a main permission **clears all** of its sub-permissions.
6. The main checkbox shows as ticked only when **all** of its sub-permissions are selected. If one sub-permission is unticked while the main is ticked, the main becomes **unticked**, and the other sub-permissions stay selected.
7. **Select all** (تحديد الكل) selects every sub-permission in the catalog, which means full access. Unticking it clears everything. If any item is unticked afterwards, Select all becomes unticked too.
8. Selecting a sub-permission is also subject to the View rule in [P004](P004-view-permission-dependency.md).

## Acceptance Criteria

- **Given** nothing is selected under Stations, **when** the main account selects only **View** and **Add station**, **then** those two are selected and the Stations checkbox stays unticked.
- **Given** nothing is selected under Stations, **when** the main account ticks **Stations**, **then** every Stations sub-permission is selected.
- **Given** Stations is ticked, with all of its sub-permissions selected, **when** the main account unticks **Delete station**, **then** Stations becomes unticked and every other Stations sub-permission stays selected.
- **Given** Stations has View and Add station selected, **when** the main account unticks **Stations**, **then** View and Add station are cleared.
- **Given** nothing is selected, **when** the main account ticks **Select all**, **then** every sub-permission is selected and every main checkbox shows ticked.
- **Given** Select all is ticked, **when** the main account unticks any single sub-permission, **then** Select all and that sub-permission's main both become unticked, and everything else stays selected.
- **Given** a user's role has only **View** under Stations, **when** they sign in, **then** the Stations page is available to them.

## Open Questions

None. All closed on 2026-12-07.
