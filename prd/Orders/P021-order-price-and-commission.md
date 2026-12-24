# P021 — Orders: Order Price and Petrolife Commission

**Status:** Draft (from current code)

## Rules

1. Petrolife takes a **commission** on every order. It is set by Petrolife, never by the service provider.
2. The commission is set **per service**, and can be set differently for **one sub-classification under a service**. When a sub-classification has its own commission, it is used; otherwise the service's commission is used.
3. A commission is one of two types:
   - **Percentage**: a percentage of the order's total price. Example: 1% of 46.60 SAR = 0.466 SAR.
   - **Value**: an amount **per litre**. Example: 0.02 SAR × 20 litres = 0.40 SAR.
4. Each order is split:
   - **Commission**: from rule 3, rounded to 5 decimals
   - **Net price** (paid to the service provider): total price − commission
   - **VAT on the commission**: 15% of the commission, rounded to 5 decimals
   - **Commission without VAT**: commission − VAT on the commission
5. So **total price = net price + commission** exactly, and **commission = VAT + commission without VAT** exactly.
6. The commission type, value and amounts are **saved on the order** when it is placed ([P018](P018-place-an-order.md) rule 11). Changing the commission later doesn't change existing orders.
7. The service provider is paid the **net price** when the order is completed ([P019](P019-serve-an-order.md) rule 7). Petrolife's commission is billed to the service provider in the monthly invoice ([P023](../ServiceProvider/Invoices/P023-provider-monthly-invoice.md)).
8. Money amounts are kept with **5 decimals**, and litres with **3 decimals**.

## Acceptance Criteria

- **Given** a Value commission of 0.02 SAR per litre, **when** an order of 20 litres for 46.60 SAR is placed, **then** the commission is 0.40, the net price is 46.20, the VAT is 0.06 and the commission without VAT is 0.34.
- **Given** a Percentage commission of 1%, **when** an order of 46.60 SAR is placed, **then** the commission is 0.466 and the net price is 46.134.
- **Given** the service "Fuel" has 1% and "Petrol 95" under "Fuel" has 0.5%, **when** an order for "Petrol 95" is placed, **then** 0.5% is used.
- **Given** an order was placed with 1%, **when** Petrolife changes the commission to 2%, **then** the order still has 1%.

## Open Questions

1. **"Per unit" or "per transaction".** A commission is also set as **per unit** or **per transaction**, but this setting isn't used: a Value commission is always per litre, and a Percentage is always of the total. What should "per transaction" do (for example, a fixed amount per order)?
2. **VAT inside the commission.** VAT is taken as 15% **of** the commission (0.40 → 0.06 VAT, 0.34 without VAT). If the commission includes VAT, VAT is usually 15/115 of it (0.40 → 0.052). Which is right?
3. **VAT on the fuel.** Is the station's price VAT-inclusive? The order doesn't split VAT on the fuel itself.
