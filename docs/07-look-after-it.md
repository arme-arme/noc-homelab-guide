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

An update brings new programs **and** a new `docker-compose.yml`. Both have to be replaced together: the file decides which rights the programs get, and a new version may need other ones. Your account, data and `.env` stay.

**1. Download**, on the PC in PowerShell. The old file has to go first, because the download doesn't overwrite it:

<!-- run: skip -->
```powershell
Remove-Item noc-proxmox.tar -ErrorAction SilentlyContinue
```

<!-- run: skip -->
```powershell
$run = gh run list --repo arme-arme/network-operations-dashboard --workflow proxmox.yml --status success --limit 1 --json databaseId --jq '.[0].databaseId'
```

<!-- run: skip -->
```powershell
gh run download $run --repo arme-arme/network-operations-dashboard --name noc-proxmox
```

<!-- run: skip -->
```powershell
scp noc-proxmox.tar root@192.0.2.10:/root/
```

**2. Check it**, in the **Proxmox shell** (`root@pve`), with your container's number:

<!-- run: update-host -->
```bash
CTID=150
cd /root
tar -xf noc-proxmox.tar
cd noc
sha256sum --check SHA256SUMS
echo "installed: $(pct exec $CTID -- cat /opt/noc/VERSION)   new: $(cat VERSION)"
```

Every line should end with `OK`, and the two versions should differ. If they are the same, the old file was copied again.

**3. Make a snapshot**, so that everything can be undone:

<!-- run: update-host -->
```bash
pct snapshot $CTID before_update_$(date +%Y%m%d_%H%M)
pct listsnapshot $CTID
```

**4. Copy the files into the container:**

<!-- run: update-host -->
```bash
for file in noc-images.tar.gz docker-compose.yml VERSION; do
  pct push $CTID $file /opt/noc/$file
done
```

The dashboard keeps running with the old version during this.

**5. Start the new version**, **inside the container** (`pct enter $CTID`, then `root@noc`):

<!-- run: update-container -->
```bash
cd /opt/noc
gunzip -c noc-images.tar.gz | docker load
rm noc-images.tar.gz
docker compose up -d --wait --no-build
docker compose ps
```

The page is gone for a few seconds. If the new version needs a different database, it first makes a backup and then converts it.

**6. Check it**, still inside the container:

<!-- run: update-container -->
```bash
cd /opt/noc
docker compose exec -T backend noc list-backups
docker compose exec -T backend stat -c %u /proc/1
docker compose logs --tail 20 backend
```

You should see a `pre-migration` backup if the database was converted, then `10001`, and no errors in the log. Then reload the page in the browser. Your login should still work.

**If the new version doesn't work**, go back in the Proxmox shell, with the name from `pct listsnapshot`:

<!-- run: skip -->
```bash
pct rollback $CTID <snapshot name>
pct start $CTID
```

This also returns the data to that moment. After a few good days, delete the snapshot, because it grows with every change: `pct delsnapshot $CTID <snapshot name>`

## Keep an eye on the disk

When I made a snapshot, Proxmox warned that the `sum of all thin volume sizes` is larger than the disk pool. That is normal for `local-lvm`: a container's 16 GB are a promise, and space is only used once something is written. But if all containers together fill the pool, writing fails in **all** of them, and data can be damaged.

Snapshots use this up quietly, because they keep the old version of everything that changes. Check it now and then in the **Proxmox shell**:

<!-- run: skip -->
```bash
lvs -o lv_name,lv_size,data_percent,metadata_percent pve/data
pct listsnapshot $CTID
```

`Data%` and `Meta%` show how full the pool really is. Above about 80%, delete old snapshots or make room. One or two snapshots per container are enough: a snapshot is for undoing the last change, and a backup on another disk is for everything else.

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

Next: [8. First scan and monitoring](08-first-scan-and-monitoring.md)
