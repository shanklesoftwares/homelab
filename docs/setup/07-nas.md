# NAS

Proxmox was saving its backups on the same SSD as the containers. One dead drive would have taken out everything. The NAS gives the backups somewhere else to live.

## The build

- Dell OptiPlex 3040 mini tower
- Small SSD for the operating system
- Two 4TB hard drives for data
- OpenMediaVault

I went with OpenMediaVault over TrueNAS because it's lighter, and this machine has 8GB of RAM.

## Checking used drives

The hard drives are used, so I didn't trust them until I'd looked at them:

1. Read the SMART data on both with HDDScan. They came back at 91 and 94, above my cutoff of 90
2. Wiped and reformatted both, so nothing was left over from the previous owner
3. Set them up as a mirror, formatted ext4

They could still fail without warning, which is why they're mirrored.

## Setup

1. Installed OpenMediaVault on the SSD
2. Mirrored the two drives (RAID 1), so either one can fail without losing data
3. Shared a folder over NFS
4. Added it in Proxmox as backup storage and pointed the nightly job at it
5. Restored a container from it to prove it works

## Two things worth knowing

**A mirror isn't a backup.** It protects against a dead drive. It doesn't protect against deleting something by accident or ransomware, because the mistake gets mirrored too. Anything I can't replace still needs a copy somewhere else.

**SAS and SATA aren't the same.** A lot of cheap used enterprise drives are SAS, which won't plug into a regular desktop, and sellers don't always label them right. The label and the connector tell you: SATA has a gap between the power and data sections, SAS doesn't.
