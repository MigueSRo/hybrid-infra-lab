# ADR-002: Internal names live in dedicated subzones, never at the public apex

**Status:** Accepted, implemented (Nov 2026)

## Context

`example.com` is hosted on Cloudflare and serves the published apps (`eve.`, `grafana.`). Internal infrastructure also needs names, resolved by PowerDNS, both on-site and for remote admins through NetBird.

Two problems showed up during the remote-access rollout:

1. Proxmox and firewall names had only ever existed as local records on the UCG-Ultra. PowerDNS had no `pxm.` or `fw.` zone at all, so remote admins could reach hosts by IP but not by name.
2. The first fix for that, matching the whole `example.com` domain in NetBird's DNS settings, worked but was too broad: it sent public names to the internal resolver too.

Later, a shortcut was proposed: CNAMEs such as `dc-pve-node1.example.com` pointing at internal names, to get shorter URLs.

## Decision

- Internal names live **only** in delegated subzones on PowerDNS: `dc.` (services), `pxm.` (hypervisors), `fw.` (firewall). The recursor forwards exactly those zones to the authoritative server.
- NetBird's nameserver uses those three subzones as match domains, not the parent domain.
- Public names **never** use the `dc.`, `pxm.` or `fw.` prefixes, and those subzones **never** appear on Cloudflare.
- **No CNAMEs at the public apex** pointing to internal hosts.

## Why not the apex CNAME

There were only two places to create it, and both are wrong:

- **On Cloudflare (public):** it advertises hypervisor names and the existence of the internal zone to the internet. That is free reconnaissance, and it would not even work, because the target does not resolve publicly.
- **On PowerDNS, by making it authoritative for all of `example.com`:** internal clients would stop resolving `eve.` and `grafana.`, because PowerDNS would answer NXDOMAIN for names it does not hold instead of asking Cloudflare.

On top of that, TLS validates against the name typed in the browser, not the CNAME target, so the Proxmox certificate would never match the alias.

## Consequences

- A single clean boundary: internal under three prefixes, public everywhere else.
- Short names are handled the right way: search domains on the NetBird nameserver.
- CNAMEs are still used, but **inside** internal zones and by function (for example `cluster.pxm.` → current primary node), which decouples service names from host names.
- Noted for future designs: nesting all internal zones under one parent (`pxm.dc.`, `fw.dc.`) would reduce the boundary to a single match domain. Not worth the churn here; adopted as the standard for new environments.
