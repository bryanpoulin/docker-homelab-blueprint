# Maintenance and recovery

A homelab needs occasional updates and backups. Keep the routine simple: review changes, deploy them deliberately, and make sure you can restore important data.

## Update in a controlled way

1. Check the service's release notes before changing its image tag.
2. Update the pinned image tag in the Compose file on a working Git branch.
3. Review the change and open a pull request.
4. After the change is approved and merged, let Arcane pull the repository update.
5. Review the updated project files before deploying.

Do not use floating `latest` tags for the blueprint's infrastructure services. Pin a version so an ordinary redeploy does not silently change the software you are running.

## Use Arcane Git Sync without surprise deployments

For Git-synced projects, use **Pull** from the repository. Keep the project files in Git, and keep environment values in Arcane's native per-project settings.

Set the Git Sync redeploy policy to **Never (files only)**. This lets a sync update the project files without automatically redeploying the running containers. Review the changes, then deploy manually when you are ready.

Use the same review habit for changes made outside Arcane. A Git push is not a production deployment.

See the [Arcane Git Sync guide](https://getarcane.app/docs/docker/git-sync) for current options.

## Back up what matters

A backup plan should cover more than Compose files.

- **Arcane:** use Arcane's built-in backup features for the Manager's data and the project/volume data those features support.
- **Application data:** back up persistent Docker volumes and bind-mounted data. A Compose file does not contain the data stored in a volume.
- **Project files:** keep approved Compose files and non-secret configuration in Git.
- **Infisical access:** protect and back up the host machine identity credentials and the Agent configuration through a separate secure process.
- **Encryption key:** retain the Arcane encryption key in Infisical and ensure it is recoverable. An Arcane backup may be unusable without the matching key.

Keep a copy of important backups somewhere other than the Docker host. Local backups alone will not help if that host or its storage is lost.

Do not commit backups, secret files, private keys, or populated environment files to Git.

## Test recovery

A backup is only useful if it can be restored. Periodically restore a backup to a safe test location and confirm that the application data and configuration are usable.

Write down any recovery steps that were not obvious. Keep the notes short and update them when the process changes.

## Useful checks

Check running containers:

```bash
sudo docker ps
```

Check a Compose project's status:

```bash
sudo docker compose -f /path/to/project/compose.yaml ps
```

Follow a project's logs:

```bash
sudo docker compose -f /path/to/project/compose.yaml logs -f
```

Check Docker and Infisical Agent services:

```bash
sudo systemctl status docker
sudo systemctl status infisical-agent
```

Do not run volume-prune commands as routine cleanup. Removing an unused volume can permanently delete application data. Identify what owns a volume and make sure you have a working backup before removing it.

## Understand the limits

This blueprint uses independent Docker hosts and local storage. It does not provide automatic failover, high availability, shared storage, or automatic workload migration. Plan for a service to remain unavailable while its host or storage is down, and use backups to recover it elsewhere when needed.
