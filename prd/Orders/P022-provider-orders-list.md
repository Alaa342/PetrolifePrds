# P022 — Orders: Service Provider's Orders (Operations Log)

**Status:** Draft (from current code)

## Rules

1. The service provider sees its stations' orders in the **operations log** (سجل العمليات).
2. **Who can see it:** the main account sees every order of its stations. A sub-user with **Operations log → View** sees only the orders of **their own active stations** ([P002](../ServiceProvider/JobRolesAndPermissions/P002-permission-structure.md), [P006](../ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rules 20–21).
3. The log shows **completed orders only**, newest first, one page at a time (up to 100 per page).
4. It can be filtered by: **station**, **driver**, **worker**, **date range** (Riyadh days, by the date the order was placed; the end date includes its whole day), part of the **driver's name**, **order**, and **reference number**. The station and the worker must be the service provider's own.
5. For each order it shows: reference number, date, station, worker, service, sub-classification, price, litres, car number, total price, net price, and the commission details ([P021](P021-order-price-and-commission.md)).
6. The log also shows **totals**: litres, number of completed orders, and total price, over **all** the service provider's completed orders.
7. **An order's details** are opened by its reference number, only for the service provider's own orders, and include the car plate and pump photos.

## Acceptance Criteria

- **Given** 3 completed orders and 1 cancelled order at "Riyadh", **when** the main account opens the log, **then** it sees the 3 completed orders.
- **Given** the filter 2026-12-01 to 2026-12-01, **when** the main account opens the log, **then** it sees the orders placed on 1 December (Riyadh time), including those at 23:30.
- **Given** an end date before the start date, **when** the log is opened, **then** it fails with an error.
- **Given** another provider's station or worker in the filter, **when** the log is opened, **then** it fails with an error.
- **Given** another provider's order reference number, **when** the main account opens its details, **then** it is refused as not found.

## Open Questions

1. **Only completed orders.** The log accepts a status filter, but always shows completed orders only. Should it show orders in progress, cancelled and expired too?
2. **Totals ignore the filters.** The totals cover every completed order, whatever the filters. Should they follow the filters (for example, one station's totals)?
3. **Operations log → Download.** Which file format and which columns?
4. **Operations log → Report a problem.** It opens a support ticket about an order. Should the ticket be linked to the order?
5. **Delivery requests** (طلبات التوصيل) is a page in the permission catalog, but delivery requests don't exist in the product yet. They will need their own PRD.
6. **Sub-users aren't allowed yet.** Today only the main account (and a branch manager, see [P013](../ServiceProvider/Workers/P013-add-edit-delete-worker.md) Open Question 6) can open the log.
