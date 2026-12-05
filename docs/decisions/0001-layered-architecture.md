# 0001 — Layered (hexagonal) architecture

**Status:** accepted

## Context

The reconciliation rules are the most valuable and most tested part of the system. They must not
change when the storage, the file format or the transport (HTTP, message queue) changes.

## Decision

Split the solution into four projects:

- **Domain** — entities and reconciliation rules. References nothing.
- **Application** — use cases. Defines the interfaces it needs (ports).
- **Infrastructure** — implements those interfaces (SQL Server, CSV, bulk copy).
- **Api** — HTTP entry point and dependency injection wiring.

## Alternatives considered

- **Single project with folders.** Simpler, but nothing stops the rules from depending on
  EF Core or ASP.NET types.
- **Vertical slices.** A good fit for many small features; this project has one core algorithm
  and a few endpoints, so layers keep the engine isolated more clearly.

## When I would not use it

For a small CRUD service with little business logic, four projects add ceremony without benefit.
A single project is usually enough there.
