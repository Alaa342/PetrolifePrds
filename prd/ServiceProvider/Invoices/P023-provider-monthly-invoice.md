# P023 — Service Provider: Monthly Invoice (Petrolife Commission)

**Status:** Draft (from current code)

## Rules

1. Every month, Petrolife issues each service provider a **monthly invoice** for **Petrolife's commission** on the previous month's orders ([P021](../../Orders/P021-order-price-and-commission.md)).
2. Invoices are issued at **00:00 on the 1st of each month, Riyadh time**, for the **previous calendar month** (Riyadh time).
3. A month's invoice covers the service provider's **completed** orders **placed** in that month, **even when** an order is completed after the month ended (user, 2026-12-16). An order always goes on the invoice of the month it was placed in. When such orders are added: Open Question 1.
4. A service provider gets **at most one invoice per month**, and **none** for a month with no completed orders. Deleted service providers get no invoice.
5. An invoice shows:
   - the service provider's name, phone, email, address, tax number and commercial registration number, **as they were when the invoice was issued**
   - the month and year, a reference number, and an **invoice code** `PL-INV-YYYYMM-<reference number>`, for example `PL-INV-202611-1042`
   - the number of orders
   - **total commission**, **VAT on the commission**, and **commission without VAT**
   - one line per order: service, sub-classification, litres, price, commission, VAT and commission without VAT
6. **The invoice list** shows the service provider's invoices, newest month first, one page at a time, and can be filtered by year, month and invoice code. Each row shows the totals, the invoice code and the status of the provider's own uploaded invoice ([P024](P024-upload-invoice-and-review.md)).
7. **An invoice's details** show its totals and its orders, one page at a time, newest first. Each order shows its reference number, date, total price, commission rate (as a percentage) and commission.
8. **Who can see invoices:** the main account. A sub-user with **Invoices → View** sees only the lines of their own active stations' orders ([P006](../JobRolesAndPermissions/P006-assign-job-roles-to-users.md) rule 22). Petrolife admins can open any service provider's invoice.

## Acceptance Criteria

- **Given** a service provider completed 40 orders in November, **when** the invoice run starts on 1 December at 00:00 Riyadh time, **then** it gets one November invoice with 40 orders and the total commission of those orders.
- **Given** a service provider had no completed orders in November, **when** the run starts, **then** it gets no November invoice.
- **Given** the November invoice already exists, **when** the run starts again, **then** no second invoice is issued.
- **Given** an order placed and completed on 30 November at 23:50 Riyadh time, **when** the November invoice is issued, **then** the order is on it.
- **Given** an order placed on 30 November at 23:55 and completed on 1 December at 00:05 Riyadh time, **then** it is on the **November** invoice, not December's.
- **Given** another provider's invoice, **when** the main account opens it, **then** it is refused as not found.

## Open Questions

1. **When late orders join the invoice.** Rule 3 (user, 2026-12-16) puts an order placed on 30 November at 23:55 on the November invoice. But the November invoice is issued at 00:00 on 1 December, when that order isn't completed yet, and once a worker scans an order there is no time limit to complete it. Which should happen?
   - **a)** The invoice is issued later (for example on the 2nd or 3rd), and an order still unfinished then is left off.
   - **b)** The invoice is issued on the 1st, and orders completed later are **added to it**, so an issued invoice can still change.
   - **c)** The invoice waits until **every** order placed in that month is Completed, Cancelled or Expired.

   Today the order lands on no invoice.
2. **Paying the invoice.** How does the service provider pay Petrolife's commission: is it taken from their wallet, settled separately, or deducted from settlements? Nothing in the product pays it today.
3. **Notification.** The service provider isn't told when an invoice is issued. Should they be?
4. **Invoices → Download.** Which format (PDF?) and which content?
5. **Line amounts.** Each line has empty fields for the order's total price, VAT and price without VAT. Should the invoice show the fuel value of each order too, or only the commission?
6. **Sub-users aren't allowed yet.** Today only the main account can open the invoice screens.
