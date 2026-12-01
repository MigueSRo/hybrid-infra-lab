# Architecture

## Physical

| Device | Role | Notes |
|---|---|---|
| UniFi UCG-Ultra | Edge gateway, home LAN | Zone-based firewall; static route for `10.50.X.X/20` toward OPNsense |
| OPNsense 26.7 (mini PC) | Data center firewall and inter-VLAN router | `re1` = P2P to UCG, `re0` = 802.1Q trunk to the switch |
| MikroTik CRS326-24G-2S+RM | Access/trunk switch | SwOS; per-port VLAN membership |
| 3 — mini PC (Ryzen 7 7735HS, 24 GB, 512 GB NVMe, 1 Ã— 2.5 GbE) | Proxmox VE 9.2 cluster `dc-cluster` | ZFS root; VLAN-aware Linux bridge on the single NIC |

**Why ZFS local storage + replication instead of Ceph:** three nodes with one NIC and one disk each cannot give Ceph the network or OSD count it needs to be safe. ZFS with scheduled `pvesr` replication gives fast local I/O and a warm copy on a second node, with a known RPO, at a fraction of the complexity.

## Edge design

```mermaid

%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Inter, Arial",
    "fontSize": "13px",
    "primaryTextColor": "#1e293b",
    "lineColor": "#64748b"
  },
  "flowchart": {
    "curve": "basis",
    "nodeSpacing": 45,
    "rankSpacing": 65,
    "padding": 18
  }
}}%%

flowchart LR

    subgraph HOME["01 · Home Network"]
        direction TB
        LAN["Home LAN"]
        UCG["UniFi UCG-Ultra<br/>172.20.X.X"]
        LAN --- UCG
    end

    FW["OPNsense<br/>Data Center Firewall<br/>172.20.X.X"]

    subgraph DC["02 · Data Center Networks"]
        direction TB
        DCSEG["DC Segments<br/>10.50.X.X/20"]
        MGMT["Network Management<br/>172.20.50.0/24"]
    end

    UCG ---|"VLAN 400<br/>172.20.40.0/30"| FW

    FW --- DCSEG
    FW --- MGMT

    classDef home fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e,stroke-width:1.5px;
    classDef firewall fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef segment fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px;

    class LAN,UCG home;
    class FW firewall;
    class DCSEG,MGMT segment;

    style HOME fill:#f0f9ff,stroke:#7dd3fc
    style DC fill:#f0fdf4,stroke:#86efac

```

- The interconnect sits in its own **Interco** zone on the UCG-Ultra, blocked from reaching the internet directly (except DNS) and from reaching the home management network.
- OPNsense is the only path into the data center block. The UCG-Ultra only knows a static route to it.

## Segment roles

| Segment | Purpose | Policy stance |
|---|---|---|
| Proxmox management | Hypervisor GUI/SSH, cluster traffic | Reachable only from the admin workstation alias and the remote-admin plane |
| Replication | `pvesr` ZFS send/receive between nodes | Node-to-node only |
| DDI | Authoritative DNS, recursive DNS, DHCP | Every segment may query the recursor on 53; nothing else inbound |
| Monitoring | Prometheus, Grafana | High-privilege: allowed to reach exporters across segments |
| Log collector | Syslog sink | Mostly inbound-only |
| Network labs (EVE-NG) | Lab VMs with nested virtualization | Isolated; internet egress only (internal ranges denied via an RFC1918 alias) |
| Remote admin | NetBird routing peer | Can reach only the specific management hosts it is entitled to |
| App publish | `cloudflared` connector | Can reach only the published app backends |

Full addressing: [addressing.md](addressing.md)

## Remote access

Two independent planes. See [ADR-001](../decisions/ADR-001-hybrid-remote-access.md) for the reasoning.

```mermaid

%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Inter, Arial",
    "fontSize": "13px",
    "primaryTextColor": "#1e293b",
    "lineColor": "#64748b"
  },
  "flowchart": {
    "curve": "basis",
    "nodeSpacing": 25,
    "rankSpacing": 35,
    "padding": 15
  }
}}%%

flowchart TB

    subgraph ARCH["REMOTE ACCESS ARCHITECTURE"]
        direction TB

        subgraph PLANES[" "]
            direction LR

            subgraph ADMIN["ADMINISTRATIVE PLANE"]
                direction TB
                A(["Admin Laptop"])
                RP["NetBird<br/>Routing Peer · VLAN 1640"]
                M["Infrastructure Management<br/>Proxmox · Firewall · DNS"]

                A -->|"WireGuard P2P"| RP
                RP -->|"Admin Access"| M
            end

            subgraph APP["APPLICATION PLANE"]
                direction TB
                B(["Any Browser"])
                CF["Cloudflare Access<br/>OTP"]
                CT["cloudflared<br/>VLAN 1641"]
                S["EVE-NG · Grafana · APPs"]

                B -->|"HTTPS"| CF
                CF -.->|"Outbound Tunnel"| CT
                CT --> S
            end
        end
    end

    classDef endpoint fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95;
    classDef admin fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef cloud fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef target fill:#dcfce7,stroke:#16a34a,color:#14532d;

    class A,B endpoint;
    class RP admin;
    class CF,CT cloud;
    class M,S target;

    style ARCH fill:#ffffff,stroke:#334155,stroke-width:2px
    style PLANES fill:transparent,stroke:transparent
    style ADMIN fill:#eff6ff,stroke:#93c5fd,stroke-width:2px
    style APP fill:#fff7ed,stroke:#fdba74,stroke-width:2px

```

- No inbound port forwards exist anywhere.
- Each connector lives in its own VLAN, so OPNsense can write rules **per connector IP**: the app connector physically cannot reach the hypervisor management network.
- Every connector VLAN ends with an explicit, logged block-all rule so denied attempts are visible.
