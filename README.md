# hybrid-infra-lab

A small data center built on three mini PCs, run the way a production environment should be run: segmented, default-deny, its own DNS, observability, and zero-trust remote access with no inbound ports open.

This repo documents **what was built, why each design choice was made, and what broke along the way**. The configs are secondary; the reasoning is the point.

> Built and operated by Miguel Alejandro Silva Romero, Senior Network Engineer (DDI / Infoblox SME, 8+ years in enterprise networking).

---

## At a glance

```mermaid

%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Inter, Arial",
    "fontSize": "13px",
    "primaryTextColor": "#1e293b",
    "lineColor": "#64748b",
    "clusterBkg": "#f8fafc",
    "clusterBorder": "#cbd5e1"
  },
  "flowchart": {
    "curve": "basis",
    "nodeSpacing": 45,
    "rankSpacing": 65,
    "padding": 18
  }
}}%%

flowchart LR

    %% EXTERNAL ACCESS
    IN((Internet))

    subgraph ACCESS["01 · External Access & Control"]
        direction TB
        CF["Cloudflare Edge<br/>Access + Tunnel"]
        NB["NetBird<br/>Control Plane"]
    end

    %% NETWORK INFRASTRUCTURE
    subgraph NETWORK["02 · Network Infrastructure"]
        direction LR
        UCG["UniFi UCG-Ultra<br/>Edge Gateway"]
        FW["OPNsense<br/>DC Firewall"]
        SW["MikroTik CRS326<br/>SwOS · 802.1Q Trunk"]

        UCG ---|"VLAN 400 · P2P /30"| FW
        FW ---|"802.1Q Trunk<br/>VLANs 1601–1641"| SW
    end

    %% COMPUTE
    subgraph COMPUTE["03 · Virtualization & Compute"]
        direction TB
        N1["PVE NODE 1<br/>Network Labs"]
        N2["PVE NODE 2<br/>Remote Access Plane"]
        N3["PVE NODE 3<br/>DDI + Monitoring"]
    end

    %% EXTERNAL CONNECTIONS
    IN --- CF
    IN --- NB
    IN --- UCG

    %% SWITCH TO COMPUTE
    SW --- N1
    SW --- N2
    SW --- N3

    %% OVERLAY / TUNNEL CONNECTIONS
    CF -.->|"Outbound Tunnel<br/>cloudflared"| N2
    NB -.->|"WireGuard P2P<br/>Routing Peer"| N2

    %% STYLING
    classDef internet fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95,stroke-width:2px;
    classDef access fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e,stroke-width:1.5px;
    classDef network fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px;
    classDef compute fill:#f1f5f9,stroke:#64748b,color:#1e293b,stroke-width:1.5px;

    class IN internet;
    class CF,NB access;
    class UCG,FW,SW network;
    class N1,N2,N3 compute;

    style ACCESS fill:#f0f9ff,stroke:#7dd3fc,stroke-width:1px
    style NETWORK fill:#f0fdf4,stroke:#86efac,stroke-width:1px
    style COMPUTE fill:#f8fafc,stroke:#cbd5e1,stroke-width:1px

    linkStyle 8,9 stroke:#0ea5e9,stroke-width:2px,stroke-dasharray:5 5

```

| Layer | Implementation |
|---|---|
| Edge | UniFi UCG-Ultra (zone-based firewall) → OPNsense 26.7 over a dedicated /30 P2P link |
| Switching | MikroTik CRS326-24G-2S+RM (SwOS), VLAN trunk to firewall and nodes |
| Compute | 3-node Proxmox VE 9.2 cluster (Ryzen 7 7735HS, 24 GB RAM, 512 GB NVMe each), ZFS local storage |
| Segmentation | `10.50.0.0/20` carved into `/25` per function, VLAN IDs 1601-1641, default-deny per VLAN |
| DDI | PowerDNS Authoritative + PowerDNS Recursor 5, split-horizon internal subzones |
| Resilience | ZFS asynchronous replication (`pvesr`) over a dedicated replication VLAN |
| Observability | Prometheus + Grafana, `node_exporter` on all hypervisors and the firewall |
| Remote access | **Hybrid ZTNA**: NetBird for the admin plane, Cloudflare Tunnel + Access for published apps |
| Labs | EVE-NG Community on Proxmox with nested virtualization (Palo Alto PA-VM, IOL) |

## What this demonstrates

- **Segmentation done properly.** Every function gets its own VLAN and subnet; inter-VLAN traffic is denied unless a rule says otherwise. Rule shadowing was audited and removed.
- **Separated control planes.** Admin access and application publishing use different vendors, different VLANs and different connectors, so losing one does not lock you out of fixing it. → [ADR-001](decisions/ADR-001-hybrid-remote-access.md)
- **DNS as an engineering discipline.** Internal names live in delegated subzones that never touch public DNS. → [ADR-002](decisions/ADR-002-internal-dns-subzones.md)
- **Structured troubleshooting.** Failures are written up as postmortems with evidence, root cause and follow-ups. → [incidents/](incidents/)

## Start here

| If you haveâ€¦ | Read |
|---|---|
| 2 minutes | This page and [the architecture](architecture/overview.md) |
| 10 minutes | [ADR-001: Hybrid remote access](decisions/ADR-001-hybrid-remote-access.md) |
| 15 minutes | [INC-001: Cluster filesystem hang](incidents/INC-001-pmxcfs-hang.md) |

## Repository layout

```
architecture/   Topology, addressing plan, segment roles
decisions/      Architecture Decision Records (context → options → decision → consequences)
incidents/      Postmortems of real failures in this environment
roadmap.md      What is planned but not yet built
```

## Status

The environment is live. Everything described outside [roadmap.md](roadmap.md) is implemented and validated; anything still pending is listed there and nowhere else.
