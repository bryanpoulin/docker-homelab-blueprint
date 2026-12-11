# Infisical Agent

The Infisical Agent runs directly on the Linux host as a systemd service. It is not a Docker Compose service.

It authenticates using the host's machine identity and renders the individual secret files needed by that host. The configuration example lives in [docs/configuration.md](../../docs/configuration.md).

Keep the machine identity client secret in a root-only file outside the repository. Use a separate identity for each host and grant it only the read access it needs.

The included systemd unit sets `UMask=0027`. Secret output directories use group `65532` and the set-group-ID bit, so rendered files are group-readable by Arcane's default container user without being readable by unrelated local users. See [Configuration and secrets](../../docs/configuration.md) for the required directory setup.

The `ExecStart` path in the service unit assumes the CLI is installed at `/usr/local/bin/infisical`. Adjust it to the location returned by `command -v infisical` on your host.
