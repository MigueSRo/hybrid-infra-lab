# ADR-001: Hybrid remote access â€” NetBird for admin, Cloudflare for apps

**Status:** Accepted, implemented (Nov 2026)

## Context

The lab needs remote access for two very different audiences:

1. **Administration**: SSH and web consoles for the hypervisors, the firewall and the DNS servers. Rare, high-privilege, must work even when other things are broken.
2. **Applications**: EVE-NG and Grafana in a browser. More frequent, lower privilege, should work from any device without a client.

Constraints: no inbound ports on the residential connection, zero budget, and the design should be reusable as a reference for real client environments.

## Options considered

| | A. Hybrid (NetBird + Cloudflare) | B. Cloudflare Zero Trust only |
|---|---|---|
| Admin traffic path | Direct WireGuard P2P; relay only if NAT traversal fails | Always through a Cloudflare PoP |
| Who can see admin traffic | Nobody; the vendor only sees the control plane | Cloudflare terminates and can inspect it |
| Client on laptop | NetBird (admin) + browser (apps) | WARP (admin) + browser (apps) |
| Self-hosting path | Yes, NetBird is open source | No, SaaS only |
| Consoles to operate | 2 | 1 |
| Cost at this scale | Free (both free tiers) | Free |

A third option, using NetBird alone, was considered but discarded early in the process. Browser-only access to applications from unmanaged devices is a requirement, and this is where Cloudflare Access handles particularly well.

## Decision

**Option A.** NetBird carries the admin plane, Cloudflare Tunnel + Access carries the app plane. Each connector runs in a dedicated LXC on its own VLAN (1640 and 1641).

The deciding argument was **out-of-band access**. With Cloudflare only, the same tunnel that publishes Grafana is the one you would need to repair the tunnel. If the connector, the account or the policy breaks, you lose the path to fix it. Separating the planes means an outage in either one leaves the other usable to recover. This mirrors how real data centers keep management access independent of production.

## Resultants

**Positive**
- Admin access does not depend on the publishing path, and vice versa.
- Firewall rules are defined per connector IP, so the app connector cannot reach management networks even if Cloudflare policies are misconfigured.
- NetBird can be moved on-prem in the future without requiring an architectural redesign.

**Negative / accepted risks**
- Two platforms means two separate policy sets. The risk of configuration drift between them is the main operational cost.
- A larger configuration surface must be documented, maintained, and audit.

**Operational choices that followed**
- NetBird is disconnected while on the home network rather than allowing LAN-to-remote-admin traffic through firewall rules.
- Prometheus remains accessible exclusively through the admin-plane only (NetBird), not published through Cloudflare.
- Each connector VLAN ends with an explicit logged block-all rule, validated with a negative test from an external network.

## Validation

Tests run from a phone on cellular data, outside the home network:

| Test | Expected | Result |
|---|---|---|
| Reach Proxmox GUI by FQDN through NetBird | Allowed | Pass |
| SSH to authoritative DNS through NetBird | Allowed | Pass |
| Reach a host the policy does not grant | Blocked and logged | Pass |
| Open EVE-NG / Grafana through Cloudflare Access | Identity prompt, then allowed | Pass |
