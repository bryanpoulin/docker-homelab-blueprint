# Docker Homelab Blueprint

A practical, reusable setup for running Docker services at home.

This project is for homelab enthusiasts at every experience level. It provides working configurations and clear instructions you can follow, understand, and adapt.

## What it uses

- **Rocky Linux 10** for the host operating system.
- **Docker Engine and Docker Compose** to run services.
- **Arcane** to manage Docker hosts and Compose projects.
- **Infisical** to keep secrets out of Git and deliver them to the right host.
- **Traefik (optional)** to route web traffic and handle HTTPS.

You can start with one host. Add more independent Docker hosts later if you need them. Every host keeps its own Docker Engine, storage, and Docker networks.

## How it fits together

Arcane Manager runs on your main host and manages its local Docker Engine. When you add another host, an Arcane Agent on that host connects outbound to the Manager. Infisical Agent runs on each host that needs secrets and writes those secrets to protected files.

Traefik is optional. It routes to local services using Docker labels and to services on other hosts using their LAN address and published port. Arcane Manager stays available on your LAN and is not exposed through Traefik.

Cloudflare DDNS is not part of this project. Traefik can use Cloudflare DNS for Let's Encrypt DNS-01 certificate checks; your public DNS records must be maintained separately.

## Start here

1. [Getting started](docs/getting-started.md) — prepare a host and start Arcane.
2. [Configuration and secrets](docs/configuration.md) — use Arcane project settings and Infisical.
3. [Networking](docs/networking.md) — understand one-host and multi-host access, plus optional Traefik.
4. [Maintenance and recovery](docs/maintenance.md) — update and back up the setup.

## Project layout

- `docs/` — practical setup, configuration, networking, and maintenance guides.
- `services/arcane/` — Arcane Manager and remote Agent Compose files.
- `services/infisical-agent/` — systemd service for the host-based Infisical Agent.
- `services/traefik/` — optional reverse-proxy Compose file and dynamic configuration folder.

## Project principles

- Keep the setup understandable and maintainable.
- Prefer built-in features over extra scripts and configuration layers.
- Keep secrets out of Git.
- Make optional services optional.
- Show the commands and settings people actually need.
- Review changes through pull requests before they become part of the project.

The repository is being built and reviewed. Configurations will be added after they have been checked; do not treat it as a ready-to-deploy system until the setup guide says otherwise.
