# 5. Certificate and remote access

[Back to overview](../README.md) · *The commands on this page are not tested automatically, apart from the export.*

## Why the browser warns

HTTPS does two things: it encrypts, and it proves who is on the other side. The proof is a signature by an authority the browser knows, and those don't sign private addresses. So Caddy made its own small authority on the server. The connection is encrypted, but your browser can't know the signer until you tell it.

## Trust it on Windows

In the **Proxmox shell**, with the values from step 1:

<!-- run: host -->
```bash
pct exec $CTID -- docker compose -f /opt/noc/docker-compose.yml cp web:/data/caddy/pki/authorities/local/root.crt /root/noc-root.crt
pct pull $CTID /root/noc-root.crt /root/noc-root.crt
sha256sum /root/noc-root.crt
```

On the **PC**, in PowerShell, with the address of your Proxmox server:

<!-- run: skip -->
```powershell
scp root@192.0.2.10:/root/noc-root.crt .
```

<!-- run: skip -->
```powershell
(Get-FileHash noc-root.crt).Hash
```

Both checksums must be the same, apart from capital letters. Then:

<!-- run: skip -->
```powershell
Import-Certificate -FilePath noc-root.crt -CertStoreLocation Cert:\CurrentUser\Root
```

Windows asks for confirmation. Restart the browser, and the warning should be gone. Firefox may use its own list, under **Settings → Privacy & Security → Certificates**.

**Think before you do this:** your PC now trusts everything this authority signs. Its private key is in the container, so somebody who took over the container could imitate other websites towards your PC. For a home lab I find that acceptable. Otherwise, keep the warning. To undo it, open `certmgr.msc` and delete the "Caddy Local Authority" entry under **Trusted Root Certification Authorities**.

## Reach it from outside with Tailscale

My Proxmox host is already in my [Tailscale network](https://github.com/arme-arme/proxmox-homelab/blob/main/docs/03-tailscale.md). It can pass on traffic to single addresses at home, so the container doesn't need Tailscale itself. First see what it already passes on, in the **Proxmox shell**:

<!-- run: skip -->
```bash
tailscale debug prefs | grep -A 5 AdvertiseRoutes
sysctl net.ipv4.ip_forward
```

`AdvertiseRoutes` lists the current addresses, or `null` if there are none. The second line must end with `1`, which allows the host to pass on traffic. If it is `0`, follow [Tailscale's guide](https://tailscale.com/docs/features/subnet-routers) first.

**If the list already contains your whole home network** (an address ending in `.0/24`), the dashboard is included. Skip the next command and go to the test. Your devices on Tailscale can then reach everything at home, not only the dashboard.

Otherwise add the dashboard. **This command replaces the whole list**, so include every address from above, separated by commas:

<!-- run: skip -->
```bash
tailscale set --advertise-routes=<existing addresses>,$NOC_IP/32
```

`/32` means exactly one address. Your phone can then reach the dashboard from outside, but not the rest of the network.

Finally, open the [Tailscale admin page](https://login.tailscale.com/admin/machines), choose the server, then **Edit route settings**, and approve the new address. This second approval means that a hacked device can't add routes by itself.

**Test it** with Wi-Fi off on the phone: `https://` and the same address as at home. If it doesn't load there, but does on Wi-Fi, the route isn't approved or is missing.

Don't use Tailscale **Funnel** for this. It would publish the page on the internet.

Next: [6. Prove that it works](06-prove-it.md)
