# Troubleshooting

Problems I've hit, mostly written down for future me.

| Problem | Cause | Fix |
|---|---|---|
| Proxmox installer can't see the SSD | SATA set to "RAID On" in the BIOS | Changed it to AHCI |
| Proxmox came up on 192.168.100.2 | No network cable during install | Reinstalled with it plugged in |
| No DNS in any container | Tailscale took over DNS on the host | [Write-up](incidents.md#dns-went-down-in-every-container) |
| Homarr doesn't trust Proxmox | Proxmox signs its own certificate | [Write-up](incidents.md#homarr-wouldnt-trust-proxmox) |
| Uptime Kuma says `getaddrinfo ENOTFOUND https` | Typo in the URL, so it looked for a server named "https" | Fixed the URL |
| NPM shows its "Congratulations" page | Typo in the hostname | Fixed the entry |
| Locked out of Jellyfin | Forgot the password | "Forgot password" saves a PIN inside the container. Read it with `pct exec` |
| Clock site won't load in the dashboard | The site blocks being embedded | Hosted a page myself in an nginx container |

When something breaks and I have no idea why, I check DNS first.
