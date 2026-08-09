# Contributing

Thanks for your interest in improving routebox-ops-console.

## Workflow

1. Fork or branch from `main`.
2. Make your changes, keeping commits focused and descriptive.
3. Open a pull request describing what changed and why.
4. Address review feedback before merging.

## Code Standards

- Follow standard Rails conventions and existing patterns in `app/`.
- New schema changes should go through the Flyway migration repository (routebox-db-migrations), not `db/migrate/`, per the ongoing migration effort described in the README.
- Keep controllers thin; push business logic into models or service objects where practical.
- Document any new background jobs (purpose, schedule, dependencies) in the README's Background Jobs section.

## Tests

Run the test suite locally before opening a pull request:

```
bundle exec rails test
```

The suite is currently slow (~6 minutes), largely due to Rails boot time; this is a known issue tracked in docs/TROUBLESHOOTING.md.

## Reporting Issues

Please include reproduction steps, expected vs. actual behavior, and relevant logs. For issues related to impersonation, migrations, or Sidekiq job failures, please reference the relevant section in docs/TROUBLESHOOTING.md if applicable.
