# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added

- Standardized documentation: README rewritten to the platform documentation standard, including a RouteBox Platform cross-reference section and six platform-context sections (role, infrastructure interaction, service communication, deployment, monitoring, and overall architecture fit)
- ARCHITECTURE.md describing internal design, deployment architecture, observability, and security considerations
- ROADMAP.md outlining current state, in-progress work, and planned improvements
- CONTRIBUTING.md with contribution workflow and code standards
- MIT LICENSE
- docs/DEPLOYMENT.md, docs/STATE_MANAGEMENT.md, and docs/TROUBLESHOOTING.md
- diagrams/ and screenshots/ directories for future visual documentation

## [0.1.0] - Initial Service

### Added

- Initial Rails 6 admin console: account management, billing, shipment ops view, and customer-support tooling
- Sidekiq-backed background jobs: BillingReconciliationJob, WarehouseSyncJob, TenantUsageRollupJob
- Docker Compose setup for local development
- Jenkins pipeline for build, ECR push, and ECS deployment
