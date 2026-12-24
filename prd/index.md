# PRD Index

All PRDs for the Petrolife project. They cover **business rules only**: technical decisions are in [../trd](../trd/index.md).

PRDs are grouped by **area** (e.g. `ServiceProvider/`), then by **feature**, each in its own folder. IDs (`P001`, `P002`, …) are numbered across the whole project, not per feature.

> PRDs for existing parts of the product are being added. Until a feature has a PRD here, treat its current behavior as undocumented.

**Statuses**

- **Draft (from current code)**: written from what the product does today, read from the code. **Not confirmed by the product owner yet.** Where the code looks wrong, inconsistent or unclear, the PRD asks under Open Questions instead of guessing. Once the product owner answers, the PRD becomes *Ready for review*.
- **Ready for review**: the rules were given or confirmed by the product owner.

---

## Service Provider

### Job Roles and Permissions

Folder: [ServiceProvider/JobRolesAndPermissions/](ServiceProvider/JobRolesAndPermissions/)

| ID | Name | Status |
|------|-----------------------------------------------|--------|
| [P001](ServiceProvider/JobRolesAndPermissions/P001-create-edit-job-role.md) | Create, Edit and Delete Job Role | Ready for review |
| [P002](ServiceProvider/JobRolesAndPermissions/P002-permission-structure.md) | Permission Structure and Catalog | Ready for review |
| [P003](ServiceProvider/JobRolesAndPermissions/P003-select-main-permission.md) | Selecting Permissions (Main, Sub, Select All) | Ready for review |
| [P004](ServiceProvider/JobRolesAndPermissions/P004-view-permission-dependency.md) | View Is Required for Other Permissions | Ready for review |
| [P005](ServiceProvider/JobRolesAndPermissions/P005-access-by-job-role.md) | Access Based on Job Role | Ready for review |
| [P006](ServiceProvider/JobRolesAndPermissions/P006-assign-job-roles-to-users.md) | Assign Job Roles to Users | Ready for review |

### Stations

Folder: [ServiceProvider/Stations/](ServiceProvider/Stations/)

| ID | Name | Status |
|------|-----------------------------------------------|--------|
| [P007](ServiceProvider/Stations/P007-create-edit-station.md) | Create and Edit Station | Draft (from current code) |
| [P008](ServiceProvider/Stations/P008-station-services-and-prices.md) | Station Services and Prices (Classifications) | Draft (from current code) |
| [P009](ServiceProvider/Stations/P009-station-working-hours.md) | Station Working Hours | Draft (from current code) |
| [P010](ServiceProvider/Stations/P010-pause-resume-station.md) | Pause and Resume Station | Draft (from current code) |
| [P011](ServiceProvider/Stations/P011-delete-station-archive-log.md) | Delete Station and Archive Log | Draft (from current code) |
| [P012](ServiceProvider/Stations/P012-station-list-and-details.md) | Station List and Details | Draft (from current code) |

### Workers

Folder: [ServiceProvider/Workers/](ServiceProvider/Workers/)

| ID | Name | Status |
|------|-----------------------------------------------|--------|
| [P013](ServiceProvider/Workers/P013-add-edit-delete-worker.md) | Add, Edit and Delete Worker | Draft (from current code) |
| [P014](ServiceProvider/Workers/P014-worker-status-password-sign-in.md) | Worker Status, Password and Sign-in | Draft (from current code) |
| [P015](ServiceProvider/Workers/P015-assign-workers-to-stations.md) | Assign Workers to Stations | Draft (from current code) |
| [P016](ServiceProvider/Workers/P016-worker-list.md) | Worker List and Details | Draft (from current code) |

### Invoices

Folder: [ServiceProvider/Invoices/](ServiceProvider/Invoices/)

| ID | Name | Status |
|------|-----------------------------------------------|--------|
| [P023](ServiceProvider/Invoices/P023-provider-monthly-invoice.md) | Monthly Invoice (Petrolife Commission) | Draft (from current code) |
| [P024](ServiceProvider/Invoices/P024-upload-invoice-and-review.md) | Uploading Its Invoice and Petrolife's Review | Draft (from current code) |

**Glossary**

- **Main account**: the service provider's owner account. It always has full access and is the only account that creates, edits and deletes job roles, and assigns them to users.
- **Job role**: a named set of permissions, such as "Accountant" (محاسب). Permissions are never given to a user directly; a user gets them only through the job roles assigned to them.
- **Main permission**: a page, such as Stations (المحطات) or Wallet (المحفظة). A user can open it if their roles include at least one of its sub-permissions. In the role form, ticking it selects all of its sub-permissions; that's a front-end shortcut, and only sub-permissions are saved.
- **Sub-permission**: one specific thing inside a main permission. It is one of three kinds:
  - **View** (الاطلاع / إطلاع): see the screen's data
  - **Section**: a part of the screen that can be shown or hidden, such as a dashboard widget, a Wallet tab or a report
  - **Action**: something the user can do, such as Add, Edit, Delete, Archive, Download or Buy products
- **Sub-user**: a user of a service provider account other than the main account (P006). Permissions come from job roles; branches (stations) limit where.
- **Station** (محطة): a branch of a service provider. P005 and P006 say *branch*; it is the same thing.
- **Service / main classification / sub-classification**: Petrolife's catalog, for example Fuel → Petrol → Petrol 95. A station offers one service, one main classification and some of its sub-classifications (P008).
- **Package** (باقة): a station's price for one sub-classification.
- **Worker** (عامل): a person at a station who serves orders in the worker app. Not a sub-user; has no job roles (P013).
- **Paused station**: a station temporarily stopped by the service provider (P010). It gets no orders and gives sub-users nothing.

**Source**

- Figma: the "Edit Job Role" screen (تعديل الدور الوظيفي) under Users (المستخدمون).
- Job roles and permissions (P001–P006): product owner Q&A, 2026-12-07. It closed every open question and changed some rules from the first draft.
- Stations, workers and invoices (P007–P016, P023–P024): the current product, read from the code on 2026-12-16. Not yet confirmed.

**Not covered yet:** the service provider's Wallet and settlements, Dashboard widgets, Reports, Shop and Customer support, and the provider's own sign-up, profile and Petrolife approval.

---

## Orders

Orders involve drivers, customers, companies, workers and service providers, so they are an area of their own.

Folder: [Orders/](Orders/)

| ID | Name | Status |
|------|-----------------------------------------------|--------|
| [P017](Orders/P017-find-a-station.md) | Finding a Station | Draft (from current code) |
| [P018](Orders/P018-place-an-order.md) | Placing an Order | Draft (from current code) |
| [P019](Orders/P019-serve-an-order.md) | Serving an Order at the Station | Draft (from current code) |
| [P020](Orders/P020-cancel-and-expire-orders.md) | Cancelling and Expiring Orders | Draft (from current code) |
| [P021](Orders/P021-order-price-and-commission.md) | Order Price and Petrolife Commission | Draft (from current code) |
| [P022](Orders/P022-provider-orders-list.md) | Service Provider's Orders (Operations Log) | Draft (from current code) |

The service provider's monthly invoice for Petrolife's commission is in [P023](ServiceProvider/Invoices/P023-provider-monthly-invoice.md) and [P024](ServiceProvider/Invoices/P024-upload-invoice-and-review.md).

**Glossary**

- **Driver** (سائق): a company driver (the company pays) or a private driver linked to a customer (the customer pays).
- **Customer** (فرد): an individual who orders for themselves and pays from their own wallet.
- **Payer**: whoever's wallet pays the order: a company branch, a company or a customer (P018 rule 2).
- **On hold** (محجوز): money taken out of the available balance when an order is placed, and paid or released when it is completed, cancelled or expired.
- **Net price**: what the service provider receives, the total price minus Petrolife's commission (P021).

**Source**

- The current product, read from the code on 2026-12-16. Not yet confirmed.
- **Not covered yet:** company and customer order lists, single-order invoices, company and customer monthly invoices, car fuel policies, and worker statistics.
