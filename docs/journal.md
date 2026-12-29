# Build journal

What I worked on and when.

## November 2026

**Nov 23**
- Got a used Dell OptiPlex 7050 Micro
- Found out it had 16GB of RAM, not 8GB like I thought
- Installed Proxmox VE. Had to reinstall once because I didn't have the network cable plugged in the first time
- Ran the community post-install script (no-subscription repo, HA disabled since it's one node)
- Set up Tailscale for remote access and AdGuard Home for DNS filtering
- Turned on 2FA for the Proxmox login
- Set up nightly backups

**Nov 24**
- Installed Jellyfin and got hardware transcoding working
- Installed Homarr and connected it to Proxmox, AdGuard and Jellyfin. The Proxmox connection fought me over [certificates](operations/incidents.md#homarr-wouldnt-trust-proxmox)
- Installed Uptime Kuma and set up phone alerts
- Installed Speedtest Tracker

**Nov 25**
- Speedtest Tracker couldn't reach the internet. Turned out Tailscale had [broken DNS](operations/incidents.md#dns-went-down-in-every-container) for every container
- Pointed Tailscale DNS at AdGuard so ad blocking works on my phone away from home
- Installed Nginx Proxy Manager and set up `.home.arpa` names for every service
- Installed Actual Budget and Mealie
- Set up a small nginx container to host a clock page for the dashboard

**Nov 26**
- Chased an NPM problem that turned out to be a typo in a hostname
- Started reading up on HTTPS for internal services

## December 2026

**Dec 24**
- Started planning storage. Backups were on the same SSD as everything else, which was the biggest weak spot
- Won a Dell OptiPlex 3040 mini tower at auction to use as the NAS

**Dec 25**
- Found out while shopping that a lot of cheap enterprise drives are SAS, not SATA (see [NAS](setup/07-nas.md))
- Ordered the drives, brackets, SATA cables and network cables
- Found a local seller with old business network gear

**Dec 26**
- Agreed on a deal for the Lanner firewall, the Luxul switch and a spare unmanaged switch
- Added a 10th gen Intel NUC to become a second Proxmox node

**By Dec 29**
- Health checked, wiped and mirrored the NAS drives, and installed OpenMediaVault
- Moved the Proxmox backups to the NAS and restored one to test it
- Installed OPNsense on the Lanner, set up the VLANs and tested the rules between them
- Joined the NUC to Proxmox as a second node and moved a container to it

**Up next:** see the [roadmap](plans/roadmap.md).
