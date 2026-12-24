# P011 — Service Provider: Delete Station and Archive Log

**Status:** Draft (from current code)

## Rules

### Deleting

1. **Who can delete a station:** the main account, and a sub-user with **Stations → Delete** for their own stations ([P002](../JobRolesAndPermissions/P002-permission-structure.md)).
2. A station **can't be deleted while it has an order in progress**, meaning an order that isn't Completed, Cancelled or Expired (user, 2026-12-16). Deleting is refused with an error.
3. When deleting, the main account chooses what happens to the station's **workers** and **prices**:

   | Choice | Workers | Prices (packages) |
   |---|---|---|
   | **Move to another station** | move to that station | move to that station |
   | **Move to no station** | stay, with no station | deleted |
   | **Delete with the station** | deleted | deleted |

4. The station to move to must be **another** of the same service provider's stations, and not deleted.
5. A deleted station disappears from the station list, from drivers' searches and from sub-users' stations. Its **past orders are kept**, with the station's name as it was when each order was placed.
6. The time of the deletion and who deleted it are recorded. The main account gets a **"station deleted"** notification.

### Archive log

7. The **archive log** (سجل الأرشفة) lists the service provider's **deleted stations that have at least one order**. A deleted station with no orders isn't listed.
8. It shows, for each station: its details, city, creation date, deletion date, who deleted it, the **number of orders**, and the **date of the last order**.
9. It is paged, newest deletion first, and can be searched by part of the station name (ignoring letter case).
10. **Who can see it:** the main account, and a sub-user with **Stations → Archive log**.

## Acceptance Criteria

- **Given** a station "Riyadh" with 3 workers and no orders in progress, **when** the main account deletes it and moves everything to "Jeddah", **then** "Riyadh" is deleted, and the 3 workers and Riyadh's prices are now at "Jeddah".
- **Given** a station with workers, **when** the main account deletes it with "move to no station", **then** the workers stay with no station and the station's prices are deleted.
- **Given** a station with workers, **when** the main account deletes it with "delete with the station", **then** its workers are deleted too.
- **Given** a station with an order that is paid but not finished, **when** the main account tries to delete it, **then** deleting is refused with an error.
- **Given** the main account chooses to move everything to the same station it is deleting, or to another provider's station, **when** it deletes, **then** deleting fails with an error.
- **Given** a deleted station with 12 orders, **when** the main account opens the archive log, **then** the station is listed with 12 orders and the date of the last one.
- **Given** a deleted station with no orders, **when** the main account opens the archive log, **then** it isn't listed.

## Open Questions

1. **Archive vs delete.** *Waiting for the requirement from the business or the project manager (user, 2026-12-16).* The permission catalog has both **Archive station** and **Delete station** ([P002](../JobRolesAndPermissions/P002-permission-structure.md)), but the product has only one action: delete. The archive log shows deleted stations that have orders. Are archive and delete the same action? If not, what does archiving do?
2. ~~**Money left in the station's wallet.**~~ Closed 2026-12-16 (user): a station has no wallet, so there is nothing to move.
3. **Prices moved to a station that already offers them.** If "Jeddah" already has a price for "Petrol 91", moving Riyadh's prices gives Jeddah two prices for the same sub-classification, and Jeddah's list of what it offers isn't updated. Should moved prices replace, be dropped, or should moving them be refused?
4. **Workers with no station.** After "move to no station", the workers can't serve any order ([P019](../../Orders/P019-serve-an-order.md) rule 2). Is that intended?
5. **Moving to a paused station.** Today it is allowed. Should it be?
6. **Sub-users aren't allowed yet.** Today only the main account can delete stations and see the archive log. Rules 1 and 10 are the target, from the permission catalog.
7. **Which deleted stations a sub-user sees in the archive log.** A sub-user sees only their own **active** stations ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rules 20–21), and a deleted station is never active. If the archive log followed that rule, a sub-user with **Stations → Archive log** would always see it empty. Does such a sub-user see **all** of the service provider's deleted stations, or only the ones that were **theirs before they were deleted**?
8. **Where a sub-user moves a deleted station's workers and prices.** When a sub-user deletes a station and chooses "move to another station" (rule 3), must that station be one of **their own**, or any of the service provider's stations? Asked in [OpenQuestions-Stations-SubUsers-ServiceProvider](OpenQuestions-Stations-SubUsers-ServiceProvider.md) Q6.
