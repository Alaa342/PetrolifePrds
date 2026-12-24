# P009 — Service Provider: Station Working Hours

**Status:** Draft (from current code)

## Rules

1. A station's working hours are a list of **shifts** (ورديات). Each shift is for **one day of the week** (Sunday to Saturday) and is either:
   - **all day**, or
   - **from a start time to an end time**, written `HH:mm` in **Riyadh time**. The end can be `24:00` (midnight) and must be **after** the start.
2. A day can have **several shifts**, for example 06:00–12:00 and 16:00–23:00.
3. Shifts on the same day **can't overlap**. An all-day shift overlaps any other shift on that day. Shifts that only touch (one ends at 12:00, the next starts at 12:00) don't overlap.
4. A shift can be **added, changed and deleted**. The same checks apply when it is changed.
5. **Always open** (مفتوح دائماً): the station can be marked open 24/7. Its shifts are then **ignored but kept**, and they apply again when Always open is turned off.
6. **Open now.** A station is open when it is Always open, **or** one of today's shifts covers the current Riyadh time.
7. A station that is **closed now**:
   - doesn't appear to drivers and customers looking for a station ([P017](../../Orders/P017-find-a-station.md))
   - **refuses new orders** ([P018](../../Orders/P018-place-an-order.md))

   This includes a station with **no shifts** that isn't Always open, for example a new station: it gets **no orders** until it has working hours or is marked Always open (user, 2026-12-16).
8. **Closing soon.** When a station closes within the **next hour**, drivers see its closing time. Shifts that follow on directly (also into the next day) count as one opening, so a station open 18:00–24:00 and then 00:00–06:00 doesn't show as closing at midnight. An Always open station never shows a closing time.
9. **Who can see and change working hours:** anyone who can see the station sees its shifts (for a sub-user, **Stations view**). Changing them: the main account, and a sub-user on **their own stations** only: **Add station** adds shifts, **Edit station** changes and deletes them (user, 2026-12-22; [T030](../../../Engineering/tasks/T030-sub-user-create-station.md), [T039](../../../Engineering/tasks/T039-sub-user-station-shifts.md)). A shift of a station that isn't theirs is refused with the generic message. Branch employees can't manage shifts (user, 2026-12-22).
10. **Closing doesn't stop an order that was already scanned.** When a station closes, a worker can still send the photos and complete an order **scanned while it was open**, but can't **scan a new order** until it opens again ([P019](../../Orders/P019-serve-an-order.md) rules 2 and 6) (user, 2026-12-16).
11. **A station with an order in progress can't be paused or deleted.** An order is in progress until it is Completed, Cancelled or Expired (user, 2026-12-16). See [P010](P010-pause-resume-station.md) rule 3 and [P011](P011-delete-station-archive-log.md) rule 2. For changing working hours, see Open Question 4.

## Acceptance Criteria

- **Given** a station with a Sunday shift 08:00–16:00, **when** the main account adds a Sunday shift 15:00–20:00, **then** saving fails because they overlap.
- **Given** a station with a Sunday shift 08:00–12:00, **when** the main account adds a Sunday shift 12:00–18:00, **then** it is saved.
- **Given** a shift with end 08:00 and start 10:00, **when** it is saved, **then** saving fails with an error.
- **Given** a station with an all-day Monday shift, **when** any other Monday shift is added, **then** saving fails.
- **Given** a station with only a Sunday shift 08:00–16:00, **when** a driver orders there on Sunday at 17:00 Riyadh time, **then** the order is refused because the station is closed.
- **Given** a new station with no shifts that isn't Always open, **when** a driver tries to order there, **then** the order is refused because the station is closed.
- **Given** a station marked Always open with no shifts, **when** a driver searches at 03:00, **then** the station is shown as open.
- **Given** a station is Always open and has shifts, **when** Always open is turned off, **then** its shifts apply again.
- **Given** a station open until 22:00, **when** a driver searches at 21:15, **then** the station shows the closing time 22:00.

## Open Questions

1. ~~**A new station is closed.**~~ Closed 2026-12-16 (user): a station with no shifts that isn't Always open gets no orders (rule 7).
2. ~~**Sub-user permission.**~~ Closed 2026-12-22 (user): Add station adds shifts, Edit station changes and deletes them and changes Always open, on the sub-user's own stations only (rule 9).
3. **Overnight shifts.** A shift can't cross midnight. It must be split into two (for example 22:00–24:00 and 00:00–02:00 the next day). Is that acceptable?
4. **Changing working hours while an order is in progress.** Can the main account change a shift or turn off Always open while an order is in progress? An order that was already scanned isn't affected (rule 10). But an order **waiting to be scanned** can no longer be scanned once the station is closed, so it expires after 15 minutes and the payer gets the money back.
