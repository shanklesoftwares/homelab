# OPNsense firewall

## The hardware

**Lanner NCA-1031.** A small network appliance made for firewalls. It was running pfSense in a business before I got it. I replaced that with a clean OPNsense install.

**Luxul XMS-1010P.** Managed switch behind it. This is where the VLANs get split out to ports.

## Where it sits

The WAN port goes to the Xfinity gateway and the LAN port goes to the Luxul.

That means double NAT, which isn't ideal. But it keeps the lab completely separate. If I lock myself out of OPNsense, the house still has internet.

## VLANs and rules

| From | Internet | Lab | IoT | Guest | Home network |
|---|---|---|---|---|---|
| Lab (10) | Yes | Yes | No | No | No |
| IoT (20) | Yes | No | Yes | No | No |
| Guest (30) | Yes | No | No | Yes | No |

Everything between VLANs is blocked unless a rule allows it.

The home network column needs its own block rule. From OPNsense's side my home network is out the WAN port, so "allow internet" would let the lab reach it too.

## Testing

I tested the rules from the VLANs themselves. Checking that things get blocked matters more than checking that they work, because a rule that's too open doesn't look broken. The steps are in the [runbooks](../operations/runbooks.md#check-vlan-rules).

## Next: protecting the whole house

I started behind the gateway so I could learn without risk. Eventually I want OPNsense protecting everything.

1. Get a Wi-Fi access point. Putting the Xfinity gateway in bridge mode turns off its Wi-Fi, so this has to come first
2. Export the OPNsense config as a backup
3. Put the gateway in bridge mode and connect it to the WAN port
4. Add a Home network in OPNsense with the address range the gateway used to hand out, so the servers can keep their addresses. This has to wait until after step 3, or the WAN and Home sides would overlap
5. Move the home switch behind the firewall
6. Check internet, DNS, Tailscale and backups. If it goes badly, turn bridge mode off and put the cables back

This also gets rid of the double NAT. And with OPNsense handling DHCP, I can finally reserve addresses and point every device at AdGuard.

## Worth remembering

- The switch and the firewall have to agree on VLAN tags. The link between them carries all the VLANs tagged. Ports for regular devices are untagged in one VLAN
- Rule order matters. OPNsense stops at the first match, so blocks go above the general allow
