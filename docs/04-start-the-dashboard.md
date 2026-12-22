# 4. Start the dashboard

[Back to overview](../README.md)

The programs aren't built on the server, because that needs more memory than the container has. GitHub builds them and packs them into one file.

## Download the package

On the **PC**, in PowerShell. This needs the [GitHub command line](https://cli.github.com) and access to the private repository. The first line finds the newest build that passed all tests, the second downloads it. Without the first, GitHub's tool may pick an older build. Replace the address in the third line with the one of your Proxmox server.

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

## Check it and copy it into the container

In the **Proxmox shell**, with the values from step 1:

<!-- run: host -->
```bash
cd /root
tar -xf noc-proxmox.tar
cd noc
sha256sum --check SHA256SUMS
```

Every line should end with `OK`. A checksum is a fingerprint of a file, so this shows that nothing was damaged on the way.

<!-- run: host -->
```bash
pct exec $CTID -- mkdir -p /opt/noc
for file in noc-images.tar.gz docker-compose.yml VERSION; do
  pct push $CTID $file /opt/noc/$file
done
pct exec $CTID -- ls -l /opt/noc
```

`pct push` copies a file from the host into the container, without SSH or a password.

## Load the programs

**Inside the container** (`pct enter $CTID`):

<!-- run: container -->
```bash
cd /opt/noc
gunzip -c noc-images.tar.gz | docker load
docker image ls
rm noc-images.tar.gz
```

You should see `noc-backend` and `noc-web`. The package is deleted because Docker now has its own copy.

## Write the settings

Still in the container. **Replace the address in the first line** with your `NOC_IP`:

<!-- run: container -->
```bash
NOC_IP=192.0.2.50
cd /opt/noc
(
umask 077
cat > .env <<ENV
NOC_SECRET_KEY=$(openssl rand -hex 32)
NOC_ALLOWED_HOSTS=$NOC_IP, noc
ENV
)
ls -l .env
```

| Line | Why |
|---|---|
| `umask 077` | New files can be read by their owner only. The brackets limit this to these lines. `ls` should show `-rw-------` |
| `NOC_SECRET_KEY` | 32 random bytes that encrypt saved logins for other services. It is made on the server, so nobody else has ever seen it |
| `NOC_ALLOWED_HOSTS` | The addresses you may type into the browser. All others are refused, which stops a trick where a malicious website uses your browser to reach devices at home (DNS rebinding) |

**Run this block only once.** A new key can't read what the old one encrypted.

## Start it

<!-- run: container -->
```bash
cd /opt/noc
docker compose up -d --wait --no-build
docker compose ps
```

`-d` runs it in the background. `--wait` waits until the backend says that it is healthy. Both should show `Up`.

## Create your account

<!-- run: container -->
```bash
cd /opt/noc
docker compose logs backend | grep -i "setup token"
```

Open `https://` and your address in the browser, for example `https://192.0.2.50`. The browser warns about the certificate, which is expected and solved in step 5. Enter the token and choose a user name and a password of at least 12 characters.

The token proves that you are the person with access to the server. Without it, whoever opened the page first could claim the dashboard.

## Save the key somewhere else

In the **Proxmox shell**:

<!-- run: host -->
```bash
pct pull $CTID /opt/noc/.env /root/noc.env
chmod 600 /root/noc.env
```

Then copy the line with `NOC_SECRET_KEY` into your password manager and delete the file with `rm /root/noc.env`. If the container is lost, a database backup alone can't bring back saved logins.

Next: [5. Certificate and remote access](05-certificate-and-remote-access.md)
