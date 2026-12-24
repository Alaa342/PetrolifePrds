# P015 — Service Provider: Assign Workers to Stations

**Status:** Draft (from current code)

## Rules

1. A worker works at **at most one station** at a time. A worker can also have **no station**.
2. A worker can serve orders **only at their own station** ([P019](../../Orders/P019-serve-an-order.md)). A worker with no station can't serve any order.
3. A worker's station can be set in three ways:
   - when the worker is **added** ([P013](P013-add-edit-delete-worker.md))
   - in the worker's **edit**
   - by **moving workers** (نقل العمال): one or more workers at once to one station
4. The station must be one of the **same service provider's** stations and not deleted.
5. **Moving workers:**
   - at least one worker must be chosen
   - every chosen worker must belong to the service provider and not be deleted. If any isn't, nothing moves
   - if any chosen worker is **already at** the target station, nothing moves, and the error names each such worker
   - after the move, the main account gets a **"workers assigned"** notification naming the workers and the station
6. When a station is deleted, its workers move or are deleted according to the main account's choice ([P011](../Stations/P011-delete-station-archive-log.md)).
7. **Who can do it:** the main account. For sub-users, see Open Question 1.

## Acceptance Criteria

- **Given** workers "Ali" and "Omar" at "Riyadh", **when** the main account moves both to "Jeddah", **then** both are at "Jeddah", and the main account is notified with both names.
- **Given** "Ali" is already at "Jeddah", **when** the main account moves "Ali" and "Omar" to "Jeddah", **then** nothing moves, and the error says "Ali" is already there.
- **Given** a worker of another service provider in the list, **when** the main account moves workers, **then** nothing moves and it fails with an error.
- **Given** an empty list of workers, **when** the main account moves workers, **then** it fails with an error.
- **Given** a deleted station or another provider's station as the target, **when** the main account moves workers, **then** it fails with an error.
- **Given** "Ali" at "Riyadh", **when** a driver's order at "Jeddah" is scanned by "Ali", **then** it is refused.

## Open Questions

1. **Sub-user permission.** Which permission lets a sub-user move workers: Workers → Edit? And may they move a worker only between their own stations?
2. **Moving to a paused station.** Today it is allowed. Should it be?
3. **Moving a worker during an order.** Today a worker can be moved in the middle of an order. Can they still finish it at the old station? (Today, yes: finishing doesn't check the station.) Should moving be refused while they have an order in progress?
4. **Workers with no station.** Should a worker always have a station, like a sub-user always has at least one branch ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rule 17)?
