# T015 — Download the sub-users list

**Status:** Draft
**Implements:** P002 (Users → Download)
**Depends on:** T014
**Owning service:** see Open Question 1

## What

An endpoint that downloads the service provider's sub-users as a file. In this task only the **main account** can call it; letting a sub-user with Users → Download call it is T017 (user, 2026-12-08).

## Why

- P002 lists Download under Users, and P006 rule 8 keeps it as listed.

## How

### Database

No change.

### Gateway (backend_bf_connection)

- **Route:** `GET /api/v1/dashboard/service-provider-user/download`
- **Access:** `@Auth({ Role: [ServiceProvider] })`; the gateway adds `serviceProviderId = currentUser.id`. (T017 later adds the sub-user type, `@SpPermission('users.download')` and `@ServiceProviderId()`.)
- Proto, response and Swagger per Open Questions 1–2.

### Microservice

Per Open Question 1: one RPC that loads the provider's users where `deletedAt IS NULL` and returns the file.

### i18n keys

Per Open Question 2 (column headers, if the file is translated).

## Open Questions

1. **Format and owner.** Which file format (Excel, like the existing exports that `backend_dashboard` builds with `exceljs`, or CSV), and should Dashboard or Service Provider build it? Blocks: the owning service, the RPC and the response.
2. **Columns.** Which columns does the file have (name, phone, email, job roles, created date…) and in which language are the headers? Blocks: the file content.
