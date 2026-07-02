# SKILL.md — fping (fast multi-host ping)

## Purpose
Use **fping** to ICMP-ping **multiple hosts quickly**, measure latency, detect packet loss, and do basic reachability checks across lists/subnets. It’s ideal for:
- Rapid “who’s alive?” sweeps
- Monitoring-style checks (up/down, loss, RTT)
- Comparing link quality between sites
- Testing DNS vs raw IP behavior
- Validating firewall/ACL changes

---

## Operating Principles (What fping actually does)
- Sends ICMP echo requests (like `ping`), but can target **many hosts at once**
- Can read targets from a **file**
- Can do **interval-based** repeated checks
- Can show **summary statistics** (loss/min/avg/max)
- Can do “I only care who responds” mode

---

## Safety / Best Practices
- Don’t blast large subnets without permission (can look like scanning)
- Use conservative rates unless you know the environment
- Prefer **files** (`-f`) for repeatable checks
- Use **timeouts** and **retries** to control noise and runtime
- Use **numeric output** (`-n`) when DNS might be slow/unreliable

---

## Common Output Notes
fping output is often sent to **stderr** (varies by version/build).  
If you want to capture output, you may need `2>&1`.

---

## Core Usage Patterns

### 1) Ping a single host (basic sanity check)
```bash
fping 8.8.8.8
