# 7. Backups, updates and undo

[Back to overview](../README.md)

## Two kinds of backup

| | Dashboard backup | Proxmox backup |
|---|---|---|
| Contains | The database | The whole container |
| Made | Every day, by itself | When you set up a job |
| Good for | "I deleted the wrong thing" | "The disk is broken" |
| Weakness | On the same disk as the original | Larger |

Make a dashboard backup by hand, **inside the container**:

<!-- run: container -->
```bash
cd /opt/noc
docker compose exec -T backend noc backup
docker compose exec -T backend noc list-backups
```

Make a Proxmox backup in the **Proxmox shell**. Replace `external` with a storage on **another disk**; `pvesm status --content backup` lists the choices:

<!-- run: skip -->
```bash
vzdump $CTID --storage external --mode snapshot --compress zstd
```

For a schedule, use **Datacenter → Backup** in the web page. A backup you have never restored is only a hope: restore it once under another number, and don't start both at the same time, because they share an address.

## Restore a dashboard backup

Inside the container, with a name from `list-backups`:

<!-- run: skip -->
```bash
cd /opt/noc
docker compose stop backend
docker compose run --rm backend noc restore <backup name>
docker compose up -d --wait --no-build
```

The current database is saved first, so a wrong choice can be undone. Everybody has to log in again.

## Forgotten password

<!-- run: skip -->
```bash
cd /opt/noc
docker compose exec backend noc list-users
docker compose exec backend noc reset-password <user name>
```

There is no "forgot password" link on the page. Access to the server is the proof.

## Update the dashboard

Download the new package as in step 4. Then, in the **Proxmox shell**, make a snapshot first:

<!-- run: host -->
```bash
pct snapshot $CTID before_update
```

Copy the files into the container and load them as in step 4, but **skip "Write the settings"**: the key must stay. Then start it again with `docker compose up -d --wait --no-build`.

If the new version doesn't work:

<!-- run: skip -->
```bash
pct rollback $CTID before_update
pct start $CTID
```

This also returns the data to that moment. When the new version works, delete the snapshot, because it grows with every change: `pct delsnapshot $CTID before_update`

## Update Docker

After a snapshot, inside the container:

<!-- run: skip -->
```bash
apt-mark unhold docker-ce docker-ce-cli containerd.io docker-compose-plugin
apt update && apt upgrade -y
docker run --rm hello-world
apt-mark hold docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

## Remove everything

1. Remove the address from Tailscale: run the `tailscale set` command from step 5 without it.
2. Remove the certificate from the PC, as described in step 5.
3. Delete the container as in [step 2](02-create-the-container.md#undo).

After that the server is as it was, apart from the downloaded template.
