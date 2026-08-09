# Deployment

## Pipeline

Deploys run through Jenkins using the routebox-jenkins shared library:

1. Build a Docker image from the Dockerfile.
2. Push the image to ECR.
3. Deploy the new image to ECS.
4. Run `bundle exec rails db:migrate` to apply any pending Rails-native migrations.

## Environment Variables

Set via Secrets Manager and injected at deploy time:

- `DATABASE_URL`
- `REDIS_URL`
- `SECRET_KEY_BASE`
- `ROUTEBOX_INTERNAL_API_TOKEN`

## Migration Coordination Risk

Because schema changes can originate from either this repo's `db/migrate/` (Rails-native) or the standalone Flyway-based migration repository (routebox-db-migrations), the post-deploy migration step can race with Flyway migrations applied separately. There has been at least one production incident caused by ordering ambiguity between the two. Until the migration to Flyway-only is complete, coordinate schema changes across both systems manually when in doubt.

## Rollback

Roll back by redeploying the previous ECS task definition/image via Jenkins. Note that rolling back application code does not automatically roll back any Rails-native migrations that already ran; migration rollbacks must be handled explicitly and coordinated with anyone who may have relied on the new schema.

## Local Deployment (Development)

```
docker compose up
```

Brings up Postgres, Redis, and the Rails app on `localhost:3001`. Create a tenant via `bundle exec rake routebox:dev_seed_tenant` if you hit 500s on seeded data.
