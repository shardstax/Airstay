# Deploy AirStay on Contabo

Use Ubuntu with Docker Engine and the Compose plugin. Deploy `chore/prod-deploy-data`.
This deployment runs AirStay, PostgreSQL, Redis, Kafka, and the refund worker on one VPS.
The notification service uses local Mailpit for demo email. It does not deliver to public inboxes.

## Bring up the site

1. Point the AirStay hostname at the VPS. The independent Caddy project in `/opt/infrastructure/caddy` owns ports 80 and 443 and manages TLS. Its external Docker network `proxy` must already exist.
2. From the deployment branch, copy `deploy/contabo/env.example` to the repository root as `.env`. Restrict file permissions to the deploy user. Set the hostname, a new database password, a fresh JWT signing secret of at least 32 bytes, and a restricted OpenAI project key.
3. Deploy with both Compose files. Only the frontend joins `proxy`, using the alias `airstay-frontend`. Caddy connects to `airstay-frontend:80`. All application services retain their private network.

```bash
docker compose -f docker-compose.yml -f docker-compose.contabo.yml config --quiet
docker compose -f docker-compose.yml -f docker-compose.contabo.yml up -d --build --wait
```

With `DEMO_SEED_ON_STARTUP=true`, the API adds demo inventory and photos after Flyway runs on the fresh database. Restarts keep the same data.
For a real catalog or an existing database that has never been seeded, set `DEMO_SEED_ON_STARTUP=false`.
For hostname changes, coordinate DNS, the application variable `AIRSTAY_HOST`, and the independent proxy configuration in `hosts.env` and `Caddyfile`. Follow the infrastructure runbook to apply proxy changes. Application deployments must leave `/opt/infrastructure/caddy` and its certificate volumes alone.

## Verify the demo

- Check `/healthz` and `/api/v1/actuator/health/readiness` over public HTTPS.
- Search Pune, verify a seeded hotel photo, and test the AI assistant. Redis enforces the shared AI usage quota.
- For test checkout, configure Stripe test credentials and register the public `/api/v1/webhook/payment` endpoint for the checkout events listed in the [Railway runbook](railway.md#service-variables). Add the endpoint's signing secret to `.env` and rerun `docker compose -f docker-compose.yml -f docker-compose.contabo.yml up -d app` to apply it.
- Before storing any data you want to keep, configure and test an off-VPS PostgreSQL backup.
