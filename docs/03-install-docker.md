# 3. Install Docker

[Back to overview](../README.md) · Everything here runs **inside the container**.

Go in from the Proxmox shell:

<!-- run: skip -->
```bash
pct enter $CTID
```

The prompt changes to `root@noc`. `exit` brings you back. The variables from step 1 don't exist in here, and aren't needed.

## Update Debian first

<!-- run: container -->
```bash
apt update
apt upgrade -y
apt install -y ca-certificates curl openssl unattended-upgrades
```

The template can be months old, so security updates come first. `unattended-upgrades` installs later ones by itself. Switch it on:

<!-- run: container -->
```bash
cat > /etc/apt/apt.conf.d/20auto-upgrades <<'APT'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT
```

## Add Docker's package source

Debian has its own Docker package, but Docker's own source is what its instructions and Compose are made for.

<!-- run: container -->
```bash
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

cat > /etc/apt/sources.list.d/docker.sources <<SOURCE
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
SOURCE

cat /etc/apt/sources.list.d/docker.sources
```

The first part saves Docker's public key. `Signed-By` tells Debian to accept packages from this source only if they are signed with that key, so a changed package is refused. In the output, `Suites` should be `trixie`, the name of Debian 13.

## Install it

<!-- run: container -->
```bash
apt update
apt install -y --no-install-recommends docker-ce docker-ce-cli containerd.io docker-compose-plugin
apt-mark hold docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

`hold` stops these four from being updated by accident. In 2025 a security update of a part of Docker [broke it in many Proxmox containers](https://forum.proxmox.com/threads/cve-2025-52881-breaks-docker-lxc-containers.175827/). Docker still needs updates, but on purpose and after a snapshot, as in [step 7](07-look-after-it.md).

## Test it

<!-- run: container -->
```bash
docker run --rm hello-world
docker compose version
```

`Hello from Docker!` proves the hard part: Docker works inside an unprivileged container.

**If you see `permission denied` and `/proc/sys`:** that is the problem from 2025. Update Proxmox on the host. Many posts suggest switching AppArmor off for the container, but that removes a wall between it and your server.

Next: [4. Start the dashboard](04-start-the-dashboard.md)
