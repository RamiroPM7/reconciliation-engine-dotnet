# Reconciliation Engine (.NET)

A financial reconciliation engine written in C#. It matches transactions coming from three
independent systems — **Core**, **ERP** and **Cards** — and classifies every difference.

> **Status: work in progress.** This repository is built step by step, one technology at a time.
> The roadmap below shows what is done and what comes next.

## Why this project

Reconciling transactions between systems is a real, data-heavy problem: hundreds of thousands of
rows, amounts and dates that almost match, records missing on one side, duplicates. It is a good
playground to practice backend engineering with .NET end to end.

All data in this repository is **synthetic**. Systems are named generically (Core, ERP, Cards).

## Solution structure

```
src/
  Reconciliation.Domain          Reconciliation rules. No dependencies on databases, files or queues.
  Reconciliation.Application     Use cases (commands and queries).
  Reconciliation.Infrastructure  SQL Server, file parsing, bulk loading.
  Reconciliation.Api             ASP.NET Core Web API.
tests/
  Reconciliation.UnitTests
```

Dependencies point inward: `Api → Application ← Infrastructure`, and `Application → Domain`.

## Roadmap

Each step introduces one technology and leaves the project in a working state.

| # | Step | Status |
|---|------|--------|
| 1 | .NET 10 Web API and layered architecture | 🚧 In progress |
| 2 | SQL Server + EF Core (migrations, indexes, idempotency) | ⏳ |
| 3 | Bulk loading: Bogus + CsvHelper + SqlBulkCopy | ⏳ |
| 4 | CQRS with MediatR + FluentValidation | ⏳ |
| 5 | Reconciliation engine + unit tests | ⏳ |
| 6 | Docker + docker-compose | ⏳ |
| 7 | Integration tests with Testcontainers | ⏳ |
| 8 | Messaging: RabbitMQ + MassTransit + Worker Service | ⏳ |
| 9 | Blob storage (Azurite) | ⏳ |
| 10 | CI with GitHub Actions | ⏳ |
| 11 | Performance: 100k / 500k rows benchmark | ⏳ |

Design decisions are recorded in [`docs/decisions`](docs/decisions).

## Getting started

Requirements: [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet build
dotnet test
dotnet run --project src/Reconciliation.Api
```

Health check: `GET http://localhost:5181/health`

## License

[MIT](LICENSE)
