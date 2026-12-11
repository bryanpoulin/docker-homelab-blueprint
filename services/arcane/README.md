# Arcane

Arcane gives you one place to manage Docker on the local host and, when needed, other hosts.

This folder contains separate Compose files for the Manager and the optional remote Agent. You can use the Manager on one host without deploying an Agent.

## Arcane Manager

Run the Manager on the host you use to administer the homelab.

Before starting it:

1. Install Docker Engine and Compose.
2. Create `/opt/docker` and give it to UID/GID `65532`.
3. Configure the Infisical Agent on this host.
4. Make sure the rendered Arcane encryption key exists at `/var/lib/infisical-agent/secrets/arcane/ARCANE_ENCRYPTION_KEY`.
5. Review the Manager Compose file.

Start it using the [Getting started guide](../../docs/getting-started.md). The first start needs one non-secret Compose value:

- `ARCANE_BIND_ADDRESS` — the host's LAN IPv4 address. The published Manager port binds only to this address, not to every interface.

Compose uses that same value to set Arcane's `ARCANE_APP_URL` to the matching LAN URL. You do not need to supply or store a second URL value. Keep `ARCANE_BIND_ADDRESS` in the project's Environment Variables if Arcane manages this Compose project; otherwise, supply it when you run Compose.

Arcane's web interface uses port 3552. Do not forward that port from your router or publish it through Traefik.

The Manager stores its persistent state in the `arcane_data` Docker volume. Keep that volume and the encryption key safe. Losing the key can prevent you from recovering encrypted Arcane data.

## Add another Docker host

The remote Agent is optional. Each additional Docker host needs Docker Engine, Compose, and its own Infisical Agent setup.

1. On the remote host, prepare its Infisical machine identity and start the Infisical Agent. Give that identity read access to the secrets this host needs.
2. In Arcane Manager, open **Agents → Add Agent** and generate an enrollment token for the remote host. Copy it when Arcane shows it; it is only shown once.
3. Add the token to Infisical as `ARCANE_AGENT_TOKEN` in the project and environment the remote host's machine identity can read. The Infisical Agent renders it to `/var/lib/infisical-agent/secrets/arcane/ARCANE_AGENT_TOKEN`.
4. On the remote host, wait for that file to appear, then start the Agent from the repository's top-level folder:

   ```bash
   sudo docker compose -f services/arcane/agent/compose.yaml up -d
   ```

The Compose file mounts the token file read-only and uses `ARCANE_AGENT_TOKEN_FILE`. You do not need to put the token in a shell command or an Arcane project variable. New enrollment tokens include the Manager URL, so `ARCANE_MANAGER_API_URL` is not required.

Keep the Agent image version aligned with the Manager version. The Agent connects outbound to the Manager and opens no inbound port. Do not publish an Agent port in Compose or open one in firewalld.

The Agent stores its enrolled identity in the persistent `arcane_agent_data` volume. Keep that volume when updating or recreating the container; without it, the Agent may need to be enrolled again.

## Git Sync and deployment

Use Pull-only Git Sync for projects that are managed from this repository. Keep ordinary, non-secret values in Arcane's per-project settings, not in Git. Secrets continue to come from Infisical.

For a cautious workflow, set the Git Sync redeploy policy to **Never (files only)**. Syncing updates project files without deploying them; review the change and deploy it manually through Arcane.

When syncing this repository's service folders, enable **Sync Files** where a project uses companion files such as Traefik's dynamic configuration. Keep secrets and rendered secret files outside the Git-synced project folder.

## References

- [Arcane installation](https://getarcane.app/docs/get-started/installation)
- [Remote Agents](https://getarcane.app/docs/remote/agents)
- [Projects](https://getarcane.app/docs/docker/projects)
- [Git Sync](https://getarcane.app/docs/docker/git-sync)
