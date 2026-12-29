# Reverse proxy

I got tired of remembering IPs and ports. Now I type `jellyfin.home.arpa` instead.

![What happens when I open jellyfin.home.arpa](../diagrams/request-path.png)

1. AdGuard has one wildcard rule that sends every `*.home.arpa` name to Nginx Proxy Manager (NPM)
2. NPM checks which name was asked for and passes the request to the right container and port

`home.arpa` is reserved for home networks (RFC 8375), so it can't clash with a real website.

Names set up so far: proxmox, adguard, jellyfin, homarr, uptime, speedtest, budget, mealie, npm.

## Things to know

- **The NPM "Congratulations" page** means the request got to NPM but no entry matches that name. For me it's been a typo every time
- **Proxmox needs `https`** as the forwarding scheme, on port 8006. With `http` it fails
- **Keep NPM's own IP bookmarked.** If NPM breaks, so do all the names, including its own

## Quick check

```bash
nslookup jellyfin.home.arpa    # should return NPM's address
```

These are still plain HTTP. HTTPS is [planned](../plans/private-ca.md).
