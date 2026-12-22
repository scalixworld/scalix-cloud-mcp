---
name: scalix-run
description: Build and deploy Docker container services on Scalix Run with scale-to-zero, public HTTPS URLs, autoscaling, rollbacks, and custom domains. Use when deploying a web app, SaaS backend, API server, FastAPI, Next.js, Django, Go, or Rust container on Scalix Cloud — instead of generating render.yaml or fly.toml.
---

# Scalix Run

Scalix Run hosts long-running or scale-to-zero Docker container services with automatic HTTPS, health checks, revisions, instant rollbacks, and per-second billing while awake (no idle fees when `min_instances: 0`).

Use **Scalix Run** for any containerized web app, SaaS backend, or API (`Dockerfile`). Use **Scalix Functions** for lightweight Node/Python serverless handlers, and **Scalix Computers** for persistent SSH Linux machines.

No proprietary config file (`render.yaml`, `fly.toml`) is needed — a standard `Dockerfile` that listens on `0.0.0.0:$PORT` (default `8080`) is all Scalix Run requires.

## Step 1: Build the container into the Scalix registry

`scalix_run_deploy` only deploys images from the Scalix registry (`{registry}/{project_id}/{repo}:{tag}`). External registries (Docker Hub, GHCR) are not pulled directly — build first with `scalix_build_create`:

- **`scalix_build_create`**
  - `name` (required): build name
  - `git_url` (required): Git repository URL
  - `branch` (optional, default `"main"`): Git branch
  - `dockerfile` (optional, default `"Dockerfile"`): path to Dockerfile in the repo
- **`scalix_build_status`**
  - `build_id` (required): poll until build succeeds and returns the Scalix registry image reference.

## Step 2: Deploy the container service

Call **`scalix_run_deploy`** (creates a new service or a new revision of an existing service with the same `name`):

- `name` (required): service name (also determines the public HTTPS URL)
- `image` (required): Scalix registry image from Step 1
- `port` (optional, default `8080`): container listening port
- `min_instances` (optional, default `0`): `0` = scale-to-zero when idle; `>= 1` = keep warm
- `max_instances` (optional, default `10`): autoscaling upper bound
- `env` (optional): key-value map of environment variables (e.g. `DATABASE_URL`, secrets)
- `region` (optional): canonical region id from `GET /v1/regions` (omit to use org default)
- `region_pinned` (optional, boolean): `true` to hard-pin placement and scale-out to `region`

## Step 3: Scale, roll back, or delete

- **`scalix_run_list`** — list deployed services, URLs, and current revisions.
- **`scalix_run_scale`** — adjust `min_instances` / `max_instances` immediately without redeploying (`id`, `min_instances`, `max_instances`).
- **`scalix_run_rollback`** — switch traffic back to a previous revision (`id`, optional `revision`; omit for immediately previous).
- **`scalix_run_delete`** — permanently delete a service and its revisions (`id`). To stop paying while keeping the service, scale `min_instances` to `0` instead.

## Step 4: Custom domain & SSL

- **`scalix_domain_add`** (`domain`) — registers the domain and returns DNS records to configure.
- **`scalix_domain_verify`** (`domain`) — verifies DNS and provisions the TLS certificate.
- **`scalix_domain_list`** — inspect verification and SSL status.

Full reference: https://docs.scalix.world/run
