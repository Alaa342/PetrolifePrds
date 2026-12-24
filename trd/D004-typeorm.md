# D004 — TypeORM as the ORM

**Status:** Accepted

## Decision

Every service with a database uses **TypeORM** through `@nestjs/typeorm` to talk to PostgreSQL ([D001](D001-postgresql.md)):

- Tables are defined as decorated entity classes, usually in `src/database/schema/`.
- Schema changes are applied **only through migrations**. `synchronize: false` is set in every service.
- **All migrations live in `backend_auth`** (`src/migrations/`, data source `src/data-source.ts`). They are generated from Auth's master entity set in `src/DataBase_Schema/`. Other services hold only mirror entities. See [Architecture §4](../Engineering/architecture.md).

## Why

- Decorator-based entity classes match NestJS's style ([D002](D002-nestjs.md)), and `@nestjs/typeorm` provides injection of the data source and repositories.
- It supports transactions, relations, and the Postgres types the schema uses.
- It has built-in migration tooling (`migration:generate`, `run`, `revert`, `show`), so schema changes are versioned with the code.

## Consequences

- **No auto-sync.** Any entity change needs a migration, generated and run **in Auth only** (`npm run migration:generate`, then `npm run migration:run`). After that, every mirror entity of that table in other services must be updated by hand.
- **Mirror entities can drift** from Auth's master entities, because nothing checks that they match. Other services also still carry leftover `data-source.ts` files and `migration:*` scripts, which break the Auth-only rule and shouldn't be used.
- **IDs are ULIDs** (`varchar(26)`) generated in an `@BeforeInsert()` hook, not by the database. Hooks run only on `save()`. `insert()` and query-builder inserts skip them, so with those the ID must be set by hand.
- **Soft delete is inconsistent.** Some entities use `@DeleteDateColumn`, which TypeORM filters automatically. Others, such as `Package`, use a plain `deletedAt` column that code must set and filter manually (`deletedAt: IsNull()`).
- **Mirror entities:** some services declare entities for tables another service owns, such as `Package`, `AppService` and `Classification`. Changes to the owner's table must be reflected in every mirror.
- **Versions drift:** `backend_auth` is on TypeORM `0.3.x` while the other services are on `1.x`. APIs and behavior can differ, so a fix that works in one service may not carry over.
