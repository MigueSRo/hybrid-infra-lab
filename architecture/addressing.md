# Addressing plan

Data center block: **`10.50.0.0/20`**, split into `/25` subnets.

| VLAN | Name | Subnet | Gateway | Key hosts |
|---|---|---|---|---|
| 1601 | DC_Proxmox_Mgmt | 10.50.0.0/25 | 10.50.0.1 | NODE1 .11, NODE2 .12, NODE3 .13 |
| 1602 | DC_Replication | 10.50.0.128/25 | â€” | NODE1 .131, NODE2 .132, NODE3 .133 |
| 1610 | DC_DDI | 10.50.1.0/25 | 10.50.1.1 | Authoritative .10, Recursor .11, DHCP .12 |
| 1611 | DC_Monitoring | 10.50.1.128/25 | 10.50.1.129 | Grafana .135, Prometheus .140 |
| 1612 | DC_LogCollector | 10.50.2.0/25 | 10.50.2.1 | â€” |
| 1630 | DC_EVENG | 10.50.3.0/25 | 10.50.3.1 | EVE-NG .10 |
| 1640 | DC_RemoteAdmin | 10.50.4.0/25 | 10.50.4.1 | NetBird routing peer .10 |
| 1641 | DC_AppPublish | 10.50.4.128/25 | 10.50.4.129 | cloudflared .140 |

Outside the DC block:

| Segment | Subnet | Purpose |
|---|---|---|
| Interco (VLAN 400) | 172.20.40.0/30 | UCG-Ultra to OPNsense P2P |
| Network management | 172.20.50.0/24 | Firewall management interface |

<!-- TODO (Ale): add VLANs 1620 and 1631 with their real names/subnets, or remove these comments if they are not in use. -->

## Naming

| Pattern | Example | Meaning |
|---|---|---|
| `DC-<ROLE><NN>` | `DC-PROM01`, `DC-NBRP01` | Data center workload |
| `DC-PVE-NODE<N>` | `DC-PVE-NODE2` | Hypervisor |
| `H_*` | `H_DC_NBRP01` | OPNsense host alias |
| `P_*` | `P_Proxmox_GUI` | OPNsense port alias |

## DNS zones

| Zone | Contents | Visibility |
|---|---|---|
| `dc.example.com` | Services and applications | Internal only (PowerDNS) |
| `pxm.example.com` | Proxmox nodes | Internal only (PowerDNS) |
| `fw.example.com` | Firewall | Internal only (PowerDNS) |
| `example.com` (everything else) | Published apps | Public (Cloudflare) |

Rationale: [ADR-002](../decisions/ADR-002-internal-dns-subzones.md)
