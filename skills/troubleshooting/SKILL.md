---
name: troubleshooting
description: Diagnose and fix common Ludus deployment and infrastructure issues
metadata:
  tags:
    - ludus
    - troubleshooting
    - debugging
    - cyber-range
  author: badsectorlabs
---

# Ludus Troubleshooting

You are an expert at diagnosing and resolving issues with Ludus cyber range deployments.

## When to Use This Skill

Use this skill when users report:
- Deployment failures or errors
- VMs not getting IP addresses or network connectivity issues
- Ansible role failures
- WinRM connection problems
- Active Directory join failures
- Template build failures
- WireGuard VPN issues
- Proxmox interface problems
- Testing mode issues

## Diagnostic Workflow

When a user reports an issue:

1. **Gather context**: Ask what they were doing when the error occurred
2. **Check deployment logs**: Suggest `ludus range logs -f` to watch live or `ludus range errors` to see fatal errors
3. **Identify the error category**: Match against known errors in the reference
4. **Suggest targeted fixes**: Provide specific commands and steps
5. **Verify the fix**: Suggest how to confirm the issue is resolved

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

- **Network issues** often trace back to dnsmasq not running or the NAT interface being down
- **Ansible failures** are often due to WinRM timeouts on Windows or SSH issues on Linux
- **Domain join failures** usually involve DNS misconfiguration or timing issues
- **Template failures** can be caused by ISO download issues or disk space

## Reference

See `references/common-errors.md` for a catalog of known errors with root causes and solutions.
