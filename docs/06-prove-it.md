# 6. Prove that it works

[Back to overview](../README.md)

"The page opens" doesn't show that the protection works. These tests try to break it.

## From the network

On the **PC**, in PowerShell, with the dashboard's address:

<!-- run: skip -->
```powershell
Test-NetConnection 192.0.2.50 -Port 443
```

<!-- run: skip -->
```powershell
Test-NetConnection 192.0.2.50 -Port 8000
```

`TcpTestSucceeded` should be `True` for 443, which is Caddy. It should be `False` for 8000, the backend, which only listens inside the container.

## Inside the container

<!-- run: container -->
```bash
cd /opt/noc
ss -tlnp | grep 8000
docker compose exec -T backend stat -c %u /proc/1
docker compose exec -T backend touch /app/test || echo "refused, as it should be"
```

| You should see | It proves |
|---|---|
| `127.0.0.1:8000` | The backend can't be reached from the network |
| `10001` | The running program isn't root, not even inside its own container. `/proc/1` is its main process |
| `Read-only file system` | A break-in can't change the program |

## A restart

In the **Proxmox shell**. This simulates a power cut, but only for this container:

<!-- run: host -->
```bash
pct reboot $CTID
sleep 30
pct exec $CTID -- docker compose -f /opt/noc/docker-compose.yml ps
```

Both should be `Up` again without your help, and your login should still work.

## How much it uses

<!-- run: container -->
```bash
docker stats --no-stream
free -h
df -h /
```

Write the numbers down. When something feels slow in three months, you can compare.

Next: [7. Backups, updates and undo](07-look-after-it.md)
