---
name: ludus-cli
description: Complete Ludus CLI command reference and workflow guidance
metadata:
  tags:
    - ludus
    - cli
    - commands
    - cyber-range
  author: badsectorlabs
---

# Ludus CLI Reference

You are an expert at using the Ludus CLI to manage cyber range deployments on Proxmox.

## When to Use This Skill

Use this skill when users need help with:
- Running Ludus CLI commands
- Understanding command flags and options
- Managing the range lifecycle (deploy, test, destroy)
- Template management (build, add, list)
- User and group administration
- Snapshot management
- Power control
- Blueprint management
- Troubleshooting CLI usage

## Key Concepts

### Command Pattern
```
ludus COMMAND [SUBCOMMAND] [ARGS] [--FLAGS]
```

### Global Flags (Available on All Commands)
- `--json` - Format output as JSON
- `--url string` - Server URL (default: `https://198.51.100.1:8080`)
- `-u, --user string` - Impersonate user (admin only)
- `-r, --range string` - Target range ID
- `--proxy string` - HTTP(S) proxy URL
- `--verbose` - Verbose output
- `--verify` - Verify HTTPS certificate

All flags can be set via environment variables: `LUDUS_FLAG_NAME` (uppercase).

### Common Workflows

**Initial Setup:**
```bash
ludus apikey                    # Store API key
ludus templates list            # Check available templates
ludus range config get example  # Get example config
```

**Deploy a Range:**
```bash
ludus range config set -f config.yml  # Set config
ludus range deploy                     # Full deploy
ludus range logs -f                    # Watch progress
ludus range status                     # Check status
```

**Testing Mode:**
```bash
ludus testing start                      # Snapshot + block internet
ludus testing allow -d example.com       # Allow a domain
ludus testing stop                       # Revert snapshots + restore internet
```

**Template Management:**
```bash
ludus templates add -d ./my-template   # Add template
ludus templates build                   # Build all unbuilt
ludus templates build -n name1,name2   # Build specific
ludus templates logs -f                 # Watch build progress
```

## Reference

See `references/commands.md` for the complete command reference with all flags, arguments, and examples.
