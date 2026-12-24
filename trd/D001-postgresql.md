# D001 — PostgreSQL as the Database

**Status:** Accepted

## Decision

Every backend service that stores data uses **PostgreSQL**, accessed through the `pg` driver (8.x) and TypeORM ([D004](D004-typeorm.md)). That covers administration, auth, dashboard, payments, service provider and user. The API gateway (`backend_bf_connection`) has no database.

## Why

- The data is strongly relational, for example packages → services → classifications, or orders → branches → packages. Foreign keys and joins fit it naturally.
- Wallet and order flows move money, so they need real **transactions** and exact `decimal` arithmetic.
- Postgres provides the native types the schema relies on: `timestamptz`, `enum` types and `decimal(p, s)`.

## Consequences

- **One physical database in dev.** All services set `DB_NAME=petrolife_db`, so tables are effectively shared. That's why **all migrations live in `backend_auth`** ([Architecture §4](../Engineering/architecture.md)). A migration anywhere else can break other services. For example, `backend_service_provider`'s stray `MoveCatalogToAdmin` migration drops tables that other services still use.
- **Decimals come back as strings.** `pg` returns `decimal` columns (e.g. `Package.price decimal(10,2)`) as strings, so code must convert them explicitly. Money math must not use plain JS numbers; `backend_payments` uses `decimal.js`.
- **Enum columns create Postgres enum types** (e.g. `AppService_commissiontype_enum`). Adding or renaming a value needs a migration, not just a code change.
- Timestamps use `timestamptz`, so they are stored as absolute instants and time zones are a display concern.
- Connection settings come from env vars (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`) in each service's `src/config/.env.dev`.
