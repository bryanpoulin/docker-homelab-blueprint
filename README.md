# Docker Homelab Blueprint

A practical, reusable starting point for building and running a Docker homelab.

The goal is to help homelab enthusiasts at different experience levels build a setup they understand and can maintain. This project focuses on working configurations, clear instructions, and sensible defaults—not a pile of theory or unnecessary infrastructure.

## What this blueprint is built around

- Rocky Linux
- Docker Engine and Docker Compose
- Arcane for managing Docker hosts and projects
- Infisical for secrets
- Traefik for optional reverse-proxy and HTTPS access

You can start with one host and expand to multiple independent Docker hosts. Each host runs its own Docker Engine and Compose projects.

## Project layout

- `docs/` — practical setup, configuration, networking, maintenance, and recovery guides.
- `services/` — independently deployable service configurations and instructions.

## Design principles

- Keep the setup understandable and maintainable.
- Prefer built-in features over extra scripts and configuration layers.
- Keep secrets out of Git and deliver them securely at runtime.
- Make optional services optional.
- Explain each step in plain language and show working examples.
- Review changes before they are merged into the public project.

## Project status

This repository is being prepared. Configurations and instructions will be added after they have been reviewed and validated. Do not treat the repository as a ready-to-deploy system yet.

## License

A license will be added before the project is published as a reusable blueprint.
