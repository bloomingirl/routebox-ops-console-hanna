# State Management

## Shared Database Ownership

routebox-ops-console was historically the only writer to the shared Postgres database. As shipments-api, tracking-events, and (read-only) route-optimizer came online, that stopped being strictly true, but the historical assumption is still baked into parts of the codebase. Some controllers assume "if this row exists, ops-console wrote it" — that assumption is sometimes wrong, and it is one of the most important things to understand before making changes to this service's data-access code.

## Schema Change Ownership

Database migrations are split between this repo's `db/migrate/` (Rails-native) and a dedicated Flyway-based migration repository (routebox-db-migrations). The migration of all schema changes to the standalone Flyway repo is incomplete. The team's rule going forward is to use Flyway for new schema changes, but in practice `db/migrate/` still occasionally receives new migrations.

## Migration Safety

This app uses a third-party migration safety gem (`strong_migrations`) pinned to an old, effectively unmaintained version. The pin has known issues with newer Postgres versions that have not yet been encountered in practice. Upgrading it is tied up with the broader Rails-to-Flyway migration story.

## Background Job State

Sidekiq jobs read and write against the same shared database:

- `BillingReconciliationJob` reconciles tracking-events-derived shipment events against billing records.
- `WarehouseSyncJob` reads from shipments-api's internal export endpoint and writes to the external data warehouse.
- `TenantUsageRollupJob` aggregates usage data hourly.

Because Sidekiq runs on a single node, in-flight job state can back up if the node goes down; there is no distributed job coordination beyond Sidekiq's own Redis-backed queue.

## Impersonation State

The impersonation feature lets support staff act on behalf of a customer. Session state for impersonation is tracked per-request and is not consistently enforced across all controllers — some allow reads but not writes while impersonating, and this inconsistency is a known, tracked gap rather than a hidden one.
