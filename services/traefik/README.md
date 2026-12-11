# Traefik

Traefik is optional. Use it when you want one reverse proxy for web applications and automatic HTTPS certificates.

The Compose file runs Traefik on the infrastructure host. It uses the Docker provider for local containers and the file provider for services on other Docker hosts.

## Before you start

You need:

- Public DNS records for the hostnames you plan to use. This project does not update DNS records for you.
- If you want public access, your router must forward TCP ports 80 and 443 to the Traefik host.
- The Infisical Agent must be running on the Traefik host and must have rendered the Cloudflare DNS API token to `/var/lib/infisical-agent/secrets/traefik/CF_DNS_API_TOKEN`.
- A non-secret `ACME_EMAIL` value, entered in this Traefik project's Environment Variables in Arcane.

Create the `dynamic/` folder before starting Traefik. The file provider watches this folder for remote-service routes and shared middleware.

## Cloudflare token for DNS-01

Create a dedicated Cloudflare API token with these permissions, scoped to the zone you use:

- Zone / Zone / Read
- Zone / DNS / Edit

Store the token in Infisical, not in Git or an Arcane environment variable. The Compose file uses `CF_DNS_API_TOKEN_FILE` and mounts the rendered token file into the container. The file must contain only the token value.

DNS-01 is used by Let's Encrypt to confirm domain control. It does not update your public A or AAAA records. Manage those records separately. Cloudflare DDNS is not part of this project.

## Deploy Traefik

Create an Arcane project from [compose.yaml](compose.yaml) on the infrastructure host. Set `ACME_EMAIL` in that project's Environment Variables. Check that the secret file exists before deploying.

The Compose file publishes ports 80 and 443 and creates a Docker network named `proxy`. Keep the `traefik_letsencrypt` volume: it stores ACME account and certificate state. Do not remove it during routine updates.

## Route an application on the same host

Join the application to the external `proxy` network and add Docker labels for its hostname, entry point, TLS resolver, and internal listening port. See the example in the [networking guide](../../docs/networking.md).

Traefik uses `exposedByDefault=false`; a container must have `traefik.enable=true` before Traefik will route to it.

## Route an application on another host

Docker networks do not cross hosts. Publish the application's required port on the remote host's LAN address, allow that port through the remote host firewall from the Traefik host, and create a router/service file under `dynamic/`.

See [dynamic configuration](dynamic/README.md) for the pattern.

## Docker socket access

This blueprint uses direct Docker socket access for Traefik, as established for the project. The socket is mounted read-only, but that does not make Docker API access harmless. A compromised Traefik container could potentially control the Docker host. Run Traefik only on a host you trust, keep it updated, and do not expose the Docker API over TCP.

## References

- [Traefik Docker provider](https://doc.traefik.io/traefik/v3.8/reference/install-configuration/providers/docker/)
- [Traefik ACME and DNS challenges](https://doc.traefik.io/traefik/v3.8/reference/install-configuration/tls/certificate-resolvers/acme/)
- [Lego Cloudflare DNS provider](https://go-acme.github.io/lego/dns/cloudflare/)
