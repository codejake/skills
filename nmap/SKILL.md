# SKILL.md — Nmap (Network Mapper)
> Purpose: Fast, accurate, repeatable network discovery and port/service enumeration.
> Style: Safe-by-default, explain assumptions, and provide copy/paste examples.
> Audience: Network/sysadmins doing real-world troubleshooting, auditing, and inventory.

## Defaults / Preferences
- Prefer **safe** scans first, then escalate deliberately
- Use `-Pn` only when you understand it increases scan time and noise
- Start with a small port set (top ports) before going full `-p-`
- Prefer `-sV` for real service identification, not just port state
- Prefer `--open` when hunting for exposed services
- Prefer `-oA <base>` for output (grepable + XML + normal) when doing real work
- Use `--reason` and `--packet-trace` when troubleshooting “weird” results
- Use `--dns-servers` or `-n` intentionally depending on goals

---

## Quick Reference Cheat Sheet

### Most common patterns
```bash
# 1) Quick host discovery (LAN)
nmap -sn 10.10.0.0/24

# 2) “What’s open?” fast TCP scan
sudo nmap -sS --top-ports 1000 10.10.0.5

# 3) Identify services + versions (common escalation)
sudo nmap -sS -sV --top-ports 1000 10.10.0.5

# 4) Full TCP ports (slower)
sudo nmap -sS -p- -sV 10.10.0.5

# 5) Default scripts (useful but noisier)
sudo nmap -sS -sV -sC -p 22,80,443 10.10.0.5

# 6) UDP quick check (very slow if you go wide)
sudo nmap -sU --top-ports 50 10.10.0.5
```

---

## Output Formats (what you should use in real work)
```bash
# Normal + XML + grepable at once
nmap -sS -sV -oA scans/siteA-core 10.10.0.5

# Grep open ports quickly
grep -E "open" scans/siteA-core.gnmap
```

---

## Targeting

### Single host
```bash
nmap 10.10.0.5
```

### CIDR range
```bash
nmap 10.10.0.0/24
```

### Multiple targets
```bash
nmap 10.10.0.5 10.10.0.10 10.10.0.20
```

### From file
```bash
nmap -iL targets.txt
```

### Exclude targets
```bash
nmap 10.10.0.0/16 --exclude 10.10.5.10,10.10.5.11
nmap -iL targets.txt --excludefile exclude.txt
```

### Randomize scanning order (less predictable)
```bash
nmap -iL targets.txt --randomize-hosts
```

---

## Discovery (Ping Sweep / Host Discovery)

### LAN discovery (fast)
```bash
nmap -sn 192.168.1.0/24
```

### Skip DNS (faster, avoids misleading PTR names)
```bash
nmap -sn -n 192.168.1.0/24
```

### “Assume up” (useful when ICMP blocked)
```bash
nmap -Pn 10.0.0.0/24
```

### Discovery with ARP on local subnet (usually best on LAN)
```bash
nmap -sn --send-eth 192.168.1.0/24
```

### Show why host is considered up/down
```bash
nmap -sn --reason 10.10.0.0/24
```

---

## TCP Scanning (Port States)

### SYN scan (default and best in many cases; requires privileges)
```bash
sudo nmap -sS 10.10.0.5
```

### TCP connect scan (no raw sockets; works without sudo; a bit noisier)
```bash
nmap -sT 10.10.0.5
```

### Scan top ports
```bash
nmap --top-ports 100 10.10.0.5
```

### Specific ports
```bash
nmap -p 22,80,443 10.10.0.5
nmap -p 1-1024 10.10.0.5
```

### All TCP ports
```bash
nmap -p- 10.10.0.5
```

### Show only open ports (clean output when hunting)
```bash
nmap --open -p 22,80,443 10.10.0.0/24
```

---

## UDP Scanning (Important but slow)
UDP is inherently harder: “open|filtered” is common.

### Quick UDP top ports
```bash
sudo nmap -sU --top-ports 50 10.10.0.5
```

### Common UDP services
```bash
sudo nmap -sU -p 53,67,68,69,123,161,500,514,1900 10.10.0.5
```

### Combined TCP + UDP (be careful: can explode in runtime)
```bash
sudo nmap -sS -sU -p T:22,80,443,U:53,123,161 10.10.0.5
```

---

## Service Detection (-sV) and Fingerprinting

### Service version detection
```bash
sudo nmap -sS -sV -p 22,80,443 10.10.0.5
```

### More aggressive version detection (slower, more traffic)
```bash
sudo nmap -sS -sV --version-intensity 7 -p 1-1000 10.10.0.5
```

### Maximum intensity (use sparingly)
```bash
sudo nmap -sS -sV --version-all -p 22,80,443 10.10.0.5
```

---

## OS Detection (-O) and Network Distance
OS detection is best-effort and depends on reachable ports/behavior.

```bash
sudo nmap -O 10.10.0.5
sudo nmap -O --osscan-guess 10.10.0.5
sudo nmap -O --traceroute 10.10.0.5
```

---

# NSE Scripts (Nmap Scripting Engine) — Practical Usage
NSE scripts let Nmap do **enumeration, validation, and light auditing** beyond “port open/closed”.

## Two common ways to use scripts
### 1) Default scripts (`-sC`)
`-sC` is shorthand for:
- `--script=default`

```bash
sudo nmap -sS -sV -sC -p 22,80,443 10.10.0.5
```

### 2) Pick specific scripts (`--script <name or pattern>`)
Best practice: **target the relevant ports** and run **only what you need**.

```bash
sudo nmap -sS -sV -p 445 --script smb-os-discovery 10.10.0.25
```

---

## Script categories (what they mean)
Scripts live in categories such as:
- `safe` (lower risk)
- `discovery` (find info)
- `default` (common baseline)
- `auth` (authentication-related checks)
- `brute` (password guessing; avoid unless explicitly authorized)
- `intrusive` (could disrupt services)
- `vuln` (vulnerability checks; can be noisy)

Run by category:
```bash
sudo nmap -sS -sV --script "safe,discovery" -p 1-1000 10.10.0.5
```

---

## List / find scripts
```bash
# Where scripts usually live
ls /usr/share/nmap/scripts | head

# Find scripts related to SMB
ls /usr/share/nmap/scripts | grep smb

# Find scripts related to SNMP
ls /usr/share/nmap/scripts | grep snmp
```

> On macOS Homebrew installs, scripts are still present, but paths can differ. If needed:
```bash
nmap --datadir
```

---

## Script arguments (`--script-args`) — the key to real work
Many scripts need parameters (credentials, community strings, domains, etc).

Format:
- `--script-args key=value,key=value`

Example:
```bash
sudo nmap -sU -p 161 --script snmp-info --script-args snmpcommunity=public 10.10.0.5
```

---

## Script help and documentation
Many scripts provide usage info:
```bash
nmap --script-help snmp-info
nmap --script-help smb-os-discovery
nmap --script-help ssl-enum-ciphers
```

---

## Controlling script execution
### Increase script debugging output
```bash
sudo nmap -sS -p 443 --script ssl-enum-ciphers -d 10.10.0.5
```

### Only run scripts when a port is open
Nmap will generally avoid running port-bound scripts when the port isn’t open, but you should still:
- avoid huge port ranges
- avoid huge target ranges

---

## Practical script examples (real-world)
### HTTP: titles and server headers
```bash
sudo nmap -sS -p 80,443,8080,8443 --script http-title,http-server-header --open   10.20.30.0/24 -oA scans/http-titles
```

### TLS: enumerate cipher support (find weak configs)
```bash
sudo nmap -sS -p 443 --script ssl-enum-ciphers 10.10.0.20 -oA scans/tls-ciphers
```

### SMB: get OS and SMB mode info
```bash
sudo nmap -sS -p 445 --script smb-os-discovery,smb-protocols,smb-security-mode   10.20.30.0/24 -oA scans/smb-enum
```

### DNS: check recursion and discover services
```bash
sudo nmap -sU -p 53 --script dns-recursion,dns-service-discovery 10.10.0.2
```

### RDP: encryption support
```bash
sudo nmap -sS -p 3389 --script rdp-enum-encryption --open   10.20.30.0/24 -oA scans/rdp-enum
```

---

# SNMP Scanning and Enumeration (Nmap + NSE)
SNMP is a goldmine for inventory, but it must be handled carefully.

## SNMP basics you need to know
- SNMP is usually on UDP **161**
- SNMP traps are usually UDP **162**
- With SNMPv1/v2c you typically need a **community string**
  - `public` is common (and bad)
  - `private` is common for RW (also bad)
- SNMPv3 uses **users + auth + privacy**, and is more complex

Nmap can:
- detect who is listening on 161
- run SNMP scripts for information gathering
- optionally brute communities (NOT recommended unless authorized)

---

## 1) Find devices with SNMP open (fast + clean)
```bash
sudo nmap -sU -p 161 --open 10.20.30.0/24 -oA scans/snmp-open
```

Add `--reason` to see why it decided “open”:
```bash
sudo nmap -sU -p 161 --open --reason 10.20.30.0/24 -oA scans/snmp-open-reason
```

> Expect lots of `open|filtered` on UDP. That’s normal.

---

## 2) SNMP inventory: basic device info (snmp-info)
This is usually the best first script.

```bash
sudo nmap -sU -p 161 --script snmp-info   --script-args snmpcommunity=public   --open 10.20.30.0/24 -oA scans/snmp-info
```

Typical useful output includes:
- system description / platform
- uptime
- contact/location (often filled out on managed gear)

---

## 3) Enumerate interfaces and IP information (snmp-interfaces, snmp-netstat)
These can help validate VLANs, uplinks, and management planes.

```bash
sudo nmap -sU -p 161 --script snmp-interfaces   --script-args snmpcommunity=public   10.10.0.5 -oA scans/snmp-interfaces
```

```bash
sudo nmap -sU -p 161 --script snmp-netstat   --script-args snmpcommunity=public   10.10.0.5 -oA scans/snmp-netstat
```

---

## 4) Enumerate processes (snmp-processes)
This can expose running services and roles (server vs appliance).

```bash
sudo nmap -sU -p 161 --script snmp-processes   --script-args snmpcommunity=public   10.10.0.5 -oA scans/snmp-processes
```

---

## 5) Enumerate routing tables (snmp-route)
```bash
sudo nmap -sU -p 161 --script snmp-route   --script-args snmpcommunity=public   10.10.0.5 -oA scans/snmp-route
```

---

## 6) SNMP with multiple community strings (practical approach)
Instead of guessing one community for everything, you can run **multiple passes**
or use lists with scripts that support it.

### Option A: Run multiple passes (simple + controlled)
```bash
for c in public community1 community2; do
  sudo nmap -sU -p 161 --script snmp-info --script-args snmpcommunity="$c"     --open 10.20.30.0/24 -oA "scans/snmp-info-$c"
done
```

### Option B: Use snmp-brute (NOT recommended unless explicitly authorized)
This is category `brute` for a reason.

```bash
sudo nmap -sU -p 161 --script snmp-brute 10.20.30.0/24 -oA scans/snmp-brute
```

If you must, scope it tightly:
- a short list of known communities
- a small set of targets
- during an approved window

---

## 7) SNMP performance tuning tips (important)
UDP + scripts can get slow. If you’re scanning a /24:
- Keep ports narrow (`-p 161`)
- Avoid piling on many scripts at once
- Consider using `-T3` or `-T2` if devices drop packets

Examples:
```bash
sudo nmap -sU -p 161 --open -T3 --max-retries 1 10.20.30.0/24 -oA scans/snmp-open-fast
```

If you see flaky results:
```bash
sudo nmap -sU -p 161 --open -T2 --max-retries 3 10.20.30.0/24 -oA scans/snmp-open-stable
```

---

## 8) SNMPv3 notes (what Nmap can/can’t do)
SNMPv3 requires:
- username
- auth protocol + password (e.g. SHA)
- privacy protocol + password (e.g. AES)

Nmap has some SNMPv3 capabilities depending on script support, but in practice:
- Nmap SNMPv3 enumeration is less “one size fits all”
- Dedicated tools (`snmpwalk`, `snmpget`) are often better once you have v3 creds

If you have SNMPv3 creds and want a reliable inventory workflow, say so and I’ll
generate a parallel `snmpwalk`-based process.

---

## SNMP “Real-World” Workflows

### A) Find SNMP devices, then pull identity info
```bash
sudo nmap -sU -p 161 --open 10.20.30.0/24 -oA scans/snmp-open

grep "161/open" scans/snmp-open.gnmap | awk '{print $2}' > snmp-hosts.txt

sudo nmap -sU -p 161 -iL snmp-hosts.txt --script snmp-info   --script-args snmpcommunity=public -oA scans/snmp-info-live
```

### B) Verify “this is really a switch” vs “random host”
```bash
sudo nmap -sU -p 161 --script snmp-info,snmp-interfaces   --script-args snmpcommunity=public   10.20.30.12 -oA scans/snmp-switch-check
```

### C) Inventory network gear management exposure
Combine:
- SSH/HTTPS presence
- SNMP presence

```bash
sudo nmap -sS -p 22,80,443 --open 10.20.30.0/24 -oA scans/mgmt-tcp
sudo nmap -sU -p 161 --open 10.20.30.0/24 -oA scans/mgmt-snmp
```

---

## Safe Scanning vs Noisy Scanning

### Safer / lower impact
```bash
nmap -sn 10.10.0.0/24
sudo nmap -sS --top-ports 100 10.10.0.5
sudo nmap -sS -sV -p 22,80,443 10.10.0.5
sudo nmap -sU -p 161 --open 10.20.30.0/24
```

### Noisier / more intrusive
```bash
sudo nmap -p- -sV -sC 10.10.0.5
sudo nmap -O --osscan-guess 10.10.0.5
sudo nmap --script vuln 10.10.0.5
sudo nmap -sU -p 161 --script snmp-brute 10.20.30.0/24
```

---

## “Find X” Patterns (Real-world hunting)

### Find IP cameras / NVR-ish ports
```bash
sudo nmap -sS -p 80,443,554,8000,8080,8899,9000,37777 --open 10.20.30.0/24
```

### Find printers
```bash
sudo nmap -sS -p 515,631,9100,80,443 --open 10.20.30.0/24
```

### Find switches/APs (common mgmt patterns)
```bash
sudo nmap -sS -p 22,23,80,443,161,830,8443 --open 10.20.30.0/24
```

### Find “remote admin” exposure
```bash
sudo nmap -sS -p 22,3389,5900,5938,5985,5986 --open 10.20.30.0/24
```

---

## Notes on Interpreting Port States
- **open**: service accepted a connection/probe
- **closed**: host reachable, no service listening
- **filtered**: firewall/ACL dropped probe (or no response)
- **open|filtered** (UDP): ambiguous (common)
- **unfiltered**: reachable but state uncertain (rare)

Use `--reason` to see the “why”.

---

## macOS / Linux Installation Notes

### Verify nmap is installed
```bash
nmap --version
```

### On macOS via Homebrew
```bash
brew install nmap
```

---

## Operational Hygiene (how to not hate yourself later)
- Always save output:
  ```bash
  nmap -sS -sV -oA scans/$(date +%F)-target-10.10.0.5 10.10.0.5
  ```
- Use naming that encodes **site + scope + date**
- Don’t run `-p- -sC -sV -O` on an entire `/16` unless you meant it

---

## Example: “Standard Escalation” Template
Use this sequence to reduce time wasted.

```bash
# Step 1: Is it up?
nmap -sn --reason 10.10.0.5

# Step 2: Quick ports
sudo nmap -sS --top-ports 200 --open 10.10.0.5

# Step 3: Identify services on what you found
sudo nmap -sS -sV -p 22,80,443 10.10.0.5

# Step 4: Add default scripts for deeper info
sudo nmap -sS -sV -sC -p 22,80,443 10.10.0.5

# Step 5: Full port sweep (only if needed)
sudo nmap -sS -p- -sV 10.10.0.5
```

---

## Reminders / Constraints
- Only scan systems you own or are authorized to test.
- UDP scans are slow; scope them tightly.
- Scripts can be disruptive; know what you’re running.
- Save outputs for diffs and audit trails.

---

## Appendix: Handy Parsing
```bash
# Extract IPs of hosts that are up from a discovery scan
grep "Up" scan.gnmap | awk '{print $2}'

# Extract open TCP ports per host (quick-and-dirty)
grep "/open/tcp" scan.gnmap

# List hosts with port 443 open
grep " 443/open/tcp" scan.gnmap

# List hosts with SNMP open
grep " 161/open/udp" scan.gnmap
```
