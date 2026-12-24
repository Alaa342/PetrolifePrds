# Architecture

Petrolife's backend is a **distributed monolith**. It is split into separately deployed NestJS services, each in its own git repo, but they all share **one database schema** and are developed as one system.

Technical decisions behind it are in [../trd](../trd/index.md), and business rules are in [../prd](../prd/index.md).

---

## 1. Services

There is **1 API gateway** and **6 microservices**.

| Service | Repo folder | Role | Talks | Default address | Env var |
|---|---|---|---|---|---|
| **API Gateway** (bf_connection) | `backend_bf_connection` | The only public entry point. HTTP + Swagger. | HTTP in, gRPC out | `:3000` | `PORT` |
| **Auth** | `backend_auth` | Authentication (JWT, Firebase Admin). **Owns all database migrations.** | gRPC | `:50051` | `AUTH_GRPC_URL` |
| **User** | `backend_user` | Company, driver, person, service-provider and worker profiles | gRPC | `:50052` | `USER_GRPC_URL` |
| **Dashboard** | `backend_dashboard` | Dashboard, reporting, Excel export | gRPC | `:50053` | `DASHBOARD_GRPC_URL` |
| **Service Provider** | `backend_service_provider` | Service-provider packages | gRPC | `:50054` | `SERVICE_PROVIDER_GRPC_URL` (the gateway uses `SP_GRPC_URL`) |
| **Administration** | `backend_administration` | App services, classifications, actions, permissions, Petrolife bank | gRPC | `:50055` | `ADMINISTRATION_GRPC_URL` |
| **Payments** | `backend_payments` | Wallet, orders, scheduled jobs | gRPC | `:50056` | `PAYMENTS_GRPC_URL` |

Every service is its own repo with its own `package.json`, Dockerfile and `docker-compose-dev.yml`, and is built and deployed on its own.

---

## 2. Request Flow

```
            HTTP (REST + JSON)
Client ───────────────────────────►  API Gateway (bf_connection)
                                       1. Accept-Language check
                                       2. Auth: JWT + role check (@Auth) + ownership checks
                                       3. Validate DTO (class-validator)
                                       4. Build gRPC Metadata (language)
                                              │
                                              │ gRPC (protobuf)
                                              ▼
                                     Microservice controller  (@GrpcMethod)
                                       5. Validate DTO again (GrpcValidationPipe)
                                              │
                                              ▼
                                     Microservice service  (business logic)
                                              │
                                              │ TypeORM
                                              ▼
                                     Shared PostgreSQL schema
```

1. The **client calls only the gateway**. No microservice is reachable from outside.
2. The **gateway** authenticates the user, checks their role and ownership, validates the request, and forwards it over gRPC. It has **no database and no business logic**: it validates and proxies.
3. The **microservice controller** receives the gRPC call, validates the payload again, and hands it to its **service**.
4. The **service** runs the business logic and reads or writes the shared database.
5. The response returns the same way. Errors are thrown as normal Nest exceptions; the microservice's `GrpcExceptionFilter` maps them to gRPC status codes, and the gateway turns those back into HTTP errors.

---

## 3. Communication Rules

- **gRPC is the only channel between the gateway and the microservices.**
- **Only the gateway calls microservices.** Microservices **never call each other**. When a microservice needs data from another area, it reads it from the **shared database** instead.
- Each microservice owns its `.proto` files. The gateway keeps a **mirrored copy** under `src/Proto/<Service>/`, so any change to an RPC or field must be copied to the gateway by hand.
- The language travels with each call in gRPC `Metadata` (`accept-language`). See [TRD D005](../trd/D005-nestjs-i18n.md).

---

## 4. Shared Database and Migrations

- **One PostgreSQL schema** is shared by every microservice (`petrolife_db` in dev). The gateway doesn't touch it.
- **Every migration for the whole project lives in Auth** (`backend_auth/src/migrations/`). Migrations run only from Auth.
- **Auth holds the master entity set** in `backend_auth/src/DataBase_Schema/`, with about 45 entities covering every area. Migrations are generated from these.
- **Other services declare mirror entities** for only the tables they use (e.g. `Package` exists in both Service Provider and Dashboard). They run with `synchronize: false` and **never create or run migrations**.

**Changing the schema:**

1. Change the entity in **Auth** (`src/DataBase_Schema/`).
2. Generate and run the migration **in Auth** (`npm run migration:generate`, then `npm run migration:run`).
3. Update the **mirror entity** in every service that uses that table.

---

## 5. Security Boundary

- **Only the gateway does authentication and authorization:** JWT, roles and ownership.
- **Microservices trust the gateway completely** and don't re-check the user.
- This is safe only because **microservices are never exposed**. In Docker, every service joins the shared `petrolife_dev` network, and only the gateway publishes a port to the host.

---

## 6. Known Violations (to clean up)

These exist in the code today but break the rules above:

| Where | Problem |
|---|---|
| `backend_service_provider/src/database/migrations/1784040000000-MoveCatalogToAdmin.ts` | A migration outside Auth. It also **drops** the `AppService`, `Classification` and `Unit` tables from the shared schema, which other services still use. **Do not run it.** |
| `migration:*` scripts and `data-source.ts` in every service except Auth | Migration tooling outside Auth, which invites more stray migrations. |
| `backend_service_provider/src/modules/admin-client/` | A gRPC client from Service Provider to Administration, i.e. microservice → microservice. It isn't imported anywhere today. |
| Gateway `SP_GRPC_URL` vs Service Provider `SERVICE_PROVIDER_GRPC_URL` | Two env var names for the same address. |
