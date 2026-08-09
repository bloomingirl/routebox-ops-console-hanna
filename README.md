# routebox-ops-console

## Overview

routebox-ops-console is the internal admin dashboard for the RouteBox platform. It gives customer support, billing, and operations staff a single web UI to manage tenants, investigate stuck shipments, reconcile billing, and support customers directly — without needing direct database or API access. It is built on Rails 6 and is one of the oldest services in the platform, which means it also carries some of the platform's earliest architectural assumptions.

---

## RouteBox Platform

This repository is one component of the RouteBox platform.

The platform is split across five repositories:

- **[routebox-infra-tf-hanna](https://github.com/hannamarusych/routebox-infra-tf-hanna)** — AWS infrastructure-as-code with Terraform: modular resources, environment separation, and state management.
- **[routebox-shipments-api-hanna](https://github.com/hannamarusych/routebox-shipments-api-hanna)** — customer-facing REST service that owns the shipment lifecycle (create, read, update, webhook delivery).
- **[routebox-tracking-events-hanna](https://github.com/hannamarusych/routebox-tracking-events-hanna)** — carrier webhook ingestion service that validates, deduplicates, and persists status events from UPS, FedEx, DHL, USPS, and regional carriers.
- **[routebox-route-optimizer-hanna](https://github.com/hannamarusych/routebox-route-optimizer-hanna)** — queue-driven route-calculation worker that solves multi-stop vehicle routing with Google OR-Tools as a horizontally scalable background process.
- **[routebox-ops-console-hanna](https://github.com/hannamarusych/routebox-ops-console-hanna)** — internal admin dashboard (Rails) for support, billing, and operations staff to manage tenants and investigate shipments. *(this repository)*

---

## Key Highlights

- Internal-only operator console covering account management, billing, shipment intervention, and customer-support tooling
- Background job processing via Sidekiq for nightly billing reconciliation and warehouse sync
- Documents a real architectural tradeoff: this service was originally the sole writer to the shared Postgres database, and the codebase still carries assumptions from that period
- Tracks an in-progress migration from Rails-native database migrations to a standalone Flyway-based migration repository
- Production-inspired documentation of known operational gaps, including impersonation edge cases and a single-node Sidekiq deployment

---

## Architecture

At a high level, ops-console is a Rails monolith backed by Postgres and Redis (via Sidekiq for background jobs). It calls out to shipments-api's internal endpoints for shipment operations and reads tracking-derived data for billing reconciliation. See [ARCHITECTURE.md](./ARCHITECTURE.md) for the full breakdown, including how its role has shifted as the platform grew around it.

---

## Technology Stack

- Ruby on Rails 6
- PostgreSQL (shared platform database)
- Redis + Sidekiq (background jobs)
- Docker / docker-compose (local development)
- Jenkins (routebox-jenkins shared library) for CI/CD
- Deployed to ECS via ECR

---

## Role in the Platform

routebox-ops-console is the operational control plane for RouteBox. Support and operations staff use it to manage tenants, adjust billing, and intervene on shipments that are stuck or failing — without touching the underlying services directly. It is not customer-facing.

## How It Interacts With the Infrastructure

The console runs as an ECS service provisioned by routebox-infra-tf-hanna. It connects to the shared Postgres database and to Redis for Sidekiq-backed background jobs. Secrets (database URL, secret key base, internal API tokens) are pulled from Secrets Manager at deploy time rather than committed to the repository.

## Communication With Other RouteBox Services

Ops-console calls shipments-api's internal endpoints (using `ROUTEBOX_INTERNAL_API_TOKEN`) to search and intervene on shipments, and its `WarehouseSyncJob` depends on shipments-api's `/internal/legacy-export` endpoint to push data to the warehouse. Its `BillingReconciliationJob` reconciles billing against shipment events that ultimately originate from routebox-tracking-events. It does not currently call routebox-route-optimizer directly.

## Deployment

Deploys run through the Jenkinsfile using the routebox-jenkins shared library: build, push to ECR, deploy to ECS. The pipeline also runs `bundle exec rails db:migrate` after deploy to apply any Rails-native migrations, a step documented in more detail in [docs/DEPLOYMENT.md](./docs/DEPLOYMENT.md) along with its known coordination risk with Flyway.

## Monitoring

Operational health is tracked through ECS service metrics, Sidekiq queue depth/latency (to catch the single-node backlog risk), and job-level success/failure logging for the three scheduled jobs. See [docs/TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md) for how these signals are used to diagnose the most common issues.

## Where This Fits in the Overall Architecture

Ops-console sits alongside the platform's services as the internal-facing layer: shipments-api, tracking-events, and route-optimizer handle the core shipment lifecycle, while ops-console gives humans a way to observe and intervene in that lifecycle. Its historical role as the shared database's sole writer makes it a useful lens on how the platform's data ownership model has evolved.

---

## What This App Does

- Internal-only web UI for ops staff (not exposed to customers)
- Account management — create/edit tenants, manage users, set plan tiers
- Billing — invoice generation, manual adjustments, refund flow
- Shipment ops view — search, intervene on stuck shipments, kick off retries
- Customer-support tooling — impersonation, audit trails, support tickets

## Repository Layout

```
.
├── app/
│   ├── controllers/
│   ├── models/
│   ├── views/
│   └── ...
├── config/
├── db/
│   ├── migrate/        # Rails-native migrations — see Database section
│   └── schema.rb
├── lib/
├── test/
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── Gemfile
├── Gemfile.lock
└── README.md
```

## Database

This service was historically the only writer to the shared Postgres database. As shipments-api, tracking-events, and (read-only) route-optimizer came online, that stopped being true, but the historical assumption is still baked into parts of the codebase — some controllers assume "if this row exists, ops-console wrote it," and that assumption is sometimes wrong.

### Migrations

Database migrations are split between this repo and `routebox-db-migrations` (Flyway). The migration of all schema changes to the standalone Flyway repo is incomplete.

Today, `db/migrate/` still contains active Rails migrations that ship with each ops-console deploy, running via `bundle exec rails db:migrate` in the deploy pipeline. Some are coordinated with the Flyway migrations; some are not, and there has been at least one production incident caused by ordering ambiguity between the two. The team's rule going forward is to use Flyway for new schema changes.

### The Migration Gem

This app uses a third-party migration safety gem (`strong_migrations`) pinned to an old, now effectively unmaintained version. Upgrading it requires picking a successor, which is tied up with the broader Rails-to-Flyway migration. The current pin has known issues with newer Postgres versions that have not yet been hit in practice.

## Running Locally

```
docker compose up
```

Brings up Postgres, Redis (for Sidekiq), and the Rails app on `localhost:3001`. The database is seeded with a small set of test fixtures on first run.

The seed data predates the introduction of multi-tenant routing, so some pages will 500 on the seeded data unless you first create a tenant via the seed rake task:

```
bundle exec rake routebox:dev_seed_tenant
```

## Configuration

Standard Rails configuration via environment variables:

- `DATABASE_URL` — Postgres connection (Secrets Manager → env var)
- `REDIS_URL` — for Sidekiq
- `SECRET_KEY_BASE` — pulled from Secrets Manager
- `ROUTEBOX_INTERNAL_API_TOKEN` — for calls to shipments-api's internal endpoints

## Background Jobs

Sidekiq-backed jobs of note:

- `BillingReconciliationJob` — runs nightly, reconciles tracking-events-derived shipment events against billing
- `WarehouseSyncJob` — runs nightly, calls shipments-api's `/internal/legacy-export` endpoint and pushes to the data warehouse
- `TenantUsageRollupJob` — runs hourly

`WarehouseSyncJob` is the consumer of the internal export endpoint documented in routebox-shipments-api's README — removing that endpoint would break this job.

## Known Issues

- Rails-native migrations vs. Flyway split (see Database section)
- Unmaintained `strong_migrations` pin (see Database section)
- Some controllers assume sole-writer status on the shared database
- Sidekiq runs on a single node; if it dies, jobs back up. Multi-node Sidekiq is a planned improvement.
- Test suite is slow (~6 minutes), largely due to Rails boot time
- Impersonation has gaps — an admin impersonating a user can read but not always write as them, and behavior is inconsistent across controllers
