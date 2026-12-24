# P004 — Service Provider: View Is Required for Other Permissions

**Status:** Ready for review

## Rules

### The rule

1. In any main permission that has a **View** sub-permission, **every other sub-permission needs View**. This covers actions, sections and Download.
   - *Reason:* a user cannot change, download or act on data they cannot see.
2. View can be given **on its own**.
3. View is the **only** dependency. All other sub-permissions are independent of each other.
4. Three main permissions have rules of their own:
   - **Dashboard** (no View): each widget is independent.
   - **Reports** (no View): each report is independent and allows both viewing and downloading that report.
   - **Wallet** (has View, so rule 1 applies: each tab and Download data need Wallet View). On top of that, **Download data** requires **at least one Wallet tab**. The user downloads data only from the tabs they can see.

### Form behavior (handled by the front end)

5. Selecting any other sub-permission also selects **View** in the same main permission automatically.
6. **Unticking View** also clears every other sub-permission in that main permission.

### Saving (checked by the backend)

7. A role is **rejected on save** if it breaks rule 1 or rule 4. Examples: an action without View, or Wallet "Download data" without any Wallet tab. The backend checks this whoever calls it, even if the front-end checks were skipped. See also [P001](P001-create-edit-job-role.md) rule 5.

## Acceptance Criteria

- **Given** nothing is selected under Stations, **when** the main account selects **Add station**, **then** both Add station and View are selected. The design shows exactly this.
- **Given** nothing is selected under Operations log, **when** the main account selects **Download**, **then** both Download and View are selected.
- **Given** nothing is selected under Shop, **when** the main account selects **Buy products**, **then** both Buy products and View are selected.
- **Given** Stations has View, Add station and Delete station selected, **when** the main account unticks **View**, **then** Add station and Delete station are cleared too.
- **Given** nothing is selected under Invoices, **when** the main account selects only **View**, **then** only View is selected.
- **Given** a request to save a role with **Edit station** but no Stations **View**, **when** the backend receives it, **then** saving is rejected with an error and nothing is saved.
- **Given** a request to save a role with Wallet **Sales** but no Wallet **View**, **when** the backend receives it, **then** saving is rejected with an error.
- **Given** a request to save a role with Wallet **View** and **Download data** but no Wallet tab, **when** the backend receives it, **then** saving is rejected with an error.
- **Given** Wallet has **View**, **Sales** and **Download data** selected, **when** a user with that role downloads, **then** they get data from the Sales tab only.

## Open Questions

None. All closed on 2026-12-07. Wallet View added on 2026-12-08 (user's permission list, see [P002](P002-permission-structure.md)).
