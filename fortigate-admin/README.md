# fortigate-admin

## Overview

This skill helps an agent troubleshoot, review, and advise on FortiGate firewalls with an emphasis on evidence-first analysis and low-risk operations. It is designed to be broadly useful for mid- and high-tier enterprise FortiGate administration.

## Installation

### Codex

Install the skill by placing this folder in your Codex skills directory so the final path looks like:

```text
$CODEX_HOME/skills/fortigate-admin
```

For many local setups, that is:

```text
~/.codex/skills/fortigate-admin
```

The directory should contain at least:

```text
fortigate-admin/
  README.md
  SKILL.md
```

If you already have this repository locally, you can copy it with:

```bash
mkdir -p ~/.codex/skills
cp -R /path/to/fortigate-admin ~/.codex/skills/fortigate-admin
```

If you want to clone it directly into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone <repo-url> ~/.codex/skills/fortigate-admin
```

After copying or cloning the folder into the skills directory, restart Codex or start a new thread so the skill is picked up.

### Claude Code

Install the skill by placing this folder in your Claude Code skills directory so the final path looks like:

```text
~/.claude/skills/fortigate-admin
```

The directory should contain at least:

```text
fortigate-admin/
  README.md
  SKILL.md
```

If you already have this repository locally, you can copy it with:

```bash
mkdir -p ~/.claude/skills
cp -R /path/to/fortigate-admin ~/.claude/skills/fortigate-admin
```

If you want to clone it directly into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
git clone <repo-url> ~/.claude/skills/fortigate-admin
```

After copying or cloning the folder into `~/.claude/skills`, restart Claude Code or begin a new session so the skill is available.

### Verify Installation

Once installed, invoke the skill by name in a prompt, for example:

- `Use the fortigate-admin skill to review this FortiGate policy set.`
- `Use the fortigate-admin skill to troubleshoot this IPsec tunnel issue.`

## What It Tries to Do Well

- Avoid premature fixes
- Separate observations from hypotheses
- Prefer targeted validation over large command dumps
- Reduce risk around production debugging
- Produce more consistent config reviews

## Best Use Cases

- Troubleshooting a FortiGate forwarding or routing issue
- Reviewing a FortiGate policy or VPN configuration
- Diagnosing HA, SD-WAN, authentication, or NAT behavior
- Writing a safer operational recommendation before making changes
- Supporting multi-site, HA, multi-VDOM, or centrally managed FortiGate environments

## Expected Inputs

The skill works best when the prompt includes:

- FortiGate model
- FortiOS version
- Whether VDOMs are enabled
- HA or standalone status
- Symptom description
- Scope and timing of impact
- Relevant config snippets, log lines, or command output

## Example Prompts

- "Review this FortiGate policy set for security and maintainability risks."
- "Users in VLAN 30 cannot reach the internet, but other VLANs work. Walk me through the lowest-risk FortiGate checks first."
- "This IPsec tunnel is up, but traffic is not passing. Help me prove whether the issue is selectors, routing, or policy."
- "Review this proposed FortiGate change for enterprise outage risk and rollback readiness."

## Current Limits

- It does not contain a full FortiOS version matrix.
- It relies on the user to provide device output or configuration context.
- It is strongest for CLI-driven troubleshooting and review, not full automation.

## Feedback

Open an issue or pull request with examples of prompts, outputs, or FortiGate cases the skill handled poorly. Real troubleshooting transcripts are especially helpful for improving it.
