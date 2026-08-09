# Troubleshooting

## Rails-Native Migrations vs. Flyway Split

Schema changes can come from either `db/migrate/` (Rails-native, run via the deploy pipeline) or the standalone Flyway-based migration repository (routebox-db-migrations). This split is incomplete and has caused at least one production incident from ordering ambiguity between the two systems. If you're debugging a schema-related issue, check both places before assuming a migration didn't run.

## Unmaintained `strong_migrations` Pin

The migration safety gem is pinned to an old, effectively unmaintained version with known issues on newer Postgres versions. If you hit a migration safety false-positive or a compatibility issue, it may be related to this pin rather than your actual migration.

## Sole-Writer Assumptions in Controllers

Some controllers still assume "if this row exists, ops-console wrote it," a holdover from when this service was the only writer to the shared database. If you see unexpected behavior around data that other RouteBox services (shipments-api, tracking-events, route-optimizer) write, check whether the controller you're looking at makes this assumption.

## Single-Node Sidekiq

Sidekiq runs on a single node. If jobs are backing up or failing to process, check whether the node is healthy before assuming a job-level bug. Multi-node Sidekiq is a planned improvement, not yet implemented.

## Slow Test Suite

The test suite takes roughly six minutes to run, largely due to Rails boot time. Spring/Bootsnap tuning has been discussed but not yet implemented. This is expected, not a sign that something is broken.

## Impersonation Gaps

An admin impersonating a user can read but not always write as them, and behavior is inconsistent across controllers. If a support workflow fails during impersonation, check whether the specific controller enforces impersonation consistently before assuming it's a new bug.

## Seed Data and Multi-Tenant Routing

Local seed data predates the introduction of multi-tenant routing, so some pages will 500 on freshly seeded data. Run `bundle exec rake routebox:dev_seed_tenant` to create a tenant before testing tenant-scoped pages locally.

## WarehouseSyncJob Failures

`WarehouseSyncJob` depends on shipments-api's `/internal/legacy-export` endpoint. If this job starts failing, check whether that endpoint is still available before assuming the issue is local to ops-console.
