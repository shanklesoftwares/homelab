# Hardware

Nearly all of the big pieces are used. The goal was to learn on real gear without spending much.

## Servers

| Device | Specs | Role |
|---|---|---|
| Dell OptiPlex 7050 Micro | i5-7500T, 16GB RAM, 256GB SSD | Proxmox node 1 |
| Intel NUC, 10th gen | 8GB RAM, SSD | Proxmox node 2 |
| Dell OptiPlex 3040 mini tower | i5-6500, 8GB RAM, boot SSD, two mirrored 4TB drives | NAS |
| Threadripper 2920X desktop | 12 cores | Off by default |

## Network gear

| Device | Type | Role |
|---|---|---|
| Lanner NCA-1031 | x86 firewall appliance, several gigabit ports | OPNsense |
| Luxul XMS-1010P | 10-port managed switch, 8 PoE+ ports | Lab switch |
| TP-Link TL-SG108E | 8-port managed switch | Home switch |
| Netgear | Unmanaged switch | Spare ports |

## Why each piece

**OptiPlex 7050 Micro.** The one that's always on. The low-power CPU makes it cheap to leave running.

**Intel NUC.** I needed a second machine to learn clustering and moving containers around.

**OptiPlex 3040.** The small PCs have no room for 3.5" drives, so the NAS had to be a tower. The SSD only holds the operating system, which leaves both big drives free for data.

**Lanner NCA-1031.** A regular mini PC has one network port, and a firewall needs at least two: one facing the internet (WAN) and one facing my network (LAN). This has several built in.

**Luxul XMS-1010P.** Managed, so I can assign ports to VLANs. The PoE+ ports can also power an access point or camera over the network cable later.

**TP-Link TL-SG108E.** Ties the home side together. Also managed, so VLANs can come to this side eventually.

**Netgear.** Unmanaged, so it treats everything plugged into it as one network. Good for extra ports, not for VLAN work.
