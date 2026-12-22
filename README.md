# Installing a network dashboard on Proxmox

I'm building a network operations dashboard for my home network: which devices are online, how the connection is doing, and alerts when something breaks. This repository documents how I install it on my [Proxmox home lab](https://github.com/arme-arme/proxmox-homelab), one command at a time, and why each step is there.

> **Status (December 2026):** the guide is written and its commands are tested in a throwaway environment, and I'm now running it on my server. The [results table](#results-on-my-server) shows what has really been done.

## What it becomes

```mermaid
flowchart LR
    PC[My PC] -- HTTPS --> C
    Phone[Phone] -. Tailscale .-> PVE[Proxmox host]
    PVE -. home network .-> C
    subgraph LXC[Unprivileged container: noc]
        C[Caddy: web page and HTTPS] --> B[Backend: login, data, checks]
        B --> D[(SQLite database)]
    end
```

Two Docker containers run inside one Proxmox container (LXC). Only Caddy can be reached from the network.

## The steps

| Step | What you do | Where |
|---|---|---|
| [1. Check the server](docs/01-check-the-server.md) | Pick a number and an address, and make sure there is room | Proxmox shell |
| [2. Create the container](docs/02-create-the-container.md) | A small, separate Debian system | Proxmox shell |
| [3. Install Docker](docs/03-install-docker.md) | From Docker's own package source | Inside the container |
| [4. Start the dashboard](docs/04-start-the-dashboard.md) | Copy the files, make the secret key, create the account | PC, Proxmox, container |
| [5. Certificate and remote access](docs/05-certificate-and-remote-access.md) | Remove the browser warning, reach it over Tailscale | PC, Proxmox |
| [6. Prove that it works](docs/06-prove-it.md) | Test the security and a restart instead of trusting them | PC, container |
| [7. Backups, updates and undo](docs/07-look-after-it.md) | Keep it healthy, go back, or remove it | Proxmox shell |
| [8. First scan and monitoring](docs/08-first-scan-and-monitoring.md) | Find the devices at home and watch whether they answer | Browser |
| [9. Messages and heartbeat](docs/09-messages-and-heartbeat.md) | Hear about a problem on the phone, even if the server itself fails | Browser, phone |
| [10. Connect Proxmox, read-only](docs/10-connect-proxmox.md) | See the server and its containers in the dashboard | Proxmox shell, browser |
| [11. Connect Tailscale, read-only](docs/11-connect-tailscale.md) | See the devices and routes of your Tailscale network | Browser |
| [12. Protect the other logins](docs/12-protect-the-logins.md) | A second factor for Proxmox, and a password for the start page | Browser, phone |
| [13. Connect AdGuard Home](docs/13-connect-adguard-home.md) | See how many DNS queries are made and blocked | Browser |

Plan about an hour. Steps 1 to 4 have to be done in order.

## How to read the commands

- **Every block says where it runs.** The Proxmox shell and the inside of the container look almost the same, so check the name before the `#`: `root@pve` is the host, `root@noc` is the container.
- **Values to replace** are at the top of step 1. The addresses here (`192.0.2.…`) are reserved for documentation and work nowhere.
- **After each block** is what you should see. If you see something else, stop there. Going on usually hides the cause.

## Security decisions

| Decision | Why |
|---|---|
| Its own container | A break-in or a mistake stays apart from the Proxmox host and the other services |
| Unprivileged | "root" inside the container is an ordinary user without rights on the host |
| No open router ports | The login page shouldn't be reachable from the internet |
| HTTPS at home too | Otherwise the password would cross the network readable |
| Backend listens on `127.0.0.1` only | Nobody can go around Caddy |
| No password for root in the container | There is nothing to guess. The way in is through the Proxmox host |
| Real addresses, keys and accounts left out of this repository | It is public |

## Results on my server

| Step | Result |
|---|---|
| 2 | The first try failed because of a [template for the wrong processor](docs/02-create-the-container.md#what-went-wrong-on-my-server). The command is corrected |
| 1 to 4 | Done on 22 December 2026. The website works |
| 5 | Done. Remote access needed no change, because Tailscale already passed on my home network |
| 6 | Done. The backend answers only inside the container, isn't root and can't change its program. Both parts came back by themselves after a restart. The container used 189 MB of its 1.5 GB of memory and 1.4 GB of disk |
| 7 | Updated three times on the same day, the last time straight to version 0.9.0, which skipped several versions in between. Each time the new version made a backup, converted the database and started in about 5 seconds. Making and deleting snapshots works, and there is one from right before the last update. A Proxmox backup to the external disk took 26 seconds and 538 MB, while the dashboard kept running. A backup every night at 04:00 is set up, but hasn't run yet. **Not tested with this container:** going back to a snapshot, and restoring the Proxmox backup |
| 8 | Done. Three scans, 5 minutes apart, got 11, 10 and 11 answers and found 11 devices, none of them twice. Scans now run every 30 minutes, and monitoring is on |
| 9 | Done, after a first try without a [saved topic](docs/09-messages-and-heartbeat.md#what-went-wrong-on-my-server). A container was shut down as a test: the offline message came after 6 minutes, and the online message within about a minute of starting it again. With only the dashboard's backend stopped, the heartbeat service warned my phone too. **Not tested:** a failure of the router, the internet connection or the whole server |
| 10 | Connected. The dashboard lists all five containers of the server |
| 11 | Connected |
| 12 | Done. Proxmox asks for the second factor, tested in a private window. Homepage asks for its password. **Not tested:** a login with a recovery key, and removing the second factor in the shell |
| 13 | Connected, and the first reading worked |

With all three systems connected and version 0.9.0 running for 5 hours, none of the 16 background jobs had failed once. The database was 5.3 MB, and 13.1 GB of the disk were free.

## What was tested before

Most commands were run automatically, exactly as written here, in a real unprivileged Debian 13 container with Docker inside. The Proxmox commands (`pct`, `pveam` and so on) were replaced by stand-ins, so a real Proxmox host can still behave differently.

The riskiest part was also tried on my own server, with Proxmox 9.3.1: Docker and the dashboard's backend ran in a temporary unprivileged container with the same `nesting` and `keyctl` settings. That container has been deleted again.

| Tested this way | Not tested |
|---|---|
| Steps 1 to 4 in the Proxmox shell and the container | Everything in PowerShell |
| Exporting the certificate | Trusting it in Windows, and Tailscale |
| The checks in step 6, including the restart | Creating the account in the browser as part of this guide |
| Making a dashboard backup, updating with monitoring switched on, and going back to the snapshot. Devices, settings and login stayed the same both times | Going back to a snapshot on a real Proxmox host, `vzdump`, updating Docker, and removing everything |

Restoring a dashboard backup and resetting the password are tested separately, with the same commands, in the dashboard's own tests.

## How I used AI

The dashboard, these pages and the tests were written with an AI assistant, Claude Code. I decide what gets built and run the installation on the server myself. I'm using it to learn how each part works, and to be able to explain it.

The dashboard's source code is private for now, so the install package in step 4 can only be downloaded by me. The rest of the guide applies to any Docker Compose project in an LXC.
