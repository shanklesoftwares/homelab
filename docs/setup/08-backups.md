# Backups

## Setup

Proxmox backs up every container daily at 3 AM to the [NAS](07-nas.md):

- Mode: snapshot, so containers keep running during the backup
- Compression: ZSTD
- Retention: keeps the last 3

![Backup path](../diagrams/backups.png)

## The weak spot I fixed

At first, backups were saved on the same SSD as the containers. If that drive died, the containers and their backups would have gone with it. That only protected me from my own mistakes, not from hardware failure.

Now they're on a separate machine with two mirrored drives. The Proxmox host can die completely and the backups are still there.

## Testing restores

I restored a container from the NAS to make sure they work. The steps are in the [runbooks](../operations/runbooks.md#restore-a-container).

## Where I am on 3-2-1

The usual rule is three copies of anything important, on two kinds of storage, with one offsite.

| Copy | Where | Status |
|---|---|---|
| 1 | Live data on Proxmox | Done |
| 2 | Nightly backup on the NAS | Done |
| 3 | Offsite copy of anything I can't replace | Not started |
