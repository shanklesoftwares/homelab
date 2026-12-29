# Incidents

The two problems that took real digging. Smaller ones are in [troubleshooting](troubleshooting.md).

## DNS went down in every container

**What I saw.** Speedtest Tracker started failing. I figured it was the app, but other containers couldn't look up names either. They could still ping an IP address, so the network was fine and DNS wasn't.

**What caused it.** I'd just installed Tailscale on the Proxmox host. Tailscale rewrote the host's `/etc/resolv.conf` to use its own DNS server, `100.100.100.100`. My containers copy their DNS settings from the host, so they got that address too, and they can't reach it.

I also found `search 1.1.1.1` in there. That one was me. I'd typed a DNS server into the "DNS domain" box in Proxmox.

**How I fixed it.**

1. Stopped Tailscale from managing DNS on the host: `tailscale set --accept-dns=false`
2. Set the host's DNS servers in Proxmox and cleared the domain box
3. Left the containers on "use host settings" and rebooted

**What I changed after.** Uptime Kuma now checks DNS directly, so I'd hear about it. And whenever I change networking on the host, I test DNS from inside a container before I call it done.

## Homarr wouldn't trust Proxmox

**What I saw.** The dashboard couldn't connect to Proxmox because of a certificate error.

**What caused it.** Proxmox signs its own certificate, and Homarr had no reason to trust it. The fix is to give Homarr the Proxmox root certificate. I copied it out of the web shell and pasted it in, and that failed too. The paste had changed the text.

**How I fixed it.** Copied the certificate as a file and checked it before uploading:

```bash
scp root@<proxmox>:/etc/pve/pve-root-ca.pem .
openssl x509 -in pve-root-ca.pem -noout -subject
```

I could have turned certificate checking off and been done in a minute, but then the check is pointless.

**What I changed after.** I move certificates as files now, never by copy and paste.
