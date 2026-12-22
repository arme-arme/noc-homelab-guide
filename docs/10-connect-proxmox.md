# 10. Connect Proxmox, read-only

[Back to overview](../README.md) · First the **Proxmox shell** (`root@pve`), then the **browser**. It needs version 0.9.0 of the dashboard.

With this, the dashboard shows how busy the server is, which containers run, and how full the storage is. It only looks. It can't start, stop or change anything, and the reason is not that the dashboard promises it: Proxmox itself refuses.

## Make a user that can only read

<!-- run: skip -->
```bash
pveum user add noc@pve --comment "Network Operations Dashboard, read only"
pveum acl modify / -user noc@pve -role PVEAuditor
```

`PVEAuditor` is a role that comes with Proxmox. It may look at everything and change nothing. The user gets no password, so nobody can log in with it.

## Make a token for it

<!-- run: skip -->
```bash
pveum user token add noc@pve dashboard -privsep 1
pveum acl modify / -token 'noc@pve!dashboard' -role PVEAuditor
```

The first command shows a table. The secret is next to `value`, and Proxmox shows it **only this once**. Copy it straight into the form below, not into a file, a chat or a screenshot.

| Choice | Why |
|---|---|
| A token instead of the root password | It can be deleted at any time without changing anything else |
| `-privsep 1` | The token has rights of its own. It can do only what both the user **and** the token may do, which is why the role is given twice |
| Single quotes around the token name | Without them, the shell would treat the `!` as a command of its own |

## Check the rights

<!-- run: skip -->
```bash
pveum user token permissions noc@pve dashboard
```

Every right in the list should end in `.Audit`. If you see something like `VM.PowerMgmt`, the token can do more than read. Stop and look at the roles again.

## Show the certificate

<!-- run: skip -->
```bash
cat /etc/pve/pve-root-ca.pem
```

Proxmox makes its own certificates, so the dashboard has to be told which authority to trust. Then it can tell the real server from a false one before it sends the token. This text is public and not a secret. The file to stay away from is the one ending in `.key`.

## Connect it

In the dashboard, open **Integrations** and choose **+ Connect** in the row **Proxmox VE**:

| Field | Value |
|---|---|
| Address | `https://192.0.2.10:8006`, with the address of your Proxmox host |
| Token ID | `noc@pve!dashboard` |
| Token secret | The `value` from above |
| Certificate authority | The whole certificate, with the `BEGIN` and `END` lines |
| Name in the certificate | Empty at first |

It should say **Connected** and list your containers.

**If it says that the certificate is for another name:** enter the name of the node, such as `pve`, under **Name in the certificate**. That happens when the server got a new address after the installation, because the certificate still names the old one.

**If it warns about the rights:** the page tells you if the token can do more than read, or if something is missing.

## Undo it

Remove the connection in the dashboard, then delete the user. Its token goes with it:

<!-- run: skip -->
```bash
pveum user delete noc@pve
```

Next: [11. Connect Tailscale, read-only](11-connect-tailscale.md)
