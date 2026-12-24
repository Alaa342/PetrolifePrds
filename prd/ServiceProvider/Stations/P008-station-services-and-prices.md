# P008 — Service Provider: Station Services and Prices (Classifications)

**Status:** Draft (from current code)

## Rules

### The catalog (owned by Petrolife)

1. Petrolife manages the catalog; a service provider only chooses from it:
   - **Service** (الخدمة), such as Fuel.
   - **Main classification** (التصنيف الرئيسي), such as "Petrol".
   - **Sub-classification** (التصنيف الفرعي), which sits under one main classification, such as "Petrol 91" and "Petrol 95".
2. A service provider can choose only **Active**, not-deleted items.

### What a station offers

3. A station offers **one service** and **one main classification**, and **at least one sub-classification** under that main classification.
4. Each sub-classification the station offers has **its own price** at that station: a number ≥ 0 with at most 2 decimals (for example 2.18 per litre). The same sub-classification can have a different price at each station.
5. A station's price for a sub-classification is called a **package** (باقة). There is one package per sub-classification per station.
6. Offering services is **optional** when a station is created. When the main account sends any of them, all of these are required together: the service, the main classification and at least one sub-classification with its price.
7. Every chosen sub-classification must **belong to the chosen main classification**. Otherwise saving fails.

### Changing what a station offers

8. **Changing the list of sub-classifications** replaces it with the new list:
   - a sub-classification that is **new** gets a price (and needs a service)
   - one that **stays** keeps its price, or gets the new price if a different one was sent
   - one that is **left out** stops being offered: its price is removed
9. **Changing the main classification** without a new list keeps the station's current sub-classifications, which must all belong to the new main classification. Otherwise saving fails.
10. Sending neither a main classification nor a sub-classification list leaves what the station offers **unchanged**.
11. A price can also be changed on its own, from the package screens. There the price can be changed, and so can its description (up to 500 characters), its status (Active / Inactive), its service and its classifications, with the same checks as above. A package can also be deleted there.
12. **Who can change services and prices:** the main account, and Petrolife admins on the package screens. For sub-users, see Open Question 4.

### Effect on orders

13. Drivers and customers can order a sub-classification at a station only while its price is **Active** and not deleted, and the sub-classification is Active ([P018](../../Orders/P018-place-an-order.md)).
14. An order keeps the **price at the moment it was placed**. Changing a price later doesn't change existing orders.

## Acceptance Criteria

- **Given** the main account creates a station with service "Fuel", main "Petrol" and sub-classifications "91" at 2.18 and "95" at 2.33, **when** it is saved, **then** the station offers both, each at its own price.
- **Given** sub-classifications are sent without a main classification, or without a service, **when** the station is saved, **then** saving fails with an error.
- **Given** a main classification is sent with an empty sub-classification list, **when** the station is created, **then** saving fails with an error.
- **Given** "Diesel" doesn't belong to "Petrol", **when** a station is saved with main "Petrol" and sub-classification "Diesel", **then** saving fails with an error.
- **Given** an Inactive or deleted sub-classification, **when** it is chosen, **then** saving fails with an error.
- **Given** a station offers "91" and "95", **when** the main account saves the list "95" at 2.40 and "98" at 2.90, **then** "91" is no longer offered, "95" costs 2.40, and "98" is added at 2.90.
- **Given** a price of 2.185, or a negative price, **when** it is saved, **then** saving fails with an error.
- **Given** an order placed at 2.18, **when** the price changes to 2.40, **then** the order still shows 2.18.

## Open Questions

1. **Removing every service.** An empty list leaves the station unchanged (rule 10), so today a station can't stop offering everything. Should that be possible, and is the station then hidden from drivers?
2. **Deleting a package on its own.** Deleting it from the package screens removes the price, but the station still lists the sub-classification, with no price (shown as 0). Should deleting a package also stop the station offering that sub-classification, or should it be blocked?
3. **Inactive main classifications in the picker.** The list of main classifications offered to a service provider includes Inactive ones, but saving one fails. Should the picker show only Active ones?
4. **Sub-user permission.** Which permission lets a sub-user change a station's services and prices: Stations → Edit, or something else?
5. **Price decimals.** A station's price takes 2 decimals when it is set with the station, but 5 decimals from the package screens. Which is right?
6. **More than one service or main classification per station.** Today a station offers exactly one of each. Is that the business rule?
