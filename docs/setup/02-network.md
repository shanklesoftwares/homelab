# Network

![Network layout](../diagrams/network.png)

## Why two networks

I want to learn firewalls and VLANs without risking the internet connection everyone in the house uses. So the lab has its own network behind its own firewall:

- **Home network:** Xfinity gateway > TP-Link switch > both Proxmox nodes and the NAS. These run the services I use every day
- **Lab network:** Xfinity gateway > Lanner (OPNsense) > Luxul switch > VLANs. If I break something here, nothing else notices

Both Proxmox nodes are on the home side on purpose. Cluster nodes have to reach each other directly, and putting one behind the firewall's NAT would break that.

## Physical layout

| Where | What |
|---|---|
| Near the gateway | Gateway, both switches, both Proxmox nodes, firewall |
| TV stand | NAS (better outlet, more room). One long Cat6 run back to the switch |

**Cable colors:** black is home, green is lab. If something stops working I know which side to look at, and I won't unplug the house by accident while messing with the lab.

## VLANs

| VLAN | Name | Purpose |
|---|---|---|
| 10 | Lab | Test machines and anything I'm experimenting with |
| 20 | IoT | Smart devices, kept away from everything else |
| 30 | Guest | Internet only |

OPNsense routes between them and the firewall rules decide what can talk to what. Details in [firewall](09-firewall.md).

## Addressing

The Xfinity gateway won't do DHCP reservations, so anything on the home side that needs a fixed address gets a static IP set on the device itself.

The containers got whatever free address I picked when I made them, so they're scattered around the range. It works, but I have to look things up. This is the scheme I want to move to:

| Range | Used for |
|---|---|
| .1 | Gateway |
| .2 – .9 | Switches and network gear |
| .10 – .19 | Physical servers |
| .20 – .49 | Containers and VMs |
| .100 and up | DHCP for phones, laptops, TVs |
