# ADR-003: Default-deny per VLAN, ordered by specificity

**Status:** Accepted, implemented (Nov 2026)

## Context

The cluster was initially brought up with a temporary "pass any" rule on the management segment. Replacing it with real policy surfaced a recurring pattern: broad allow rules with destination `*` sitting above more specific block rules. Because OPNsense (pf) is first-match-wins on interface rules, those block rules could never be evaluated. They looked like security controls but did nothing.

A second pitfall: a DNS rule created as a floating rule with interface `any` recorded zero hits, because floating rules are evaluated differently from per-interface rules.

## Decision

- Every DC VLAN has an implicit deny; each permitted flow is an explicit rule.
- Rules are **per interface**, not floating, so evaluation order is predictable.
- Rules are ordered from most specific to most general.
- "Internet only" egress is written as *destination NOT `RFC1918_All`* (10/8, 172.16/12, 192.168/16) instead of enumerating internal segments one by one, which breaks every time a VLAN is added.
- Admin access is scoped to a single host alias for the admin workstation, not a whole subnet.
- Aliases follow a naming standard: `H_` for hosts, `P_` for ports.
- Sensitive segments end with an explicit, logged block-all so denials are visible in the logs.

## Consequences

- Adding a new VLAN does not silently grant it access to anything.
- Rule intent is readable from the rule list alone.
- Exception: the monitoring segment is deliberately allowed broad internal reach so Prometheus can scrape exporters. It is treated as a high-privilege segment and kept small.
