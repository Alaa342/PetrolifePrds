# D002 — NestJS as the Backend Framework

**Status:** Accepted

## Decision

All 7 backend services are built with **NestJS 11** in TypeScript:

- **`backend_bf_connection`** (API gateway) is the only HTTP app. It runs on the Express platform with Swagger.
- The other 6 services are **gRPC microservices** (`@nestjs/microservices`, `Transport.GRPC`), and none of them exposes HTTP. The gateway proxies every request to them over gRPC.

## Why

- A single framework covers both the HTTP gateway and the gRPC microservices, with built-in transport support.
- Modules and dependency injection give every service the same structure.
- Cross-cutting concerns (validation, error mapping, i18n) plug in once, as global pipes and filters.
- It integrates directly with the libraries the project relies on: `@nestjs/typeorm`, `nestjs-i18n`, `@nestjs/swagger`, `@nestjs/schedule` and `@nestjs/config`.

## Consequences

- **Standard feature shape:** each feature is a `*.module.ts`, `*.controller.ts` and `*.service.ts`, with `dto/` and `entities/` (or `schema/`) folders. Folder casing differs between services: lowercase in some, PascalCase in others.
- **Global pipeline in each `main.ts`:** `GrpcValidationPipe` (whitelist + transform), `I18nValidationExceptionFilter` and `GrpcExceptionFilter`. The last one maps HTTP exceptions to gRPC status codes, so services throw normal Nest `HttpException`s.
- **Proto files are duplicated.** Each microservice owns its `.proto` files, and the gateway keeps a mirrored copy under `src/Proto/<Service>/`. Any RPC or field change must be copied to the gateway by hand.
- **The gateway calls services** with `firstValueFrom(client.method(dto, metadata))`, forwarding gRPC `Metadata` that carries the user and the language.
- **Each service is its own repo** with its own `package.json`, so dependency versions drift between services (see [D004](D004-typeorm.md)). Each service is upgraded on its own.
- The gRPC loader uses `defaults: true`, so a plain proto3 field that isn't sent arrives as `""`, `0` or `false`. Fields the client may omit are declared `optional` in the proto; then a field that isn't sent arrives as `undefined`. `repeated` fields can't be `optional` and arrive as `[]`. See [D003](D003-class-validator.md).
