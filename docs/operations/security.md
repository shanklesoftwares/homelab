# Security decisions

| Decision | Why |
|---|---|
| No ports forwarded | Remote access is Tailscale only, so nothing here can be reached from the public internet |
| 2FA on Proxmox | That login controls everything else |
| Read-only API token for the dashboard | Homarr only needs to read status. It gets the PVEAuditor role, not root |
| Trusted the Proxmox CA instead of skipping the check | Turning off certificate checks would have been faster, but then the dashboard would accept any certificate |
| Lab behind its own firewall | Test machines can't reach the house |
| IoT and Guest on their own VLANs | Smart devices don't get many updates, so they shouldn't be able to see anything else |
| Default deny between VLANs | Anything allowed is there because I added a rule for it |
| Backups on a separate machine | One dead server doesn't take the backups with it |
| Wiped the used drives | Clears out whatever the last owner left |
| Different password for every service | One leak doesn't open everything |

## Not done yet

- Internal sites still use plain HTTP or self-signed certificates. The [private CA](../plans/private-ca.md) fixes that
- No offsite backup
- No UPS, so a power cut is a hard shutdown
