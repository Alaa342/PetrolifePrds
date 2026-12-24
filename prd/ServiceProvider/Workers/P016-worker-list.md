# P016 — Service Provider: Worker List and Details

**Status:** Draft (from current code)

## Rules

1. **Who can see workers:** the main account sees all its workers. A sub-user with **Workers → Workers view** sees only the workers of **their own active stations** ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rules 20–21).
2. **The worker list** shows the service provider's workers that aren't deleted, newest first, one page at a time (up to 100 per page).
3. It can be **searched** by part of the worker's **name or phone** (ignoring letter case), and **filtered by station**.
4. For each worker it shows: name, phone, address, photo, status, city, station, and the dates they were added and last changed.
5. **A worker's details** show the same.
6. Deleted workers aren't shown.

## Acceptance Criteria

- **Given** 25 workers, **when** the main account opens the list with 10 per page, **then** it gets the 10 newest, and the total 25.
- **Given** a worker with phone `+966501234567`, **when** the main account searches `0123`, **then** that worker is in the results.
- **Given** the station filter "Riyadh", **when** the main account opens the list, **then** it sees only Riyadh's workers.
- **Given** a deleted worker, **when** the main account opens the list, **then** the worker isn't in it.
- **Given** a sub-user whose only station is "Riyadh", **when** they open the list, **then** they see only Riyadh's workers.

## Open Questions

1. **Workers → Download.** Which file format and which columns?
2. **Filter by status.** Should the list be filterable by Active / Inactive?
3. **Workers with no station.** A sub-user sees only their stations' workers, so workers with no station are seen only by the main account. Is that right?
4. **Sub-users aren't allowed yet.** Today only the main account can open the worker screens.
