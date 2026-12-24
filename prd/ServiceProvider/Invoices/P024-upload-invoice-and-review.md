# P024 — Service Provider: Uploading Its Invoice and Petrolife's Review

**Status:** Draft (from current code)

## Rules

### Uploading

1. For each monthly invoice ([P023](P023-provider-monthly-invoice.md)), the service provider uploads **its own invoice** to Petrolife, as a **photo**: an image up to 5 MB.
2. **Who can upload:** the main account, and a sub-user with **Invoices → Upload invoice** ([P002](../JobRolesAndPermissions/P002-permission-structure.md)).
3. Every monthly invoice has an **upload status**:

   | Status | Meaning |
   |---|---|
   | **Not uploaded** | nothing uploaded yet |
   | **Pending** | uploaded, waiting for Petrolife's review |
   | **Approved** | accepted by Petrolife |
   | **Rejected** | refused by Petrolife, with a reason |

4. Uploading sets the status to **Pending** and clears any earlier rejection reason. The service provider can **upload again** (replacing the photo) while the status is Not uploaded, Pending or Rejected.
5. Once **Approved**, the invoice **can't be uploaded again**.
6. The uploaded photo is **private**: only the service provider and Petrolife admins can see it.

### The service provider's list

7. The **uploaded invoices list** shows, for each monthly invoice: the invoice code, the period (first and last day of the month), the **total fuel value** (the sum of the month's completed orders' total prices) and the upload status. It can be filtered by status, newest month first.
8. An invoice's details show the photo, its status, the rejection reason, and when it was uploaded and reviewed.

### Petrolife's review

9. A **Petrolife admin** approves or rejects an upload. Only a **Pending** upload can be reviewed.
10. A **rejection needs a reason**, up to 500 characters, which the service provider sees. An approval has no reason.
11. The review queue lists service providers' monthly invoices, **oldest upload first**, and can be filtered by upload status, service provider, year, month and invoice code.
12. When reviewing, the admin can open the monthly invoice and its orders to compare them with the photo.

## Acceptance Criteria

- **Given** a monthly invoice with nothing uploaded, **when** the main account uploads a photo, **then** the status becomes Pending.
- **Given** a Rejected upload, **when** the main account uploads a new photo, **then** the status is Pending again and the old reason is cleared.
- **Given** an Approved upload, **when** the main account uploads again, **then** it is refused with an error.
- **Given** a request with no photo, or a file over 5 MB, **when** it is sent, **then** it is refused.
- **Given** a Pending upload, **when** an admin rejects it with no reason, **then** it is refused with an error.
- **Given** a Pending upload, **when** an admin rejects it with "Tax number missing", **then** the status is Rejected and the service provider sees the reason.
- **Given** an Approved or Not uploaded invoice, **when** an admin tries to review it, **then** it is refused.
- **Given** uploads from 1 and 3 December, **when** an admin opens the queue, **then** the 1 December upload is first.

## Open Questions

1. **What the provider's invoice is for.** Is it the provider's tax invoice to Petrolife for the month's fuel value (the amount shown in rule 7)? What happens after approval, for example does it release a settlement?
2. **Notifications.** Nobody is told when an invoice is uploaded, approved or rejected. Should the admin be told of a new upload, and the service provider of the decision?
3. **Formats.** Only images are accepted. Should PDF be accepted?
4. **Sub-users aren't allowed yet.** Today only the main account can upload. Rule 2 is the target, from the permission catalog.
