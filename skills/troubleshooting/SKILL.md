---
name: troubleshooting
description: Diagnose and resolve Ludus deployment, networking, template, WireGuard, Proxmox, and Ansible issues. Use when users report failures, errors, unreachable systems, failed joins, or unexpected behavior during build or deploy.
---

# Ludus Troubleshooting

Use this skill to triage user-reported failures quickly, categorize errors, and provide targeted remediation steps.

## Diagnostic Workflow

1. Gather context and exact error output.
2. Inspect logs with `ludus range logs -f` and `ludus range errors`.
3. Identify the failure category using the known error catalog.
4. Provide targeted fixes with concrete commands.
5. Define clear verification steps to confirm recovery.

## Key Diagnostic Commands

```bash
# Check range status
ludus range status

# View deployment logs (follow mode)
ludus range logs -f

# View only errors from latest deploy
ludus range errors

# Check template status
ludus templates status

# View template build logs
ludus templates logs -f

# Get range config to check for misconfigurations
ludus range config get

# Check testing mode status
ludus testing status
```

## Common Patterns

- Network issues often trace back to dnsmasq or NAT bridge state.
- Ansible failures often involve WinRM (Windows) or SSH reachability (Linux).
- Domain join failures usually involve DNS ordering or timing.
- Template failures are commonly ISO download or disk-space related.

## References

- Use `references/common-errors.md` for known errors, root causes, and fix procedures.
- Use `https://docs.ludus.cloud/docs/troubleshooting/client` for client and CLI troubleshooting details.
- Use `https://docs.ludus.cloud/docs/troubleshooting/network/` and `https://docs.ludus.cloud/docs/troubleshooting/wireguard/` for network and connectivity issues.
