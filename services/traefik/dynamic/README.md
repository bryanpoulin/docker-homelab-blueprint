# Traefik dynamic configuration

Traefik reads this folder through its file provider. Use it for routers, services, and shared middleware that are not discovered from local Docker labels.

The folder is mounted read-only in the Traefik container and watched for changes. Keep one YAML file per remote application where practical.

## Remote application example

A service on another Docker host cannot join the Traefik host's Docker network. Publish the service port on the remote host's LAN address, restrict access to the Traefik host with its firewall, and add a file like this:

```yaml
http:
  routers:
    example:
      rule: "Host(`example.com`)"
      entryPoints:
        - websecure
      tls:
        certResolver: cloudflare
      service: example

  services:
    example:
      loadBalancer:
        servers:
          - url: "http://REMOTE_HOST_LAN_ADDRESS:8080"
```

Replace the example hostname, LAN address, and port. The remote service must be listening on the published port, and the Traefik host must be able to reach it over the LAN.

Do not put API tokens, passwords, private keys, or other secrets in this folder. Keep it limited to routing and middleware configuration.
