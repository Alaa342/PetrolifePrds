# D003 — class-validator for Input Validation

**Status:** Accepted

## Decision

All incoming data is validated with **class-validator** (0.15.x) decorators on **DTO classes**, together with **class-transformer** (0.5.x). Validation runs through `nestjs-i18n`'s `I18nValidationPipe` (wrapped as `GrpcValidationPipe` in the microservices), and every error message is an **i18n key** produced with `i18nValidationMessage('<file>.<KEY>')`.

## Why

- The rules are declarative and sit on the DTO itself, so validation and the data shape stay in one place.
- It plugs directly into Nest's validation pipe and into `nestjs-i18n`, which returns errors in Arabic or English depending on the request language.
- In the gateway, the same DTO class can also carry `@ApiProperty`, so validation and Swagger docs come from one source.

## Consequences

- **DTOs must be classes, never interfaces.** Interfaces don't exist at runtime, so whitelist mode strips every property.
- **Whitelist mode is on.** Unknown fields are stripped, and in `backend_service_provider` they are rejected outright (`forbidNonWhitelisted: true`).
- **Every message key must exist** in both `src/i18n/ar/*.json` and `src/i18n/en/*.json`. The DTO is the source of truth for which keys exist.
- **Optional fields use `@IsOptional()` only, with no empty-string transform.** The proto declares them `optional` (see [D002](D002-nestjs.md)), so a field that isn't sent arrives as `undefined` in both the gateway and the microservice. A client that sends `""` for an optional field fails validation: clients omit fields they don't send. Existing `@Transform(emptyToNull / emptyToUndefined)` usages are the old pattern and are removed when their feature is refactored.
- **Validation happens twice:** once in the gateway over HTTP, and again in the microservice over gRPC. Both DTOs must agree, or a request that passes one fails the other.
- **Shared patterns:**
  - IDs are checked as ULIDs (`@Length(26, 26)` + `ULID_PATTERN`).
  - Free text uses `ALPHANUMERIC_WITH_SPACES_PATTERN`, which also rejects common SQL and XSS characters.
  - `stopAtFirstError: true` returns one error per field.
