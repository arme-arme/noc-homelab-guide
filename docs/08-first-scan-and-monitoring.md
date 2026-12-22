# 8. First scan and monitoring

[Back to overview](../README.md) · Everything here happens in the **browser**, on the dashboard's own page. It needs the version that adds monitoring (milestone 3).

After the installation, the dashboard contacts nothing by itself. Scanning and monitoring are two separate switches, and both start switched off.

**Only do this in your own network.** Scanning somebody else's without permission can be forbidden, even if it does no damage.

## Allow a scan

1. Open **Discovery** and choose **Add network**.
2. Enter a name and the network. The form suggests the one the server is connected to, for example `192.0.2.0/24`.
3. Keep **ARP** as the method, and choose the minutes between scans. I use 30.
4. Switch on **Allow scans of this network** and save.
5. Choose **Scan now**, or wait for the next scan.

| Choice | Why |
|---|---|
| ARP instead of ping | A device can ignore a ping, but has to answer ARP to take part in the network. ARP also shows the MAC address, which stays the same when the IP address changes |
| A limit on packets per second | A home router is a small computer too. Slow questions don't disturb it |
| 30 minutes between scans | A new device is noticed soon enough. Whether a known device answers is the job of monitoring, not of the scan |

ARP works only inside one network, because routers don't pass it on. That is why the container is connected directly to the home network and has the right `NET_RAW`, and no other special right.

## Read the result

Open **Devices**. Each entry has an address, and often a manufacturer. That comes from the first half of the MAC address, which is assigned to companies.

- **The number changes from scan to scan.** Mine went 11, 10, 11. Phones sleep and miss a question now and then. One missing answer isn't a fault.
- **No manufacturer** often means a phone. Modern phones invent a MAC address for each Wi-Fi, for privacy.
- **The manufacturer isn't always the brand on the case.** It is often the maker of the network chip.

Now give the devices names, and mark the ones you know as trusted. This takes a few minutes, but it is what makes a later "new device" worth reading.

## Switch on monitoring

1. Open **Settings**, and find **Monitoring**.
2. Switch on **Check my devices and services**.
3. Keep 60 seconds between checks and 3 failures in a row, and choose **Save monitoring**.

Every device with a known address now gets a ping and an ARP request each minute. It counts as online if either is answered, so a device that ignores pings doesn't look broken.

**Why three failures:** a single lost packet is normal, above all on Wi-Fi. Three in a row, about three minutes, usually mean a real problem. A lower number reports faster, but also wrongly more often.

For devices that come and go, such as phones, monitoring can be switched off on the device's page.

## Add the services that matter

A device can answer a ping while the program on it has crashed. Open **Services** and **Add service** to check what you actually use:

| Type | It proves |
|---|---|
| Web page | The page answers, not only the machine |
| Port | A program accepts connections |
| DNS | Names are really being looked up. If this fails, "the internet is down" for every device, although the connection works |

## What it can't tell you

- **It doesn't send me messages yet.** Version 0.9.0 can, but I haven't set that up on my server. I'll describe it here once it works.
- **It runs on the server it watches.** If the server or the router fails, no message can get out. That needs something outside my home that notices the silence, which I'll set up together with the messages.
- **It doesn't show how much data each device uses.** The router would have to report that.
