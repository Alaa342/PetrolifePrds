# P012 — Service Provider: Station List and Details

**Status:** Draft (from current code)

## Rules

1. **Who can see stations:** the main account sees all its stations. A sub-user with **Stations → Stations view** sees **only their own stations that aren't deleted**, paused ones included, shown as paused ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rules 20–21, user, 2026-12-22).
2. **The station list** shows the service provider's stations that aren't deleted, newest first, one page at a time (up to 100 per page). It can be filtered to **paused only** or **active only**.
3. For each station, the list shows:
   - its details ([P007](P007-create-edit-station.md)), city, creation date, and whether it is paused (and since when) and Always open
   - the service provider's logo
   - its main classification and sub-classifications, each with its **current price** ([P008](P008-station-services-and-prices.md))
   - the number of its **workers**

   A station has no wallet, so the list shows no balance ([P007](P007-create-edit-station.md) rule 10).
4. **A station's details** show the same as the list.
5. A deleted station can't be opened here; deleted stations with orders are in the archive log ([P011](P011-delete-station-archive-log.md)).

## Acceptance Criteria

- **Given** the main account has 3 active stations, 1 paused and 1 deleted, **when** it opens the list, **then** it sees 4 stations.
- **Given** the filter "paused only", **when** the main account opens the list, **then** it sees only the paused station.
- **Given** a station offering "91" at 2.18 with 4 workers, **when** it is listed, **then** it shows "91" at 2.18 and 4 workers.
- **Given** a sub-user whose stations are "Riyadh" and "Jeddah", **when** they open the list, **then** they see only those two.
- **Given** service provider A's station, **when** service provider B opens it, **then** it is refused as not found.
- **Given** a sub-user whose stations are "Riyadh" and "Jeddah", **when** they open "Dammam" of the same service provider, **then** they are refused with the generic message.
- **Given** a sub-user whose station "Jeddah" is paused, **when** they open the list or "Jeddah", **then** "Jeddah" is listed and opens, shown as paused (user, 2026-12-22).
- **Given** a deleted station, **when** the main account opens it by its ID, **then** it is refused as not found, and it isn't counted in the list's total.

## Open Questions

1. **Search.** The list accepts a search by name, address and email, but today it doesn't filter by them. Should the list be searchable, and by which fields?
2. **Page limit.** Today the list stops at page 15. Is there a reason, or should every page be reachable?
3. **Stations → Download.** There is no station download today. Which file format and which columns?
4. ~~**Wallet on the list.**~~ Closed 2026-12-16 (user): a station has no wallet.
5. ~~**Sub-users aren't allowed yet.**~~ Closed 2026-12-22 (user): a sub-user with Stations view lists and opens only their own active stations (rule 1), [T034](../../../Engineering/tasks/T034-sub-user-station-list-and-details.md).
