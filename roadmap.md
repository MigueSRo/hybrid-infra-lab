# Roadmap: security and detection platform

Planned, not built. Nothing here is claimed as implemented elsewhere in this repo.

The lab already has segmentation, a default-deny firewall, zero-trust remote access and availability monitoring. What it lacks is **detection and response**: today a security event leaves no central trace and raises no alert.

The plan adds that capability in four phases, cheapest first. Each phase starts only when the previous one meets its success criterion. Everything fits on NODE2 and NODE3 (~18–22 GB of RAM in total), keeping NODE1 free for EVE-NG.

| Phase | Goal | Components | Approx. RAM |
|---|---|---|---|
| 0 · Preparation | Clean baseline and capacity data | Housekeeping, capacity inventory | — |
| 1 · Visibility | See and log what crosses the firewall | Suricata (IDS), CrowdSec, central syslog, exporters, Alertmanager | ~1 GB |
| 2 · SIEM | Correlate network and host events | Wazuh all-in-one + agents | 8 GB |
| 3 · Identity and trust | SSO with MFA, valid certificates | Authentik, step-ca, Vaultwarden | ~3 GB |
| 4 · Purple team | Attack the lab and verify detection | Kali, vulnerable targets, OpenCanary | 6–8 GB |

## Constraints that shape the design

| Constraint | Impact |
|---|---|
| 3 nodes × 24 GB RAM | Platforms that need a whole node are out |
| NODE1 reserved for EVE-NG | Palo Alto labs need several GB per firewall; nothing new goes there |
| Realtek NICs on OPNsense | Suricata starts in IDS mode; inline IPS relies on netmap, poorly supported on Realtek |
| One NIC per node, already a trunk | No network sensor via port mirroring |
| NetBird Cloud free tier | A self-hosted IdP only integrates with NetBird on paid plans or self-hosted NetBird |
| Single operator | Low operational load, incremental rollout |

## Phase 0 · Preparation

- [ ] Measure real RAM and disk usage on NODE2 and NODE3
- [ ] DHCP: Kea is deployed but not yet serving; finish relay and per-VLAN scopes
- [ ] Interco → management exception rule and its manual NAT rule
- [ ] Make the UCG-Ultra forward `pxm.` and `fw.` to PowerDNS; remove its duplicate local records
- [ ] Tighten EVE-NG web access rules to a more specific source

**Done when:** a capacity inventory per node is documented.

## Phase 1 · Visibility

No new VMs required.

- [ ] Suricata (OPNsense Intrusion Detection) in IDS mode with ET Open rules, starting on the app-publish and interco interfaces
- [ ] CrowdSec plugin on OPNsense for collaborative IP reputation blocking
- [ ] Central syslog into the log-collector segment (OPNsense, Proxmox, DNS, connectors, EVE-NG)
- [ ] `pve-exporter` for cluster metrics and `blackbox_exporter` for active checks (internal DNS, `eve.`, `grafana.`)
- [ ] Alertmanager with a notification channel
- [ ] Alert when `/etc/pve` stops responding or corosync memory diverges between nodes (see [INC-001](incidents/INC-001-pmxcfs-hang.md))

**Done when:** a test scan raises a Suricata alert, and stopping the DNS recursor triggers a notification. A blackbox check would have caught [INC-002](incidents/INC-002-recursor-yaml-tab.md) immediately.

## Phase 2 · SIEM

- [ ] Wazuh all-in-one (indexer, manager, dashboard) on NODE3, in the log-collector segment: 4 vCPU, 8 GB RAM, 50 GB disk
- [ ] Agents on the Proxmox nodes, DNS servers, EVE-NG, remote-access connectors, Prometheus and Grafana (~10 agents)
- [ ] Ingest Suricata alerts from OPNsense via syslog
- [ ] Dashboard reachable only through NetBird; never published via Cloudflare
- [ ] Index retention capped at 90 days, with a disk alert in Prometheus

**Done when:** a change to a monitored file and a Suricata alert show up correlated in Wazuh.

## Phase 3 · Identity and trust

- [ ] New segment `DC_Identity` for the most sensitive assets: if the IdP or the CA is compromised, every SSO-protected console is exposed
- [ ] Authentik (SSO + MFA via OIDC/SAML) integrated with Cloudflare Access, Grafana, Proxmox and Wazuh
- [ ] step-ca as an internal ACME CA: valid certificates for EVE-NG, Proxmox, OPNsense and Grafana
- [ ] Vaultwarden for lab secrets, reachable only through NetBird
- [ ] Local break-glass accounts kept on Proxmox, OPNsense and NetBird so the IdP is not a single point of failure

**Done when:** Grafana and `eve.example.com` log in through SSO + MFA, and EVE-NG and Proxmox load without certificate warnings.

## Phase 4 · Purple team

- [ ] Kali, Metasploitable, DVWA and OpenCanary in the security-lab segment on NODE2
- [ ] Wazuh agents on the targets
- [ ] The segment's only permitted egress is to Wazuh (1514/1515 TCP); everything else blocked and logged

The real deliverable is the loop: run a technique from Kali, check whether Suricata sees it on the network and Wazuh on the host, and tune rules when they do not.

**Done when:** three techniques have been run, each one either detected or documented as a gap with its fix.

## Alternatives rejected

| Option | Why not | Replaced by |
|---|---|---|
| Security Onion standalone | Needs at least 24 GB RAM, 4 cores and 200 GB: a whole node | Suricata on OPNsense + Wazuh |
| Zeek with port mirroring | Each node has one NIC, already a trunk; a sensor needs a dedicated interface | Suricata on the firewall, which already sees all inter-VLAN traffic |
| Suricata IPS from day one | netmap on Realtek is unstable; a failing IPS cuts traffic | IDS first; IPS scoped and tested |
| Graylog or Loki | Duplicates the Wazuh indexer | Wazuh as collector and SIEM |
| Distributed Wazuh | Unnecessary for ~10 agents | All-in-one |

If more hardware joins the lab, Security Onion and Zeek become viable again as a dedicated sensor.

## Optional, later

- NetBox as IPAM/DCIM source of truth, potentially feeding PowerDNS
- Greenbone/OpenVAS for network-side vulnerability scanning
- Velociraptor for endpoint forensics and response
- Proxmox Backup Server, once a dedicated disk is available
- NetBird self-hosted control plane, which also unlocks Authentik integration
- Second DNS recursor

## In parallel

- Full Palo Alto topology in EVE-NG. Can run alongside Phase 1, which uses almost no resources. Phase 2 should wait until the first Palo Alto lab is running and its real RAM usage is known.
