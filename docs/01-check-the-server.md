# 1. Check the server

[Back to overview](../README.md)

These commands only look, apart from two pings. Finding a problem now is easier than repairing a half-finished installation.

## Set the values once

Open the Proxmox web page, choose your server and then **Shell**. Change the values and paste the block:

<!-- run: host -->
```bash
CTID=150                  # a free container number
NOC_IP=192.0.2.50         # a free address for the dashboard
GATEWAY=192.0.2.1         # your router
STORAGE=local-lvm         # where the container's disk goes
```

These are shell variables: `$NOC_IP` in a later command is replaced by the address. **They disappear when you close the shell**, so paste this block again if you come back later.

**Choosing the address:** the dashboard gets a fixed one, because a bookmark, a certificate and Tailscale will all point to it. Pick one outside the router's DHCP range, or reserve it in the router. Otherwise the router may give the same address to a phone, and both stop working now and then, which is hard to track down.

## Is the number free?

<!-- run: host -->
```bash
pct list
pvesh get /cluster/nextid --vmid $CTID
```

The first command lists your containers. The second repeats your number if it is free, and gives an error if a container or VM already uses it.

## Is there enough room?

<!-- run: host -->
```bash
free -h
pvesm status
```

- **Memory:** look at `available`, not `free`. Linux uses spare memory as a cache and gives it back when needed. The dashboard may use up to 1.5 GB, and used about 85 MB in the first tests. Check it while your biggest service is running: on an 8 GB server with a 4.5 GB game server, that is what decides.
- **Disk:** `$STORAGE` needs more than 16 GB available and must be `active`.

## Is the network right?

<!-- run: host -->
```bash
ip route show default
ip route get $NOC_IP
```

The first line should name your router after `via`. The second should contain `dev vmbr0` and **no** `via`: that means the address is in your home network and is reached directly through the Proxmox bridge, a virtual switch that connects the containers to the real network.

## Is the address free?

<!-- run: host -->
```bash
ping -c 2 -W 1 $NOC_IP || true
ip neigh show $NOC_IP
```

No answer to the ping proves little, because many devices ignore pings. The second command is the better test. Before the ping could be sent, the server had to ask the network "who has this address?" (ARP), and a device can't stay silent there without losing its connection.

| You see | Meaning |
|---|---|
| `FAILED`, `INCOMPLETE` or nothing | No device uses the address now |
| `lladdr` and a MAC address | Taken. Choose another one |

A device that is switched off can't be found this way. That is why the DHCP range matters.

Next: [2. Create the container](02-create-the-container.md)
