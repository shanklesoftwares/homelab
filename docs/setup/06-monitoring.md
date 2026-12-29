# Monitoring

I'd rather get a notification than find out something is down when I go to use it.

## Uptime Kuma

Checks everything once a minute and sends alerts to my phone through ntfy.

| Type | Checks |
|---|---|
| HTTP(S) | Every service's web page |
| DNS | AdGuard can look up an outside domain |
| DNS | A `.home.arpa` name resolves |
| Ping | The internet connection is up |

I added the two DNS checks after [DNS went down](../operations/incidents.md#dns-went-down-in-every-container) and nothing told me.

A few services use self-signed certificates, so those checks ignore certificate errors for now. That goes away once [HTTPS](../plans/private-ca.md) is done.

## Homarr

The dashboard. It pulls live info from Proxmox, AdGuard, Jellyfin and Speedtest Tracker.

For Proxmox I made an API token with the read-only PVEAuditor role. A dashboard has no reason to hold the root login.

## Speedtest Tracker

Runs a speed test every few hours and keeps the results, which is handy if I ever need to show my provider a pattern.
