# T028 — Open the service-provider Wallet screen to sub-users

**Status:** Draft
**Implements:** P002 (Wallet sub-permissions); P005 rules 2, 7–8, 11; P006 rules 20–22
**Depends on:** T008, T009
**Owning service:** backend_bf_connection (access); backend_payments (branch filter)

## What

Today every service-provider Wallet endpoint is `@Auth` for the **main account** only (`backend_bf_connection/src/Modules/Wallet/wallet.controller.ts`), so a sub-user is refused even with a Wallet permission. This task lets a sub-user use the Wallet screen according to their job roles:
- each service-provider Wallet endpoint states the Wallet sub-permission it needs, with `@SpPermission('wallet.…')` (T009) instead of `@Auth`
- the service provider's ID comes from `@ServiceProviderId()` (T009) instead of `currentUser.id`
- a sub-user sees only the data of their **active branches' orders** and never the company-wide balance (P006 rule 22); the main account still sees everything

Which endpoint needs which permission, and what a sub-user sees on the parts that aren't tied to orders, are open (see Open Questions), so the How below covers only what is already decided.

## Why

- P002, Wallet page (ERD §6 codes): `wallet.sales` (tab), `wallet.financial_operations_log` (tab), `wallet.transfer_request_settlements` (tab), `wallet.view` (View), `wallet.download_data` (action).
- P005 rule 2: the main account has full access. P005 rules 7–8: every action is checked, and a refused one gets the generic message. T009 built both into `@SpPermission`.
- P006 rule 20, P005 rule 11: branches say where a user acts, job roles say what.
- P006 rule 22 (user, 2026-12-13): on the Wallet a sub-user sees only the operations of their active branches' orders, and **never** the company-wide balance. The main account sees everything.
- T008: on every request a sub-user's `currentUser` carries `serviceProviderId`, `allBranches`, `branchIds` (active branches only) and `permissions`.
- Orders already carry the branch: `Orders.stationId`, indexed (`backend_auth/src/DataBase_Schema/Orders.ts:46, 228`). The service-provider orders list already filters by `stationId` (`order.controller.ts` `paginate/service-provider`, Swagger in `src/Common/swagger/Order/`).

## How

### Database

No change: checked `Orders.ts` (`stationId`, `IDX_Orders_stationId`) and ERD §3.8 / decision 26 (a user's active branches come from T008).

### Gateway (backend_bf_connection)

Today's service-provider Wallet endpoints (`wallet.controller.ts`):

| Endpoint | Today | Returns (Swagger / `backend_payments/src/wallet/services/wallet.service.ts`) |
|---|---|---|
| `GET /api/v1/wallet/statistics` | `@Auth([ServiceProvider])`, line 99 | this month's completed orders' cost and commission, plus `currentBalance` (company-wide) |
| `GET /api/v1/wallet` | `@Auth(WALLET_OWNER_ROLES)`, line 117 | total, available and on-hold balance (company-wide) |
| `GET /api/v1/wallet/settlements` | `@Auth([ServiceProvider])`, line 251 | settlement payouts Petrolife sent to the provider, plus the total ever settled |
| `POST deposit-request`, `GET deposit-requests`, `POST withdrawal-request`, `GET withdrawal-requests`, `GET bank-details`, `GET banks` | `@Auth(WALLET_OWNER_ROLES)` | the provider's deposit and withdrawal requests, Petrolife's bank accounts |

Decided parts:
- **Access:** each endpoint opened to sub-users swaps `@Auth(...)` for `@SpPermission('<key>')` (keys: Open Question 1). `WALLET_OWNER_ROLES` endpoints are shared with Company, Person and Petrolife admin, so the service-provider part needs its own route or decorator; that split follows Open Question 1.
- **Owner:** `ownerId` from `@ServiceProviderId()`, and `ownerType` always `UserTypesEnum.ServiceProvider`: today the controller sends `currentUser.UserType`, which for a sub-user would be `service_provider_user`, a type Payments doesn't own wallets for.
- **Branches:** for a sub-user, the gateway sends their `branchIds` (T008) to Payments, so order-based data is limited to those stations. A main account sends no branch filter.
- **No company-wide balance for a sub-user** (P006 rule 22): `currentBalance` in statistics and the balances of `GET /wallet` are never returned to a sub-user (how: Open Question 1).
- **Swagger:** each opened endpoint documents its permission, the 403 with the generic message, and that a sub-user sees only their branches' data and no company balance.

### Microservice (backend_payments)

- **`getOwnerStatistics`**: today it sums the provider's completed orders of the month by `serviceProviderId` only. Add a station filter: `stationId IN (:...branchIds)` when the request asks for it.
- Proto: a `repeated string stationIds` plus a flag `bool limitToStations` on the request (a `repeated` field arrives as `[]` when not sent, so "no filter" and "filter to an empty list" need the flag; see `clearBranches` in `BranchEmployee.proto`). Both copies of the proto change.
- The rest depends on Open Questions 1–3.

### i18n keys

None new: refusals use `test.NO_PERMISSION` (T009).

## Open Questions

1. **Which endpoint belongs to each Wallet permission?** No PRD maps them. Today's endpoints and the permissions:
   - `wallet.view`: the Wallet page itself. But `GET /wallet` returns only the company-wide balance, which a sub-user may never see (P006 rule 22). What does Wallet view show a sub-user?
   - `wallet.sales` (Sales tab): is it `GET /wallet/statistics` (this month's order cost and commission), the orders list (`GET /api/v1/order/paginate/service-provider`), or something else?
   - `wallet.financial_operations_log` (Financial operations log tab): no service-provider endpoint exists for it today (`GET /wallet/transactions` is Company, branch employee and admin only). Is it part of this task, and what does it list?
   - `wallet.transfer_request_settlements` (Settlements tab): is it `GET /wallet/settlements`?
   - `wallet.download_data`: no service-provider Wallet download exists today. Part of this task, and what file?
   Blocks: every `@SpPermission` key and the route split.
2. **Settlements for a sub-user.** Settlements are payouts from Petrolife to the whole provider, not tied to orders or branches. P006 rule 22 says a sub-user sees only their branches' orders' operations. Does a sub-user with the Settlements tab see **all** settlements, or **none**? Blocks: the settlements endpoint.
3. **Deposits, withdrawals and Petrolife bank details.** P002's Wallet permissions have no "deposit" or "withdraw" action. Are `deposit-request`, `withdrawal-request`, their lists, `bank-details` and `banks` **main account only**, or does one of the Wallet permissions open them? Blocks: whether those endpoints change.

## Docs updated

None yet: the answers to the questions will update P006 rule 22 and P002's Wallet section.
