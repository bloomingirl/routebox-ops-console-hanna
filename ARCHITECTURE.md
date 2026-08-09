# Architecture

## Overview

routebox-ops-console is a Rails 6 monolith that serves as the internal control plane for the RouteBox platform. Unlike the other RouteBox services, it is a traditional server-rendered web application built for human operators rather than machine-to-machine traffic, and it was the first service in the platform, which shapes several of its architectural assumptions.

## Internal Design

The application follows standard Rails MVC conventions: controllers handle account management, billing, shipment operations, and support tooling; models map to the shared Postgres schema; and background work is offloaded to Sidekiq-backed jobs. Authentication for internal-to-internal calls (to shipments-api) uses a shared token rather than full OAuth, reflecting its origins as a single-team internal tool.

## Fit Within the Platform

Ops-console is the only service in the platform designed for direct human interaction. It reads and writes against the same shared Postgres database that shipments-api, tracking-events, and route-optimizer also touch, and it was historically the sole writer to that database. As the platform grew, other services began writing to the same schema, but ops-console's code still carries assumptions from the era when it was the only writer.

## Deployment Architecture

Deploys go through Jenkins (routebox-jenkins shared library): build a Docker image, push to ECR, deploy to ECS, then run any pending Rails-native migrations. The service runs alongside Redis (for Sidekiq) and connects to the shared Postgres instance provisioned by routebox-infra-tf-hanna.

## Observability

Health is monitored through ECS service metrics and Sidekiq queue depth/latency, plus job-level success/failure logging for BillingReconciliationJob, WarehouseSyncJob, and TenantUsageRollupJob. Because Sidekiq runs on a single node, queue depth is a particularly important early warning signal.

## Security Considerations

Secrets (database URL, Redis URL, secret key base, internal API token) are pulled from AWS Secrets Manager rather than committed to the repository. The impersonation feature, which lets support staff act on behalf of a customer, has known gaps in how consistently it's enforced across controllers — this is tracked as an open item rather than hidden.

## Future Improvements

- Complete the migration of schema changes from Rails-native migrations to Flyway (routebox-db-migrations)
- Replace the unmaintained `strong_migrations` gem pin
- Move Sidekiq to a multi-node deployment to remove the single point of failure
- Audit and standardize impersonation enforcement across all controllers
- Reduce test suite boot time (Spring/Bootsnap tuning)
