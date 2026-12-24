# P010 — Service Provider: Pause and Resume Station

**Status:** Draft (from current code)

## Rules

1. A station can be **paused** (إيقاف مؤقت) and later **resumed**. Pausing doesn't delete anything.
2. **Who can pause and resume:** the main account, and a sub-user with **Stations → Pause temporarily** for their own stations ([P002](../JobRolesAndPermissions/P002-permission-structure.md)). It doesn't need Edit station. A paused station is still one of the sub-user's stations, so they can **resume** it too ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rule 21) (user, 2026-12-22; [T037](../../../Engineering/tasks/T037-pause-resume-station-endpoint.md), [T038](../../../Engineering/tasks/T038-sub-user-paused-stations-stay-theirs.md)).
3. A station **can't be paused while it has an order in progress**, meaning an order that isn't Completed, Cancelled or Expired (user, 2026-12-16): waiting to start, verifying the car plate and pump, or being served (user, 2026-12-22, [T037](../../../Engineering/tasks/T037-pause-resume-station-endpoint.md)). The pause is refused with an error. Resuming is never refused for this reason.
4. While a station is paused:
   - it **doesn't appear** to drivers and customers looking for a station ([P017](../../Orders/P017-find-a-station.md))
   - **new orders are refused** ([P018](../../Orders/P018-place-an-order.md))
   - sub-users who have it **keep it**: it still appears and works for them, shown as paused ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rule 21, user, 2026-12-22)
   - it **can't be newly given** to a sub-user ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rule 18)
5. The station keeps its details, services, prices, working hours and workers while paused.
6. The main account gets a **"station paused"** or **"station resumed"** notification, only when the state actually changes. Pausing a station that is already paused does nothing.
7. The time of the pause and who paused it are recorded.

## Acceptance Criteria

- **Given** an active station with no orders in progress, **when** the main account pauses it, **then** it is paused, the main account is notified, and drivers no longer see it.
- **Given** a station with an order that is paid but not finished, **when** the main account tries to pause it, **then** the pause is refused with an error.
- **Given** a paused station, **when** a driver tries to order there, **then** the order is refused.
- **Given** a paused station, **when** the main account resumes it, **then** drivers can find it and order again (during its working hours), and the main account is notified.
- **Given** a paused station, **when** the main account pauses it again, **then** nothing changes and no notification is sent.
- **Given** a sub-user with Pause temporarily whose station "Riyadh" is paused, **when** they resume "Riyadh", **then** it is active again; **when** they try to resume a paused station that isn't theirs, **then** they are refused with the generic message.

## Open Questions

1. **Workers at a paused station.** Today a worker at a paused station can still sign in. Should they be blocked, or see a message?
2. ~~**Sub-users aren't allowed yet.**~~ Closed 2026-12-22 (user): a sub-user with Pause temporarily pauses and resumes their own stations (rule 2), [T037](../../../Engineering/tasks/T037-pause-resume-station-endpoint.md).
