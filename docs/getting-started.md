# Getting started

This guide takes you from a fresh Rocky Linux host to a working Docker host with Arcane. You can follow it with **one machine**. A second host is optional.

The examples use placeholders such as `<LAN-IP>`. Replace them with values from your own network. Do not copy private addresses or host details from someone else's setup.

## Before you begin

You need:

- A machine with a supported 64-bit Rocky Linux 10 installation.
- A reliable connection to your home network.
- A stable LAN address for the machine. A DHCP reservation on your router is usually the easiest option.
- Enough disk space for your containers and their data.

Keep SELinux enforcing and firewalld enabled. Do not expose the Docker API or Arcane Manager to the public internet.

## 1. Update Rocky Linux

Log in to the host and install updates:

```bash
sudo dnf update -y
sudo reboot
```

Reconnect after the host restarts. Make sure firewalld is enabled and SELinux is enforcing:

```bash
sudo systemctl enable --now firewalld
getenforce
```

The SELinux check should report `Enforcing`. Do not disable SELinux to work around container permission problems; check the relevant service instructions instead.

## 2. Install Docker Engine and Compose

Use Docker's official Rocky Linux package repository:

```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rocky/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

Check that Docker and Compose are available:

```bash
sudo docker version
sudo docker compose version
sudo docker run hello-world
```

The `hello-world` container should print a confirmation message and exit. See the [official Docker installation guide for Rocky Linux](https://docs.docker.com/engine/install/rockylinux/) for package details and upgrades.

Keep using `sudo docker` unless you understand the security trade-off of adding an account to the `docker` group: membership grants root-equivalent control of the host.

## 3. Get the blueprint files

Install Git and clone this repository:

```bash
sudo dnf install -y git
git clone https://github.com/bryanpoulin/docker-homelab-blueprint.git
cd docker-homelab-blueprint
```

The commands below assume you are in the repository's top-level folder.

## 4. Prepare the projects folder

Arcane runs as UID and GID `65532` by default in this blueprint. Give that account ownership of the projects folder so Arcane can manage project files:

```bash
sudo install -d -o 65532 -g 65532 -m 0755 /opt/docker
```

The folder holds Compose projects, not application data by default. Keep important application data in persistent Docker volumes or deliberate bind-mount locations and include it in your backup plan.

## 5. Set up Infisical before Arcane

The Arcane Manager needs a persistent encryption key. This blueprint stores that key in Infisical and has the Infisical Agent render it to a protected file on the host.

Follow [Configuration and secrets](configuration.md) before starting Arcane. At minimum, the Agent must be running and this file must exist:

`/var/lib/infisical-agent/secrets/arcane/ARCANE_ENCRYPTION_KEY`

The file must be readable by Arcane's container user (UID/GID `65532`) and must not be readable by unrelated local users. The configuration guide shows how to set that up.

Do not put the key in Git, in the Compose file, or in a shell command.

## 6. Start Arcane Manager

Use the Compose file in [services/arcane/manager](../services/arcane/manager/compose.yaml). Arcane Manager listens on port `3552`. The Compose file binds that port to the host's selected LAN IPv4 address—not to every network interface. Do not create a router port-forward for this port.

Replace `<LAN-IP>` with the host's stable LAN IPv4 address:

```bash
sudo env ARCANE_BIND_ADDRESS="<LAN-IP>" \
  docker compose -f services/arcane/manager/compose.yaml up -d
```

`ARCANE_BIND_ADDRESS` is the only value you need to supply. Compose uses it both to bind port `3552` to the LAN interface and to set Arcane's `ARCANE_APP_URL` to `http://<LAN-IP>:3552`. That URL is defined through Compose interpolation; you do not need a separate environment file or another setting.

When managing this Compose project through Arcane, keep `ARCANE_BIND_ADDRESS` in the project's Environment Variables. Otherwise, supply it whenever you run Compose for this project.

Open `http://<LAN-IP>:3552` from a device on your home network. The first login uses the `arcane` username and a generated password stored inside the container at `/app/data/initial-admin-password`. Copy that file out, read it securely, then sign in and set a new password:

```bash
sudo docker compose -f services/arcane/manager/compose.yaml cp \
  arcane:/app/data/initial-admin-password /root/arcane-initial-admin-password
sudo cat /root/arcane-initial-admin-password
```

Do not share or save the generated password in Git. Remove the copied file after changing the password:

```bash
sudo rm -f /root/arcane-initial-admin-password
```

For more detail, including the persistent encryption key and remote Agent, see [the Arcane service guide](../services/arcane/README.md).

## 7. Add services when you're ready

You now have a single-host Docker setup managed by Arcane. You do not need a reverse proxy or a second Docker host to begin running containers.

Add another host only when you have a reason to. Add Traefik only when you need a shared web entry point or HTTPS for services. The [networking guide](networking.md) explains those optional pieces.

## What comes next

- [Configuration and secrets](configuration.md)
- [Networking and optional Traefik](networking.md)
- [Maintenance and recovery](maintenance.md)
