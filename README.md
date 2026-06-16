# Hotel Wi-Fi Operations & Incident Log

Hands-on monitoring, troubleshooting, and root-cause analysis of a hotel
guest/staff Wi-Fi network. This repository documents how I detect, diagnose,
and resolve connectivity issues using a structured, data-driven workflow, and
how I prevent recurrence.

> Why this exists: I am building toward a data-center / network infrastructure
> career. This is a real environment where I practice the same loop used in
> production operations — establish a baseline, monitor continuously, isolate
> faults layer by layer, find the root cause, and prove the fix with numbers.

## What's here

| Path | Purpose |
|------|---------|
| `baseline/` | The "normal" picture: topology, AP layout, and steady-state metrics. A fault is only definable against this. |
| `monitoring/` | Python scripts that continuously log latency / packet loss / client counts to CSV. |
| `incidents/` | One markdown file per incident, written in a fixed Situation→Task→Action→Result structure. |
| `assets/` | Before/after charts and screenshots referenced by incident logs. |
| `LOG_TEMPLATE.md` | The template every incident file is copied from. |

## The workflow (one incident = one file = one commit)

1. Capture the baseline once (`baseline/`).
2. Keep the monitor running so data accumulates (`monitoring/`).
3. When an issue appears, copy `LOG_TEMPLATE.md` into `incidents/YYYY-MM-DD-short-title.md`.
4. Fill it in as I investigate; attach before/after charts to `assets/`.
5. Commit and push. The commit history becomes the operations timeline.

## Skills demonstrated

- Network troubleshooting (L1→L2→L3→WAN isolation), CCNA-level fundamentals
- Python automation for continuous monitoring and CSV/graph reporting
- Root-cause analysis (5 Whys, time-series correlation) over guesswork
- Quantified results (latency, loss rate, complaint count before vs. after)

## Privacy & scope

All data here is **metadata only** (signal strength, latency, loss rate, client
counts, DHCP utilization). No guest traffic is captured or inspected. Identifying
details (property name, exact IP scheme, MAC addresses, credentials) are removed or
anonymized before anything is committed. All changes were made within authorized
admin access and operational rules.
