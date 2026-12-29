# homelab

My home lab. It started in November 2026 with a used Dell OptiPlex Micro, and it has grown one used part at a time into a two-node Proxmox cluster with a NAS, a dedicated firewall and VLANs.

I don't come from an IT background. I'm teaching myself by running things I actually use, breaking them, and writing down how I fixed them. I'm studying for CompTIA Network+ at the same time.

## At a glance

| Area | What's running |
|---|---|
| Virtualization | Two-node Proxmox VE cluster, 9 LXC containers |
| Storage | OpenMediaVault NAS, two mirrored drives |
| Backups | Nightly to the NAS, restore tested |
| Firewall | OPNsense on a dedicated appliance, separate lab network |
| VLANs | Lab, IoT and Guest, with rules tested between them |
| DNS | AdGuard Home for ad blocking and local names |
| Remote access | Tailscale, no ports open to the internet |
| Monitoring | Uptime Kuma with alerts to my phone |

## How it's laid out

![Network layout](docs/diagrams/network.png)

The house and the lab are separate networks. The **home network** runs the services I use every day. The **lab network** sits behind its own firewall so I can break things without taking down the house. Black cables are home, green cables are lab. More in [network](docs/setup/02-network.md).

## Hardware and what it does

Most of this was bought used on eBay and Facebook Marketplace. More in [hardware](docs/setup/01-hardware.md).

| Device | What it does |
|---|---|
| Dell OptiPlex 7050 Micro | First Proxmox node, on 24/7 |
| Intel NUC, 10th gen | Second Proxmox node, for clustering and moving containers between machines |
| Dell OptiPlex 3040 mini tower | NAS running OpenMediaVault. Holds the Proxmox backups |
| Lanner NCA-1031 | Firewall appliance running OPNsense. Separates the lab from the house and routes between VLANs |
| Luxul XMS-1010P | Managed PoE+ switch on the lab side. Splits the VLANs out to ports |
| TP-Link TL-SG108E | Managed switch on the home side. Connects the gateway, both Proxmox nodes and the NAS |
| Netgear unmanaged switch | Spare ports. Stays out of the VLAN setup since it can't be configured for them |
| Threadripper 2920X desktop | My main tower. Off by default because of the power draw, planned for heavier jobs later |
| Xfinity gateway | Internet connection and house Wi-Fi |

## Services

All of these are LXC containers on Proxmox.

| Service | Why I run it |
|---|---|
| AdGuard Home | Ad and tracker blocking, plus local DNS |
| Nginx Proxy Manager | Reverse proxy so services have names instead of IP:port |
| Jellyfin | Media server with Intel Quick Sync hardware transcoding |
| Homarr | Dashboard pulling live status from Proxmox, AdGuard and Jellyfin APIs |
| Uptime Kuma | Monitors every service and sends alerts to my phone with ntfy |
| Speedtest Tracker | Logs internet speed every few hours |
| Actual Budget | Self-hosted budgeting |
| Mealie | Recipe manager |
| Debian + nginx | Hosts small static pages for the dashboard |

## Documentation

**Setup**
1. [Hardware](docs/setup/01-hardware.md)
2. [Network and VLANs](docs/setup/02-network.md)
3. [Proxmox](docs/setup/03-proxmox.md)
4. [DNS and remote access](docs/setup/04-dns-and-remote-access.md)
5. [Reverse proxy](docs/setup/05-reverse-proxy.md)
6. [Monitoring](docs/setup/06-monitoring.md)
7. [NAS](docs/setup/07-nas.md)
8. [Backups](docs/setup/08-backups.md)
9. [Firewall](docs/setup/09-firewall.md)
10. [Cluster](docs/setup/10-cluster.md)

**Operations**
- [Runbooks](docs/operations/runbooks.md): restores, failed drives, updates, VLAN checks
- [Troubleshooting](docs/operations/troubleshooting.md): every problem so far and the fix
- [Incidents](docs/operations/incidents.md): the two that took real digging
- [Security](docs/operations/security.md): what I locked down and why

**Plans**
- [Roadmap](docs/plans/roadmap.md)
- [HTTPS with a private CA](docs/plans/private-ca.md)

There's also a [journal](docs/journal.md) of what I did and when.

Device addresses, passwords and keys aren't in this repo.
