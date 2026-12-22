# 2. Create the container

[Back to overview](../README.md) · Everything here runs in the **Proxmox shell**, with the values from step 1.

## Get the Debian template

A template is a small, ready-made Debian system that Proxmox unpacks into the new container.

<!-- run: host -->
```bash
pveam update
TEMPLATE=$(pveam available --section system | awk '/debian-13-standard/ {print $2}' | sort -V | tail -n 1)
echo "$TEMPLATE"
pveam download local "$TEMPLATE"
```

`echo` should show a name like `debian-13-standard_13.1-2_amd64.tar.zst`. If it shows an empty line, stop: your Proxmox version doesn't offer Debian 13. If the template is already there, the download says so, which is fine.

## Create it

<!-- run: host -->
```bash
pct create $CTID local:vztmpl/$TEMPLATE \
  --hostname noc \
  --description "Network dashboard" \
  --tags noc-dashboard \
  --ostype debian \
  --unprivileged 1 \
  --features nesting=1,keyctl=1 \
  --cores 2 --memory 1536 --swap 512 \
  --rootfs $STORAGE:16 \
  --net0 name=eth0,bridge=vmbr0,ip=$NOC_IP/24,gw=$GATEWAY,type=veth \
  --timezone host \
  --onboot 1
```

The `\` at the end of a line means that the command continues on the next one.

| Option | Why |
|---|---|
| `--unprivileged 1` | User 0 (root) in the container is user 100000 on the host, which owns nothing there. If somebody breaks out, they have no rights |
| `nesting=1` | Docker makes containers inside this container, and needs its own view of `/proc` and `/sys` for that |
| `keyctl=1` | Docker uses this system call, which unprivileged containers normally can't |
| `--memory 1536` | A limit, not a reservation. It stops a mistake here from taking the memory of everything else |
| `ip=…/24` | `/24` means that the first three numbers of the address are the network. Change it if your network differs |
| `--onboot 1` | Starts together with the server, for example after a power cut |

`nesting` and `keyctl` weaken the wall around the container a little. A virtual machine would be stricter, but costs clearly more memory, which is scarce on this server.

## Start it and look inside

<!-- run: host -->
```bash
pct start $CTID
sleep 5
pct status $CTID
pct exec $CTID -- cat /proc/self/uid_map
pct exec $CTID -- getent hosts deb.debian.org
```

| You should see | It proves |
|---|---|
| `status: running` | It started |
| `0     100000      65536` | Unprivileged: user 0 inside is user 100000 outside |
| An address and `deb.debian.org` | Network, router and DNS work |

If the last one stays empty, wait ten seconds and try again. If it is still empty, check `GATEWAY` with `pct config $CTID`.

## Undo

Only this container is affected, but **with all its data**. Check the number first with `pct list`.

<!-- run: skip -->
```bash
pct stop $CTID
pct destroy $CTID
```

Next: [3. Install Docker](03-install-docker.md)
