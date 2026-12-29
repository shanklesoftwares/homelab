# Proxmox cluster

## The nodes

| Node | Hardware |
|---|---|
| 1 | Dell OptiPlex 7050 Micro, 16GB RAM |
| 2 | Intel NUC, 10th gen, 8GB RAM |

## Setup

1. Installed Proxmox on the NUC
2. Connected it to the home switch with a static IP, since both nodes need to be on the same network
3. Turned Corosync back on for the first node. I'd disabled it early on because a single machine doesn't need it
4. Created the cluster on the first node and joined the NUC to it. The joining node has to be empty, so the new machine joins the old one and not the other way around
5. Moved a container over to the NUC to test migration

## What it gets me

- Both machines show up in one web UI
- I can move a container off a node before working on it
- More room to run things

LXC containers can't move while running the way VMs can. Proxmox stops the container, moves it and starts it again, so there's a short outage.

## Known limitation

Two nodes is an awkward number. The cluster needs a majority of votes to make changes, and with two nodes a majority is both of them. If one goes down, containers already running on the other keep going, but I can't start or change anything until it's back or I step in.

The fix is a third vote. That can be a small tie-breaker called a QDevice instead of a whole third server. It's on the [roadmap](../plans/roadmap.md).
