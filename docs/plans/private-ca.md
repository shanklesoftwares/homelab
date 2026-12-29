# HTTPS with a private CA

Not done yet. This is the plan, with the exact steps.

## The problem

Every service in the lab has a friendly name like `jellyfin.home.arpa`, but they're served over plain HTTP or with self-signed certificates. That means browser warnings, an app that only works if I click through them, and a monitor in Uptime Kuma that has TLS verification turned off. I'd like it done properly.

Public certificate authorities (like Let's Encrypt) can't issue certificates for `home.arpa`, because it isn't a public domain. So the fix is my own small certificate authority.

## The design

```
Homelab Root CA  (private key stays on the server, passphrase protected, 10 years)
      │ signs
      ▼
*.home.arpa  (one wildcard leaf certificate, 397 days)
      │ installed in
      ▼
Nginx Proxy Manager, used by every proxy host
```

- **One root, one wildcard leaf.** Every app already goes through Nginx Proxy Manager, so one certificate covers all of them.
- **The root CA private key never leaves the server.** Only the public root certificate (`rootCA.crt`) is copied to devices.
- **The certificate lasts 397 days.** Apple won't accept private ones longer than 825 days. A bit over a year is well under that and easy to remember.
- **It needs the right extensions.** Modern browsers ignore the Common Name and only read the Subject Alternative Name (SAN). Apple also requires the `serverAuth` Extended Key Usage. Missing either one gets you a warning even with a trusted root.

## Steps

### 1. Make a private working folder on the server

```bash
mkdir -p /root/homelab-ca && chmod 700 /root/homelab-ca
cd /root/homelab-ca
```

### 2. Create the root CA

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 \
  -keyout rootCA.key -out rootCA.crt \
  -subj "/CN=Homelab Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
chmod 600 rootCA.key
```

OpenSSL asks for a passphrase for `rootCA.key`. It goes in the password manager, not in a file.

### 3. Create the wildcard key and signing request

```bash
openssl req -new -newkey rsa:2048 -nodes \
  -keyout wildcard.home.arpa.key -out wildcard.home.arpa.csr \
  -subj "/CN=*.home.arpa"
chmod 600 wildcard.home.arpa.key
```

### 4. Describe what the certificate is allowed to do

```bash
cat > leaf.ext <<'EOF'
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = DNS:*.home.arpa, DNS:home.arpa
EOF
```

### 5. Sign it with the root

```bash
openssl x509 -req -in wildcard.home.arpa.csr \
  -CA rootCA.crt -CAkey rootCA.key -CAcreateserial \
  -out wildcard.home.arpa.crt -days 397 -sha256 -extfile leaf.ext
```

### 6. Check it before using it

```bash
openssl verify -CAfile rootCA.crt wildcard.home.arpa.crt
openssl x509 -in wildcard.home.arpa.crt -noout -subject -enddate -ext subjectAltName,extendedKeyUsage
```

I want `OK`, the SAN list, `TLS Web Server Authentication`, and an end date about 13 months out.

### 7. Install it in Nginx Proxy Manager

1. Copy `wildcard.home.arpa.crt` and `wildcard.home.arpa.key` to my workstation with `scp`. They go as files: pasting certificates through a web console has corrupted one on me before ([incident](../operations/incidents.md#homarr-wouldnt-trust-proxmox)).
2. NPM > **SSL Certificates** > **Add SSL Certificate** > **Custom**. Upload the key and certificate.
3. For each proxy host: **SSL** tab > pick the certificate > turn on **Force SSL** and **HTTP/2 Support**.
4. Delete the local copies of the leaf key once it's uploaded.

### 8. Trust the root on my devices

Only `rootCA.crt` (the public half) gets copied around.

| Device | How |
|---|---|
| macOS | `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain rootCA.crt` |
| iPhone / iPad | AirDrop the file > Settings > **Profile Downloaded** > Install. Then Settings > General > About > **Certificate Trust Settings** > turn on full trust. |
| Windows | `certutil -addstore -f Root rootCA.crt` (admin prompt) |
| Android | Settings > Security > Encryption & credentials > Install a certificate > **CA certificate** |
| Firefox | Settings > Privacy & Security > Certificates > Import (Firefox has its own store) |

### 9. Clean up the workarounds

- Turn TLS verification back **on** for the HTTPS monitors in Uptime Kuma.
- Add a certificate-expiry notification in Uptime Kuma so renewal isn't left to memory.
- Re-test the dashboard integrations over HTTPS.

## Renewal

Repeat steps 3 to 7 once a year with the same root. The Uptime Kuma expiry alert is the reminder.

## Progress

- [ ] Root CA created
- [ ] Wildcard certificate signed and verified
- [ ] Installed in Nginx Proxy Manager with Force SSL on every host
- [ ] Root trusted on Mac, phone and Windows
- [ ] Uptime Kuma TLS verification back on, expiry alert set
