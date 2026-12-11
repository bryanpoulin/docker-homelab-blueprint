# Networking

The blueprint works on one Docker host or several. Each host runs its own Docker Engine and Compose projects. Docker bridge networks belong to the host that created them; they do not stretch across machines.

## Start with one host

On a single host, Arcane Manager, Traefik (if you choose to use it), and your applications can all run on the same Docker Engine.

You do not need an Arcane Agent for the Manager's own host. Arcane manages its local Docker Engine directly.

## Add another host

When you add a second Docker host:

- Install Docker Engine and Compose on that host.
- Run an Arcane Agent there.
- The Agent starts an outbound connection to Arcane Manager.
- No inbound Agent port is required.
- Keep each host's Docker networks and persistent data local to that host.

Use the Agent connection to manage the remote host through Arcane. Do not try to attach a container on one host to a Docker bridge network on another.

## Arcane Manager stays on the LAN

Arcane Manager is an administration interface, not a public application. Keep it reachable from your home LAN only.

Do not publish it through Traefik, forward its port from your router, or expose the Docker API to the internet.

## Traefik is optional

Traefik provides one place to route web traffic and handle HTTPS. You can leave it out if you do not need it.

When you use Traefik, it runs on the management/infrastructure host:

- **Services on the same host:** Traefik discovers them through its Docker provider. Use Docker labels to opt a service in and describe its router.
- **Services on another host:** publish the application's port on that host's LAN address, allow the required traffic through its firewall, and define the route in Traefik's file provider.

The remote route is ordinary LAN traffic from Traefik to the remote host. It does not use a cross-host Docker network.

## Local service example

A local application joins the external `proxy` network created by the Traefik project and uses labels similar to these:

```yaml
services:
  web:
    image: example/web:1.2.3
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.web.rule=Host(`app.example.com`)"
      - "traefik.http.routers.web.entrypoints=websecure"
      - "traefik.http.routers.web.tls=true"
      - "traefik.http.routers.web.tls.certresolver=cloudflare"
      - "traefik.http.services.web.loadbalancer.server.port=8080"

networks:
  proxy:
    external: true
```

Replace the example image, hostname, and internal service port with the values for your application. The application must listen on the port named in the final label.

Traefik uses `exposedByDefault=false`; containers are not routed unless you add `traefik.enable=true`.

## Remote service example

For an application on another host, publish only the port Traefik needs. Bind it to that host's LAN address rather than all interfaces. Configure its firewall to allow that port from the Traefik host.

Add a file-provider configuration on the Traefik host:

```yaml
http:
  routers:
    remote-app:
      rule: "Host(`remote.example.com`)"
      entryPoints:
        - websecure
      tls:
        certResolver: cloudflare
      service: remote-app

  services:
    remote-app:
      loadBalancer:
        servers:
          - url: "http://REMOTE_HOST_LAN_ADDRESS:8080"
```

Replace the hostname, LAN address, and port with the values for the remote application. Store this file under `services/traefik/dynamic/`. The directory is watched by Traefik's file provider.

## Public access and DNS

For public HTTPS access, your router must forward TCP ports 80 and 443 to the Traefik host, and the required DNS records must already point to your public address.

Traefik can use Cloudflare DNS-01 to prove domain control to Let's Encrypt. DNS-01 is only a certificate-validation method; it does not keep your public DNS records up to date. This blueprint does not include a dynamic DNS service. Maintain DNS records through a separate method you choose.

## Important security notes

- Do not expose Arcane Manager or the Docker API publicly.
- Only publish the application ports that remote Traefik routes need.
- Limit remote application ports to the Traefik host in firewalld where practical.
- Traefik uses direct Docker socket access, as established for this project. A read-only bind mount does not make Docker API access harmless: treat the Traefik host and its administrators as trusted, and understand that a compromised Traefik container could affect the Docker host.
