# Roadmap

## Current State (Sprint 6)

routebox-ops-console provides the internal admin UI for account management, billing, shipment intervention, and customer support. This sprint brought its documentation up to the platform-wide standard: a RouteBox Platform cross-reference, full architecture and operational docs, and transparent documentation of known issues rather than sanitizing them away.

## In Progress

- Migrating schema changes from Rails-native migrations to the standalone Flyway repository (routebox-db-migrations)
- Coordinating the Rails-to-Ruby-3.x upgrade with the Flyway migration work, since both are currently blocked on the same ownership gap

## Planned

- Replace the unmaintained `strong_migrations` gem pin with a maintained alternative
- Move Sidekiq to a multi-node deployment
- Audit and standardize impersonation enforcement across all controllers
- Reduce test suite boot time (Spring/Bootsnap tuning)

## Longer Term

- Retire the Rails-native `db/migrate` path entirely once Flyway migration is complete
- Contribute this service's operational context (data ownership history, impersonation model) to the future routebox-platform documentation repository
- Revisit whether ops-console should be split into smaller, more focused internal tools as the platform grows
