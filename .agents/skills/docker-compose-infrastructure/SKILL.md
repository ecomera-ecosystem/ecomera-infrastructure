---
name: docker-compose-infrastructure
description: Modify or review this repository's local Docker Compose, Vault, database initialization, or observability infrastructure configuration.
---

# Infrastructure configuration workflow

1. Inspect `docker-compose.yml`, the affected Vault/SQL/environment files, and related observability documentation.
2. Identify service dependencies, network aliases, exposed ports, health checks, persistent volumes, environment variable names, and local-versus-container addresses affected by the change.
3. Keep secrets out of tracked files and preserve the `.env.example` pattern. Before changing volumes or init scripts, state any data-loss or reinitialization effect.
4. Run `docker compose config` when Docker Compose is available. Do not start, stop, reset, or remove infrastructure unless explicitly requested.
5. Report config-validation results and any runtime behavior that could not be verified. Do not infer Kubernetes support from this repository.
