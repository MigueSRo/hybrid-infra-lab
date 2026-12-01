# Incidents

Real failures in this environment, written up blameless-postmortem style: symptoms, how the problem was narrowed down, root cause, fix, and what changed afterwards.

| ID | Summary | Area |
|---|---|---|
| [INC-001](INC-001-pmxcfs-hang.md) | Cluster filesystem hang on one node froze management on all three | Proxmox / corosync |
| [INC-002](INC-002-recursor-yaml-tab.md) | One tab character took down recursive DNS | DNS / change control |
| [INC-003](INC-003-eveng-http3-login.md) | EVE-NG login silently failed behind Cloudflare because of HTTP/3 | Application delivery |
