# TRD Index

These are technical decisions **already taken** and in use across the Petrolife backend services. PRDs (business rules) are in [../prd](../prd/index.md). Tasks are in [../Engineering/tasks](../Engineering/tasks/README.md).

IDs use the **D** prefix (D001, D002, …: "decision"). **P** = PRD, **T** = task, so a T-number always means a task.

| ID | Name | Status |
|------|------------------------------------------|----------|
| [D001](D001-postgresql.md) | PostgreSQL as the database | Accepted |
| [D002](D002-nestjs.md) | NestJS as the backend framework | Accepted |
| [D003](D003-class-validator.md) | class-validator for input validation | Accepted |
| [D004](D004-typeorm.md) | TypeORM as the ORM | Accepted |
| [D005](D005-nestjs-i18n.md) | nestjs-i18n for language support | Accepted |

> **Note on "Why":** these decisions came before any written record. Each "Why" section is reconstructed from how the project uses the technology. Correct it if the original reasons were different.
