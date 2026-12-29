# Installing Proxmox

I had one free PC and wanted to run a lot of small services on it. Proxmox lets each app have its own container, so if one breaks it doesn't take the others down.

## Install

1. Flashed the Proxmox VE 9 ISO to a USB stick with Rufus
2. In the BIOS, switched SATA from "RAID On" to AHCI
3. Installed to the SSD **with the network cable plugged in**
4. Ran the community post-install script. It switches to the no-subscription repo and turns off the cluster services, which a single machine doesn't need
5. Turned on two-factor login for root

Steps 2 and 3 are there because I got both wrong the first time.

**The installer couldn't see the SSD.** With SATA set to "RAID On", Linux doesn't see the disk. AHCI fixed it.

**It came up on the wrong network.** With no cable plugged in, the installer fell back to 192.168.100.2, which isn't my network, so I couldn't open the web page. You can fix that by editing `/etc/network/interfaces` and `/etc/hosts`, but nothing was on it yet, so I reinstalled.

## Quick checks

```bash
ip a          # vmbr0 has an address on my network
apt update    # repos work
pct list      # containers, once there are some
```

The web page is on port 8006, over HTTPS.
