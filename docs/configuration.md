# Configuration and secrets

This blueprint keeps ordinary project settings in Arcane and secret values in Infisical. The repository contains Compose files and safe examples—not populated environment files or credentials.

## Use Arcane for ordinary project settings

For each project, use Arcane's built-in project Environment Variables (the project's own `.env` settings) for non-secret Compose values such as a hostname, timezone, or application setting.

These values are managed in Arcane. They do not need a matching `.env` or `.env.example` file in Git.

Do not add another configuration layer just to pass ordinary values to Compose. See Arcane's [Projects guide](https://getarcane.app/docs/docker/projects) for how project files and environment settings work.

**Bootstrap exception:** Compose supplies Arcane's `ARCANE_APP_URL` from the same `ARCANE_BIND_ADDRESS` value used to bind the Manager port to the LAN interface. You only provide the LAN address; there is no separate URL setting or repository environment file.

## Use Infisical for secrets

Use Infisical for passwords, API tokens, encryption keys, and other values that must not be committed to Git.

The host runs the Infisical Agent as a system service. The Agent authenticates with that host's machine identity and writes each required secret to its own file. A container receives only the files it needs, mounted read-only.

Use a separate, least-privilege machine identity for each host. Give it read access only to the Infisical projects, environments, and secret paths that host needs. The examples use Universal Auth; create the identity in Infisical and keep its client ID and client secret out of Git.

## Prepare the host directories

The Arcane Manager image defaults to UID/GID `65532`. The Manager Compose file leaves the optional `PUID` and `PGID` overrides unset so Arcane can also map the Docker socket's group automatically.

The Arcane encryption-key file must be readable by UID/GID `65532`, without being readable by every local user. Create root-only directories for the Infisical credentials, then create secret-output directories with group `65532` and the set-group-ID bit:

```bash
sudo install -d -o root -g root -m 0700 /etc/infisical/credentials
sudo install -d -o root -g 65532 -m 2750 /var/lib/infisical-agent/secrets
sudo install -d -o root -g 65532 -m 2750 /var/lib/infisical-agent/secrets/arcane
sudo install -d -o root -g 65532 -m 2750 /var/lib/infisical-agent/secrets/traefik
```

The set-group-ID bit makes new files inherit group `65532`. Do not add ordinary host users to this group. If you deliberately change Arcane's `PUID` or `PGID`, use the matching group ID for the Arcane secret directory too.

Create the two credential files with root-only permissions:

```bash
sudo install -o root -g root -m 0600 /dev/null /etc/infisical/credentials/client-id
sudo install -o root -g root -m 0600 /dev/null /etc/infisical/credentials/client-secret
sudoedit /etc/infisical/credentials/client-id
sudoedit /etc/infisical/credentials/client-secret
```

Paste the corresponding values into the files using the editor. Do not put the values in shell commands, command history, Compose files, or this repository.

## Generate and store the Arcane encryption key

Generate a key using the same pinned Arcane Manager version used by the Compose file:

```bash
sudo docker run --rm ghcr.io/getarcaneapp/manager:v3.3.0 /app/arcane generate secret
```

The command prints a line in the form `ARCANE_ENCRYPTION_KEY=<generated-value>`. Copy **only the value after the equals sign** into Infisical as the secret named `ARCANE_ENCRYPTION_KEY`. Do not copy the variable name or save the value in the repository or a local environment file. Keep this key backed up securely; Arcane's encrypted data may not be recoverable without it.

## Configure the Infisical Agent

Install the Infisical CLI on the host using the [official installation instructions](https://infisical.com/docs/cli/overview). Create the Agent config file:

```bash
sudo install -d -o root -g root -m 0700 /etc/infisical
sudoedit /etc/infisical/agent-config.yaml
```

Use this as a starting example. Replace the project ID, environment, and secret names with the ones in your Infisical account. Keep only the templates needed on that host.

```yaml
infisical:
  address: "https://app.infisical.com"
  retry-strategy:
    max-retries: 5
    base-delay: "200ms"
    max-delay: "5s"

auth:
  type: "universal-auth"
  config:
    client-id: "/etc/infisical/credentials/client-id"
    client-secret: "/etc/infisical/credentials/client-secret"

templates:
  - template-content: |
      {{- with getSecretByName "YOUR_PROJECT_ID" "prod" "/" "ARCANE_ENCRYPTION_KEY" }}
      {{ .Value }}
      {{- end }}
    destination-path: "/var/lib/infisical-agent/secrets/arcane/ARCANE_ENCRYPTION_KEY"
    config:
      polling-interval: "5m"

  # Add this template on a host that will run an Arcane Agent.
  # Create ARCANE_AGENT_TOKEN in Infisical after generating it in Arcane.
  - template-content: |
      {{- with getSecretByName "YOUR_PROJECT_ID" "prod" "/" "ARCANE_AGENT_TOKEN" }}
      {{ .Value }}
      {{- end }}
    destination-path: "/var/lib/infisical-agent/secrets/arcane/ARCANE_AGENT_TOKEN"
    config:
      polling-interval: "5m"

  # This template is only needed on a host that runs Traefik.
  - template-content: |
      {{- with getSecretByName "YOUR_PROJECT_ID" "prod" "/" "CF_DNS_API_TOKEN" }}
      {{ .Value }}
      {{- end }}
    destination-path: "/var/lib/infisical-agent/secrets/traefik/CF_DNS_API_TOKEN"
    config:
      polling-interval: "5m"
```

`getSecretByName` renders one secret to one destination file. The example uses the `prod` environment and the root secret path `/`; change those to match your Infisical layout. The project ID is an identifier, not a secret.

If a host does not run Traefik, remove the Cloudflare token template. If a host is not running an Arcane Agent, remove the Agent token template. Cloudflare DDNS is not part of this blueprint.

### Keep rendered files private

The Agent runs as root and writes the secret files. The included systemd unit sets `UMask=0027`, so new files are created with owner read/write and group read permissions. The set-group-ID secret directory makes the file group `65532`. That lets Arcane's non-root runtime read the files it needs while unrelated local users cannot.

A simple systemd service is included at [services/infisical-agent/infisical-agent.service](../services/infisical-agent/infisical-agent.service). Copy it into `/etc/systemd/system/`, check that the `ExecStart` path matches the installed CLI, then enable it:

```bash
sudo install -m 0644 services/infisical-agent/infisical-agent.service /etc/systemd/system/infisical-agent.service
sudo systemctl daemon-reload
sudo systemctl enable --now infisical-agent
sudo systemctl status infisical-agent
```

Check the ownership and mode of the rendered Arcane key file:

```bash
sudo stat -c '%u:%g %a %n' /var/lib/infisical-agent/secrets/arcane/ARCANE_ENCRYPTION_KEY
```

It should be owned by UID `0`, group `65532`, with mode `640`. If a file was created before the directory group and umask were corrected, update it once:

```bash
sudo chown root:65532 /var/lib/infisical-agent/secrets/arcane/ARCANE_ENCRYPTION_KEY
sudo chmod 0640 /var/lib/infisical-agent/secrets/arcane/ARCANE_ENCRYPTION_KEY
```

Do not print secret contents to the terminal or logs.

## Pass files into containers

Mount a secret file read-only and point the application at the mounted file. The Arcane Manager uses `ARCANE_ENCRYPTION_KEY_FILE`; the remote Agent uses `ARCANE_AGENT_TOKEN_FILE`; Traefik uses `CF_DNS_API_TOKEN_FILE`. Each variable points to a file containing only that value.

Before deploying a project, verify that every source file in its Compose bind mounts already exists. A missing file path can be mistaken for a directory by Docker.

## Rotate a secret

Update the value in Infisical. The Agent checks for changes on its polling interval and rewrites the corresponding file. A running application may keep using the value it read at startup; restart or redeploy that application when its own documentation requires it.

## What never belongs in Git

- Machine identity client secrets.
- Application passwords and API tokens.
- Encryption keys.
- Private keys and certificates.
- Populated `.env` files or backups containing secrets.

For more detail, see the [Infisical CLI guide](https://infisical.com/docs/cli/overview) and [machine identity documentation](https://infisical.com/docs/documentation/platform/identity/overview).
