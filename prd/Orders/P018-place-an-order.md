# P018 — Orders: Placing an Order

**Status:** Draft (from current code)

## Rules

### Who orders, and who pays

1. Orders are placed by:
   - a **company driver** (سائق شركة), paid by the company
   - a **private driver** (سائق فرد), linked to a customer, paid by that customer
   - a **customer** (فرد) ordering for themselves
2. The order is paid from one **wallet**, which must be **Active**:

   | Who orders | Wallet that pays |
   |---|---|
   | Company driver in a company branch | that branch's wallet |
   | Company driver with no branch | the company's main wallet |
   | Private driver | the customer's wallet |
   | Customer | their own wallet |

### What an order contains

3. An order is for **one car**, at **one station**, for **one sub-classification** under **one service**, at that station's **price** ([P008](../ServiceProvider/Stations/P008-station-services-and-prices.md)), and a **quantity**.
4. **Quantity**: 1–10,000 (litres), up to 3 decimals.
5. **Total price**: 1–100,000 SAR, up to 5 decimals. It must equal **price × quantity, within 1 SAR**. Otherwise the order is refused.
6. **The car:** a driver's car must be **assigned to that driver**; a customer's car must be **their own**. A deleted car can't be used.

### When an order is refused

7. An order is refused when any of these is true:
   - **Driver's day off:** today (Riyadh calendar) is one of the driver's non-working days
   - **Driver's branch paused:** the company paused the driver's branch
   - **Another open order:** the driver (or the customer, for their own orders) already has an order **waiting to be scanned** whose QR code hasn't expired
   - **Station** deleted, paused ([P010](../ServiceProvider/Stations/P010-pause-resume-station.md)) or **closed now** ([P009](../ServiceProvider/Stations/P009-station-working-hours.md))
   - the station's **service provider** is deleted, or its wallet isn't Active
   - the **price** isn't Active at that station for that sub-classification and service, or the **sub-classification** isn't Active
   - the **car's fuel limits** would be exceeded (car budget or car daily limit), for driver orders
   - the paying wallet's **available balance** is less than the total price
8. When several checks fail at once, the error lists each one.

### When the order is placed

9. The total price is **put on hold** (محجوز) in the paying wallet: it leaves the available balance, but isn't paid yet ([P019](P019-serve-an-order.md)). For a driver order, the amount is also reserved against the car's fuel limits.
10. The order gets a **QR code** that is valid for **15 minutes**. The status is **waiting to be scanned** (startedOnHold).
11. The order keeps a **copy** of everything it was placed with: the station, service provider, service, sub-classification and price, the driver, car, company or customer, and the commission ([P021](P021-order-price-and-commission.md)). Later changes to any of them don't change the order.
12. Each order gets a **reference number** (رقم الطلب).
13. **Same request twice:** every order request carries a unique key. Sending the same key again returns the **same order**, so the customer is never charged twice.
14. **Notifications:**
    - the payer (the company, or the customer) gets **"order created"**
    - the wallet owner gets a **low balance** warning when this order takes the available balance **below 100 SAR** (when it was 100 SAR or more before)

## Acceptance Criteria

- **Given** a company driver in branch "Riyadh" with an assigned car, **when** they order 20 litres of "95" at 2.33 at an open station, **then** 46.60 SAR is put on hold in Riyadh's wallet, and the order is waiting to be scanned with a QR code valid for 15 minutes.
- **Given** a total price of 50 SAR for 20 litres at 2.33 (46.60), **when** the order is placed, **then** it is refused for a price mismatch.
- **Given** a total price of 47.20 SAR for 20 litres at 2.33 (46.60), **when** the order is placed, **then** it is accepted (within 1 SAR).
- **Given** today is the driver's day off, **when** they order, **then** the order is refused.
- **Given** the driver has an order waiting to be scanned with a valid QR, **when** they place another, **then** it is refused.
- **Given** a wallet with 30 SAR available, **when** an order of 46.60 SAR is placed, **then** it is refused for insufficient balance.
- **Given** a station closed now, or paused, **when** a driver orders there, **then** it is refused.
- **Given** a car not assigned to the driver, **when** they order with it, **then** it is refused.
- **Given** an order was placed, **when** the same request is sent again with the same key, **then** the same order is returned and nothing more is put on hold.
- **Given** a wallet with 120 SAR available, **when** an order of 46.60 SAR is placed, **then** the wallet owner gets a low balance warning.

## Open Questions

1. **The 1 SAR tolerance.** Why is the total allowed to differ from price × quantity by up to 1 SAR, and which amount is charged? Today the amount sent by the app is charged, not price × quantity.
2. **Driver's day off for private drivers.** The day-off check applies to every driver. Is that right for a customer's private driver?
3. **"One open order" after a scan.** A driver can place a new order as soon as their previous one is scanned, even while it is still being served. Is that intended?
4. **Service provider not approved or disabled.** Today orders are accepted at their stations (only a deleted provider is refused). Should they be refused?
5. **Low balance threshold.** 100 SAR is the default and can be changed per environment. Is 100 SAR the business value?
6. **Driver's daily wallet limit.** There is an older daily spending limit per driver that is no longer checked (only the car's limits are). Is the driver's own limit dropped?
