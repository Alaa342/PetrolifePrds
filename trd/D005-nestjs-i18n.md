# D005 — nestjs-i18n for Language Support

**Status:** Accepted

## Decision

Every service uses **nestjs-i18n** (10.8.x) to return messages in the user's language:

- **Supported languages:** Arabic (`ar`) and English (`en`). **Arabic is the fallback** in every service (`fallbackLanguage: 'ar'`). Urdu is partly present (see Consequences).
- **Translations** are JSON files per language and per feature in each service's `src/i18n/<lang>/<file>.json`. Keys are used as `<file>.<KEY>`, e.g. `package.PACKAGE_NOT_FOUND`. `nest-cli.json` copies them into `dist/`.
- **Language flow:**
  1. The client sends an `Accept-Language` header to the gateway.
  2. The gateway's `acceptLanguageMiddleware` accepts only `ar`, `en` or `urd`, and anything else gets a 400.
  3. The `@GrpcMetaData()` decorator puts the language into gRPC `Metadata` as `accept-language`.
  4. Each microservice reads it with `GrpcMetadataResolver` (keys `Accept-Language` / `x-lang`).
- **What gets translated:**
  - Validation errors, through `i18nValidationMessage(...)` in DTOs (see [D003](D003-class-validator.md)).
  - Success and error messages in services, through a small `i18nCustomService.Translate({ key })` wrapper.
  - Messages that are still raw keys, which `GrpcExceptionFilter` translates as a safety net.

## Why

- The product is used mainly in Arabic, with English as a second language, so every user-facing message must exist in both.
- It integrates with NestJS ([D002](D002-nestjs.md)) and with class-validator, so validation errors are translated with no extra code.
- A resolver can read the language from gRPC metadata, so the language chosen at the gateway carries through to every microservice.

## Consequences

- **Every key must exist in every language folder** of the service that uses it. A missing key shows up as the raw key text (e.g. `package.ID_INVALID`) instead of a message. The DTO is the source of truth for which keys exist.
- **The default language is inconsistent.** When the client sends no `Accept-Language`:
  - The gateway's own errors fall back to **Arabic**.
  - `@GrpcMetaData()` forwards **`en`**, so microservice responses come back in **English**.

  One request can therefore mix both languages.
- **Urdu is incomplete and named inconsistently.**
  - The gateway accepts `urd`.
  - `backend_administration` has both `ur/` and `urd/` folders.
  - `backend_dashboard` and `backend_payments` have only `ur/`.
  - The other services have no Urdu at all.
  - Each Urdu folder holds only 1–2 files. A `urd` request therefore mostly falls back to Arabic.
- **Translation happens in the microservices,** before the message reaches the gateway. The gateway passes messages through and doesn't translate them again.
- **Translations are duplicated across services** with no shared package. Every service has its own `validation.json`, so the same message can be worded differently in different services.
- Translation files are reloaded on change only when `I18N_WATCH=true`. Otherwise, a service restart is needed to pick up edits.
