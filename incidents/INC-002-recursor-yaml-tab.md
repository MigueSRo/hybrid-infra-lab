# INC-002: One tab character took down recursive DNS for the whole data center

| | |
|---|---|
| **Date** | November 2026 |
| **Impact** | PowerDNS Recursor in a restart loop; no recursive resolution for any DC segment |
| **Duration** | Minutes |
| **Trigger** | Manual config change (adding a forward zone) |

## Context

While fixing remote name resolution (see [ADR-002](../decisions/ADR-002-internal-dns-subzones.md)), a new forward zone for `pxm.example.com` was added to the recursor's YAML config (PowerDNS Recursor 5):

```yaml
  forward_zones:
    - zone: dc.example.com
      forwarders:
        - 10.50.1.10
    - zone: pxm.example.com
      forwarders:
        - 10.50.1.10
```

The service was restarted to apply it, and did not come back.

## Investigation

First, scope the blast radius: the authoritative server still answered correctly (`host dc-pve-node1.pxm.example.com 10.50.1.10` returned the right IP), so the problem was only in the recursor.

```bash
journalctl -u pdns-recursor -n 30 --no-pager
grep -nP '\t' /etc/powerdns/recursor.conf
```

The journal showed:

```
found character that cannot start any token at line 14 column 1
```

followed by a second error saying `dnssec:` was an unknown setting.

`grep -nP '\t'` pointed at line 14, the new forwarder line, which started with a **tab**.

## Root cause

YAML does not allow tabs for indentation. The tab was inserted by the editor when indenting by hand. When the YAML parse failed, the recursor fell back to its **legacy config format**, where `dnssec:` is not a valid key, which produced the second, misleading error.

The block looked visually identical to the correct one. The second error was a consequence, not a cause; reading the **first** error was what mattered.

## Resolution

```bash
sed -i '14s/^.*$/        - 10.50.1.10/' /etc/powerdns/recursor.conf
grep -nP '\t' /etc/powerdns/recursor.conf          # expect no output
sed -n '8,15p' /etc/powerdns/recursor.conf | cat -A  # tabs would show as ^I
systemctl restart pdns-recursor
host dc-pve-node1.pxm.example.com 10.50.1.11
```

## Lessons

- **Validate before you restart.** A restart turns a syntax error into an outage. `rec_control reload-zones` keeps the previous config if the new one fails to parse, so it is the safer way to apply forward-zone changes.
- **Invisible characters need visible checks.** `cat -A` and `grep -P '\t'` take one second.
- **Read the first error, not the last.** Cascading parsers produce misleading follow-on errors.

## Action items

- [x] Editor configured to insert spaces: `set tabstospaces` / `set tabsize 2` in `~/.nanorc`
- [x] Tab check added to the change procedure before any YAML-backed service restart
- [ ] Run a second recursor so a single bad change cannot remove all resolution
