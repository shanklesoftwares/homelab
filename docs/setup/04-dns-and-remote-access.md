# DNS and remote access

I wanted ads blocked on my devices at home and away, and a way to reach the lab from anywhere without opening ports on the router.

## AdGuard Home

Runs in its own container with a static IP. The Xfinity gateway won't let me change the DNS server it hands out, so I set AdGuard by hand on my laptop and phone.

It also answers for my local names. Anything ending in `.home.arpa` goes to the [reverse proxy](05-reverse-proxy.md).

## Tailscale

Tailscale runs on the Proxmox host and shares my whole home network with my other devices (a "subnet route"). That means I only install it once on the server side, not in every container.

I pointed Tailscale's DNS at AdGuard and turned on "Override DNS". Now my phone gets ad blocking on cellular too.

One setting matters a lot:

```bash
tailscale set --accept-dns=false
```

Without it, Tailscale takes over DNS on the Proxmox host and every container breaks. I found that out the hard way. The full story is in [incidents](../operations/incidents.md#dns-went-down-in-every-container).

## Quick checks

```bash
pct exec <id> -- cat /etc/resolv.conf
pct exec <id> -- ping -c 3 google.com
```
