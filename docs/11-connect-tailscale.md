# 11. Connect Tailscale, read-only

[Back to overview](../README.md) · Everything here happens in the **browser**. It needs version 0.9.0 of the dashboard.

With this, the dashboard shows which devices are in your Tailscale network, whether they are connected, when their keys expire, and which routes into your home are active. A route you had forgotten is worth knowing about, because it decides what a stolen phone can reach.

## Make a client that can only read

1. Open the [Tailscale admin console](https://login.tailscale.com/admin/settings/oauth), then **Settings**, then **Trust credentials**.
2. Create an **OAuth client**.
3. Choose only these two permissions, and only **Read** for both:

| Permission | It shows |
|---|---|
| Devices, **Core** | Names, addresses, versions, and whether a device is connected |
| Devices, **Routes** | Routes into your home, and exit nodes |

No tag is needed for reading. Tailscale shows the secret **only once**. Copy it straight into the form below, not into a file, a chat or a screenshot.

**Why an OAuth client and not an API access token:** an access token can do everything its owner can do. The client can do only what you ticked.

## Connect it

In the dashboard, open **Integrations** and choose **+ Connect** in the row **Tailscale**. Enter the **Client ID** and the **Client secret**.

It should say **Connected** and list your devices.

"Connected" next to a device means that Tailscale's own servers see it. It doesn't prove that the dashboard can reach it.

Unlike the Proxmox connection, this one leaves your home: the dashboard asks Tailscale's servers on the internet. Without internet it shows nothing new, and the rest of the dashboard keeps working.

## Undo it

Remove the connection in the dashboard, and delete the client in the Tailscale admin console. Only the second step makes the secret worthless.

Next: [12. Protect the other logins](12-protect-the-logins.md)
