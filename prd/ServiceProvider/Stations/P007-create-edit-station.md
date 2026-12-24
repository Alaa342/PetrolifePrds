# P007 — Service Provider: Create and Edit Station

**Status:** Draft (from current code)

## Rules

1. A **station** (محطة) is a branch of a service provider. P005 and P006 call it a *branch*; both words mean the same thing.
2. A station belongs **only** to the service provider that created it. No other service provider can see, edit or use it.
3. **Who can create and edit a station:**
   - the **main account**, always
   - a **sub-user** with **Stations → Add** (create) or **Stations → Edit** (edit), see [P002](../JobRolesAndPermissions/P002-permission-structure.md). A sub-user edits only **their own stations** ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rule 20).
4. **Station details:**
   - **Name**: required, 3–255 characters, letters, digits, spaces and `_`, in **one script** (English or Arabic, never mixed). Names can be a list separated by `,` or `/`.
   - **City**: required, must be a city that exists.
   - **Address**: optional, 5–25 characters, same character rules as the name.
   - **Region** (state): optional, 5–25 characters, same character rules as the name.
   - **Email**: optional, a valid email address.
   - **Phone**: optional.
   - **Postal code**: optional, exactly 5 digits.
   - **Location**: optional latitude and longitude, plus an optional map link (a valid URL).
5. A station **without a location never appears** to drivers and customers looking for a nearby station ([P017](../../Orders/P017-find-a-station.md)).
6. When a station is created:
   - it is **active** (not paused, [P010](P010-pause-resume-station.md)) and **Always open** (open 24/7, [P009](P009-station-working-hours.md) rule 5), with no working hours, **unless** it is created with Always open turned off, to work by its working hours instead (user, 2026-12-20; [T030](../../../Engineering/tasks/T030-sub-user-create-station.md)). Its working hours are then added right after creating it ([P009](P009-station-working-hours.md))
   - the main account gets a **"station created"** notification
7. The services and prices a station offers can be set when it is created, or later ([P008](P008-station-services-and-prices.md)). A station can be created with none.
8. **Editing** changes only the fields that are sent. At least one field must be sent. The same rules as rule 4 apply to each field.
9. A **deleted** station can't be edited.
10. A station has **no wallet of its own**. Only a company's branches have one. Order money goes to the service provider's main wallet ([P019](../../Orders/P019-serve-an-order.md) rule 6) (user, 2026-12-16).

11. **A station a sub-user creates becomes one of their stations** automatically, so they can set it up and see it right away. A sub-user with **all branches** already has every station ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rule 26), so nothing changes for them (user, 2026-12-20).

## Acceptance Criteria

- **Given** the main account, **when** it creates a station with the name "Riyadh North" and an existing city, **then** the station is created, active and Always open, with no wallet of its own, and the main account is notified.
- **Given** a name of 2 characters, or a name mixing Arabic and English letters, **when** a station is saved, **then** saving fails with an error.
- **Given** a city that doesn't exist, **when** a station is saved, **then** saving fails with an error.
- **Given** a postal code `1234` or `12a45`, **when** a station is saved, **then** saving fails with an error.
- **Given** a station without latitude and longitude, **when** a driver searches for nearby stations, **then** that station is never returned.
- **Given** service provider A's station, **when** service provider B tries to edit it, **then** it is refused as not found.
- **Given** an edit request with no fields, **when** it is sent, **then** it fails with an error.
- **Given** a sub-user with Stations → Edit whose stations are "Riyadh" only, **when** they edit "Jeddah", **then** they are refused.
- **Given** a sub-user with Add station whose stations are "Riyadh" only, **when** they create "Riyadh North", **then** their stations are "Riyadh" and "Riyadh North", and they can add its working hours.

## Open Questions

1. **Unique station name.** Today two stations of the same service provider can have the same name. Should the name be unique per service provider?
2. **Station phone.** Today any text is accepted. Should it be a Saudi number (`05xxxxxxxx` / `+9665xxxxxxxx`) like the other phone fields?
3. **Address and region length.** 5–25 characters is short for an address. Are these limits right?
4. **Is a location required?** A station without one can't be found by drivers (rule 5). Should the location be required for a service provider's station?
5. ~~**A sub-user creates a station.**~~ Decided 2026-12-20 (user): it becomes one of their stations automatically (rule 11).
6. **Sub-users aren't allowed yet.** Today only the main account can create and edit stations. Rule 3 is the target, from the permission catalog.
7. ~~**Does Add include the first working hours?**~~ Decided 2026-12-20 (user): a sub-user with **Add station** may create the station and add its shifts (`POST /branch`, `POST /branch/shifts`), and see its prices. Changing or deleting shifts later needs Edit. Because Add can add shifts, it can add them to any of the sub-user's stations, not only new ones (accepted). See [T030](../../../Engineering/tasks/T030-sub-user-create-station.md).
8. **A new station is Always open.** It is created open 24/7, so it gets orders around the clock until its working hours are set and Always open is turned off (rule 6). Is that the intended default, or should a new station start with working hours?
