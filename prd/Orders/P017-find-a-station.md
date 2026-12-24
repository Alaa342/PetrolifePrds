# P017 — Orders: Finding a Station

**Status:** Draft (from current code)

## Rules

1. **Drivers** and **customers** (individuals, أفراد) look for stations near them in their app. Companies, service providers and workers don't use this search.
2. They search by **their location** and a **service** (required), and can narrow it to one **sub-classification** (for example "Petrol 95").
3. The search covers a **radius** around them: **100 km** unless they choose another distance.
4. A station is shown only if **all** of these are true:
   - it isn't deleted, and its service provider isn't deleted
   - it isn't **paused** ([P010](../ServiceProvider/Stations/P010-pause-resume-station.md))
   - it is **open now** ([P009](../ServiceProvider/Stations/P009-station-working-hours.md))
   - it has a **location** ([P007](../ServiceProvider/Stations/P007-create-edit-station.md))
   - when a sub-classification is chosen: the station offers it, with an **Active price** under the chosen service ([P008](../ServiceProvider/Stations/P008-station-services-and-prices.md))
5. Stations are sorted **nearest first**.
6. Each station shows its details, city, the service provider's name and logo, and, when a sub-classification was chosen, **its price** there.
7. A station that **closes within the next hour** shows its closing time ([P009](../ServiceProvider/Stations/P009-station-working-hours.md) rule 8).

## Acceptance Criteria

- **Given** a driver in Riyadh, **when** they search for "Fuel" with no radius, **then** they see open, active stations within 100 km, nearest first.
- **Given** a station that is paused, closed now, deleted or has no location, **when** a driver searches near it, **then** it isn't shown.
- **Given** the driver chooses "Petrol 95", **when** they search, **then** they see only stations with an Active price for "Petrol 95" under "Fuel", each with that price.
- **Given** a station closing in 40 minutes, **when** a driver searches, **then** it is shown with its closing time.

## Open Questions

1. **Result limit.** The search accepts a "maximum number of stations", but today it returns every match in the radius. Should there be a limit?
2. **Search without a sub-classification.** Without one, a station is shown whatever it offers, even if it offers nothing under the chosen service. Should the service filter apply on its own too?
3. **Unapproved or disabled service providers.** Today their stations still show (only a deleted provider is hidden). Should a provider that isn't approved by Petrolife, or is disabled, be hidden?
