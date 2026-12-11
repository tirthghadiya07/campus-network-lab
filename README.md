# Campus Network Lab — VLANs, OSPF, DHCP, NAT Overload

Built in Cisco Packet Tracer. 3 VLANs trunked into a router-on-a-stick, OSPF area 0 across 3 routers, DHCP per VLAN, and NAT overload (PAT) out to a simulated internet.

## Topology

```
PC0/PC1/PC2 (VLAN 10/20/30) → Switch (trunk) → R1 (router-on-a-stick, DHCP)
→ R2 → R3 (NAT overload) → ISP router → Server (fake internet)
```

## Addressing

| Link | Network |
|---|---|
| VLAN 10 / 20 / 30 | 192.168.10.0/24, .20.0/24, .30.0/24 |
| R1 ↔ R2 | 10.0.12.0/30 |
| R2 ↔ R3 | 10.0.23.0/30 |
| R3 ↔ ISP (outside) | 203.0.113.0/30 |
| ISP ↔ Server (fake internet) | 198.51.100.0/24 |

## What's in this repo

- `configs/` — full running-config command sets per device
- `screenshots/` — proof of OSPF neighbors, DHCP leases, and NAT translations
- This README

## Bugs hit and fixed

1. **Subnet overlap**: gave the ISP router two interfaces on the same /24. Fixed by giving the ISP↔Server link its own network.
2. **Missing OSPF neighbor**: R2's `network 10.0.23.0 0.0.0.3 area 0` line was silently dropped mid-paste after an unrelated error interrupted the session. Found with `show running-config | section ospf`.
3. **NAT translations succeeding but ping still failing**: the fake-internet server's static IP had a typo (`192.51.100.100` instead of `198.51.100.100`) — a different network entirely.

## Verification

- `show ip ospf neighbor` — all 3 routers see each other, state `FULL`
- DHCP: each PC pulls an address in its own VLAN's pool
- `show ip nat translations` — all three VLANs' private IPs mapped to one public IP, distinguished by port (proof of PAT/overload)
