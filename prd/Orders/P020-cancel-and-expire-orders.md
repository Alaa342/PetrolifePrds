# P020 — Orders: Cancelling and Expiring Orders

**Status:** Draft (from current code)

## Rules

### Cancelling

1. **Who can cancel:**
   - a **driver**: their own orders
   - a **customer**: the orders they placed for themselves (not their private drivers' orders)
   - a **worker**: the orders they scanned
2. **When each one can cancel:**

   | Status | Driver / customer | Worker |
   |---|---|---|
   | Waiting to be scanned | ✓ | ✗ |
   | Service started | ✗ | ✓ |
   | Verifying | ✗ | ✓ |
   | Completed, Cancelled, Expired | ✗ | ✗ |

   Once the worker **scans** the order, the driver or customer can **never** cancel it (user, 2026-12-16). Today they still can in Verifying.
3. On cancelling:
   - the amount on hold goes **back to the available balance** of the paying wallet
   - for a driver order, the car's fuel limit reservation is released
   - the order becomes **Cancelled**, with the time saved
4. **Notifications:** the payer is told the order failed (reason: cancelled). The other side is told too: when the **driver** cancels, the **worker**; otherwise the **customer** (the driver, or the customer who ordered).

### Expiring

5. An order **waiting to be scanned** whose QR code is **older than 15 minutes** becomes **Expired**. This is checked **every 10 minutes**, and also when someone scans the old QR code ([P019](P019-serve-an-order.md) rule 2).
6. On expiry, the amount on hold goes back to the available balance, and the car's fuel limit reservation is released.
7. **Notification:** only the customer is told (the driver when the order has one, otherwise the customer who ordered).

## Acceptance Criteria

- **Given** a driver's order waiting to be scanned, **when** the driver cancels it, **then** it is Cancelled and the amount is available again in the paying wallet.
- **Given** an order in Service started, **when** the driver tries to cancel it, **then** it is refused.
- **Given** an order waiting to be scanned, **when** a worker tries to cancel it, **then** it is refused.
- **Given** an order in Service started, **when** the worker who scanned it cancels it, **then** it is Cancelled and the driver is told.
- **Given** an order in Verifying (photos sent), **when** the driver or customer tries to cancel it, **then** it is refused.
- **Given** a completed order, **when** anyone tries to cancel it, **then** it is refused.
- **Given** a QR code created 20 minutes ago and never scanned, **when** the expiry check runs, **then** the order is Expired, the amount is available again, and the driver is told.

## Open Questions

1. ~~**Cancelling in Verifying.**~~ Closed 2026-12-16 (user): never, once the worker scanned (rule 2).
2. **The service provider isn't told.** No one at the service provider is notified of a cancelled or expired order. Should they be?
3. **A customer cancelling their private driver's order.** Today the customer can't. Should they be able to?
4. **Cancel reason.** Should the person cancelling give a reason?
5. **Up to 10 minutes late.** An order can stay "waiting to be scanned" up to 10 minutes after its QR expired, with the money still on hold, until the next check. Is that acceptable?
