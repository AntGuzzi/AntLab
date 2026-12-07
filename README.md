# AntLab

Personal homelab configuration and stack definitions for `antlab` (HP ProDesk Mini G600 running Ubuntu Server with Docker and Tailscale).

## Architecture Overview
* **Tailscale & `tailscale serve`:** Private mesh access across devices with automatic HTTPS termination on `<your-host>.<your-tailnet>.ts.net`.
* **oCIS (`ocis_server`):** Self-hosted file sync and storage (`owncloud/ocis:8.2.4`) bound to `127.0.0.1:9200:9200` and exposed over the tailnet via `tailscale serve` (`https+insecure://127.0.0.1:9200`).
* **Nginx (`nginx_proxy`):** Kept running on `proxy_net` (ports `80` and `443`) for internal container connectivity and future LAN or custom routing needs.

## Repository Layout & Hygiene
* `ocis/docker-compose.yml` — oCIS stack definition using `${TAILNET_DOMAIN}` and a loopback-only port binding.
* `proxy/` — `nginx_proxy` Compose stack and configuration.
* `.env.example` — Template of environment variables with placeholder values (safe to commit).
* `.env`, `ocis/config/`, `ocis/data/` — Local runtime state, secrets, and host-specific values (gitignored; never commit).

## Planned Workflows & Stacks
* **Notes & Knowledge Base:** Obsidian (replacing Saber).
* **Password Manager:** Vaultwarden (via loopback port + `tailscale serve`).
* **Budgeting:** Actual Budget (via loopback port + `tailscale serve`).
* **Additional Services:** Immich and Readest (planned with pinned versions and isolated storage).