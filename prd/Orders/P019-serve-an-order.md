# P019 — Orders: Serving an Order at the Station

**Status:** Draft (from current code)

## Rules

### Order statuses

1. An order moves through these statuses:

   | Status | Meaning |
   |---|---|
   | **Waiting to be scanned** (startedOnHold) | placed and paid on hold; QR code valid for 15 minutes |
   | **Service started** (serviceStarted) | a worker scanned the QR code |
   | **Verifying** (verifyingCarPlateAndStationPump) | the worker sent the car plate and pump photos |
   | **Completed** (completed) | the worker finished; money paid |
   | **Cancelled** (cancelled) | see [P020](P020-cancel-and-expire-orders.md) |
   | **Expired** (expired) | not scanned within 15 minutes, see [P020](P020-cancel-and-expire-orders.md) |

### 1. Scan (start)

2. A **worker** scans the customer's QR code in the worker app. The scan is accepted only if:
   - the order is **waiting to be scanned** (not cancelled, expired, completed or already started)
   - the QR code **hasn't expired**. If it has, the order becomes **Expired** and the scan is refused
   - the worker works at **the order's station** ([P015](../ServiceProvider/Workers/P015-assign-workers-to-stations.md))
   - the station is **open now** ([P009](../ServiceProvider/Stations/P009-station-working-hours.md) rule 6). Outside its working hours **no new order can be scanned** (user, 2026-12-16). Today the scan doesn't check this.
   - everything in the QR code **matches the order**: the code itself, the car and its number, the service, the sub-classification, the station, the reference number, the total price, the litres, and the driver (or the customer)
3. The order becomes **Service started**, with the worker's name and phone saved on it. The payer gets **"order started"**.

### 2. Photos

4. The worker who scanned the order sends **two photos**: the **car plate** and the **station pump**. Both are required.
5. Only the worker who scanned the order can send them, and only while it is **Service started**. The order becomes **Verifying**.

### 3. Complete

6. The worker who scanned the order **completes** it, only while it is **Verifying**. An order scanned while the station was open can still get its photos and be completed **after the station closes** (user, 2026-12-16).
7. On completion, the money moves:
   - the **total price** leaves the paying wallet (it was on hold, [P018](P018-place-an-order.md) rule 9)
   - the **net price** (total price minus Petrolife's commission, [P021](P021-order-price-and-commission.md)) is added to the **service provider's main wallet**, and is available at once
   - both movements show in each wallet's transaction history
   - for a driver order, the amount is counted against the car's fuel limits
8. **Notifications:**
   - the payer gets **"order completed"**
   - the service provider gets **"station order completed"**
   - the payer gets **"repeated fuelling"** when the driver has completed **more than one order today** (Riyadh day)

### Picking up again

9. When an app restarts in the middle of an order, it gets the order back:
   - a **driver or customer**: their latest order waiting to be scanned, with a valid QR code
   - a **worker**: their latest order in **Service started** or **Verifying**. The worker also gets a reminder notification.

### The worker's orders

10. A worker sees **their own orders for one day**, one page at a time, newest first, and can filter by status, station, driver, driver name, order or reference number.

## Acceptance Criteria

- **Given** an order waiting to be scanned at "Riyadh", **when** a worker at "Riyadh" scans a matching QR code, **then** the order is Service started with that worker, and the payer is notified.
- **Given** a worker at "Jeddah", **when** they scan an order for "Riyadh", **then** it is refused.
- **Given** a QR code placed 16 minutes ago, **when** it is scanned, **then** it is refused and the order becomes Expired.
- **Given** a QR code whose litres differ from the order's, **when** it is scanned, **then** it is refused.
- **Given** an order in Service started, **when** its worker sends only the car plate photo, **then** it is refused.
- **Given** an order started by "Ali", **when** "Omar" tries to send the photos or complete it, **then** it is refused.
- **Given** an order of 46.60 SAR with a commission of 0.40 SAR in Verifying, **when** its worker completes it, **then** 46.60 SAR leaves the payer's wallet, 46.20 SAR is added to the service provider's wallet, and both are notified.
- **Given** an order still in Service started, **when** the worker tries to complete it, **then** it is refused.
- **Given** a station open until 22:00, **when** a worker scans an order at 22:05, **then** the scan is refused because the station is closed.
- **Given** a station open until 22:00 and an order scanned at 21:55, **when** the worker sends the photos and completes it at 22:10, **then** it is completed normally.

## Open Questions

1. **Who verifies the photos?** The status says "verifying", but nobody checks the photos: the same worker can complete the order right after sending them. Is a review step intended (by whom), or are the photos only kept as evidence?
2. ~~**Which wallet gets the money?**~~ Closed 2026-12-16 (user): the service provider's main wallet is right. A station has no wallet; only company branches have one.
3. **Inactive or deleted worker.** Scanning checks only that the worker exists and is at the station. Should an Inactive worker be refused here too? (An Inactive worker can't make requests at all today, [P014](../ServiceProvider/Workers/P014-worker-status-password-sign-in.md) rule 3.)
4. ~~**Station closing during an order.**~~ Closed 2026-12-16 (user): an order scanned while the station was open can be finished after it closes, and no new order can be scanned while it is closed (rules 2 and 6).
5. **Worker statistics.** The worker app also shows statistics (all-time, per day, today). Which figures should it show? Not covered here.
