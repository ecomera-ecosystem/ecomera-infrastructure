# Ecomera Infrastructure

## Project context

This repository defines a local infrastructure environment using Docker Compose. The Compose file declares Vault, PostgreSQL, Redis, MongoDB, MailHog, ZooKeeper/Kafka, Kafka UI, SonarQube with its database, and Zipkin. Vault configuration and initialization are under `vault/`; database initialization is `init-databases.sql`; existing observability notes are under `docs/observability`.

These files define containers and configuration; they do not prove that the stack is running or healthy. This repository currently contains no Kubernetes manifests or Helm chart in the inspected tree.

## Engineering conventions

- Treat Compose YAML, Vault HCL/scripts, and SQL initialization as operational configuration. Preserve service names, networks, ports, volumes, health checks, startup dependencies, and environment-variable contracts unless the task explicitly changes them.
- Never commit live Vault tokens, database credentials, generated credential files, or host-specific paths. Keep sample values clearly non-production and use the existing `.env.example` pattern.
- Review persistence and data-loss effects before changing volumes or initialization. Avoid destructive volume operations unless explicitly requested.
- Keep changes focused on infrastructure that is represented in this repository; do not claim Kubernetes or production deployment behavior without manifests/evidence.

## Verification and workflow

- Inspect Compose, Vault config/init scripts, SQL, docs, and environment examples before editing. Validate configuration with `docker compose config` when Docker Compose is available; do not start or reset containers unless the task requests it.
- Review service dependency ordering and health checks, and report unavailable Docker tooling or external runtime checks.
- There is no application build or test suite in this repository. Do not invent one.
- Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- The requested infrastructure behavior is represented in valid configuration and preserves required integration contracts.
- Configuration validation is run where available and its actual result is reported; secrets and destructive data effects are checked.
- No unrequested services, automation, Kubernetes manifests, or unrelated changes are introduced.
