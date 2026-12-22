# 13. Connect AdGuard Home

[Back to overview](../README.md) · Everything here happens in the **browser**. It needs version 0.9.0 of the dashboard.

[AdGuard Home](https://github.com/arme-arme/proxmox-homelab/blob/main/docs/04-adguard-home.md) answers the DNS questions of my devices and blocks ads and trackers. With this, the dashboard shows how many questions there were, how many were blocked, and which names were asked for most.

## This login can do more than read

For Proxmox and Tailscale there was a login that can only look. AdGuard Home doesn't offer one. The dashboard sends only requests that read, but the login it stores **could** change the DNS settings. Whoever changes those decides where every device at home ends up.

| What limits the risk | How |
|---|---|
| Stored encrypted | The password is never shown again, and it isn't in the database in readable form |
| Used nowhere else | If it leaks, it opens only AdGuard Home |
| The dashboard has its own login | Step 12 is about the pages around it |

It is a compromise. If you don't need the numbers, leave this step out.

## Connect it

In the dashboard, open **Integrations** and choose **+ Connect** in the row **AdGuard Home**:

| Field | Value |
|---|---|
| Address | `http://192.0.2.11`, with the address of your AdGuard Home. Some installations need the port too, such as `:3000` |
| Username, Password | The ones for its web page |

It should say **Connected** within about a minute and show numbers. "Not read yet" is normal before that.

**With `http`, the password isn't encrypted on its way.** On my server, both programs run in containers on the same machine, so it doesn't leave the server. If yours are on different machines, set up HTTPS in AdGuard Home first.

## Check that it keeps working

Open **System** and look at **Background jobs**. Each connection has a row. **Working**, a recent time under **Last success**, and `0` under **Failed** is what you want to see.

## Undo it

Remove the connection in the dashboard. If you think that the password leaked, change it in AdGuard Home as well.
