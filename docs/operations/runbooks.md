# Runbooks

Steps for things I don't do often enough to remember. `<id>` is the container number.

## Restore a container

Restore to a new number first. That way the original isn't touched until I know the backup is good.

1. Proxmox > NAS storage > Backups, pick the backup, **Restore**
2. Give it an unused container ID and leave "Start after restore" off
3. Change its IP before starting it, or it'll conflict with the original
4. Start it and check the app loads
5. Delete the test copy

From the shell:

```bash
pvesm list <nas-storage>
pct restore <new-id> <backup-volume> --storage <target-storage>
```

## Replace a failed NAS drive

1. Find out which drive it is. Match the serial number, not just the letter

```bash
cat /proc/mdstat
smartctl -i /dev/sdX
```

2. Shut down and swap it
3. In OpenMediaVault, wipe the new drive and add it to the array with **Recover**
4. Watch the rebuild with `cat /proc/mdstat`. Avoid heavy use until it's finished, since there's only one good copy

## Move a container to the other node

```bash
pct migrate <id> <node> --restart
```

Or right-click the container > **Migrate**. It'll be down for a bit while it moves.

If the container uses hardware on its node, like Jellyfin with the Intel GPU, check the other node has it first.

## Check cluster health

```bash
pvecm status
```

Look for `Quorate: Yes` and both nodes listed.

## Update Proxmox

One node at a time.

1. Make sure last night's backup worked
2. Move anything important to the other node
3. `apt update && apt full-upgrade`
4. Reboot if there's a new kernel
5. Check `pvecm status`, then do the other node

## Check VLAN rules

Plug a laptop into a port on each VLAN and try:

| Test | Lab | IoT | Guest |
|---|---|---|---|
| Gets an address in the right range | Yes | Yes | Yes |
| Opens a website | Yes | Yes | Yes |
| Pings a device on another VLAN | No | No | No |
| Opens the Proxmox login page | No | No | No |

If something is blocked that shouldn't be, look at Firewall > Log Files > Live View in OPNsense while trying it again.

## Something is down

1. Can I ping an IP but not a name? It's DNS. Start with AdGuard
2. Is it one service or all of them? If it's all of them, look for what they share
3. Does it work by IP and port but not by name? It's the reverse proxy
