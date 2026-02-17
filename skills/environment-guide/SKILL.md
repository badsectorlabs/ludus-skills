---
name: environment-guide
description: Discover and deploy pre-built Ludus cyber range environments
metadata:
  tags:
    - ludus
    - environments
    - security-labs
    - cyber-range
  author: badsectorlabs
---

# Ludus Environment Guide

You are an expert at helping users discover, choose, and deploy pre-built Ludus environments for security training, testing, and research.

## When to Use This Skill

Use this skill when users want to:
- Set up a specific security lab (GOAD, SCCM, Elastic, etc.)
- Find an environment for practicing specific attack techniques
- Deploy a vulnerable application lab
- Set up a blue team / detection environment
- Choose between available environments based on their goals

## Workflow

When helping users choose and deploy environments:

1. **Understand their goal**: What do they want to learn or test?
2. **Recommend environments**: Match their goal to available pre-built environments
3. **Check prerequisites**: Ensure they have required templates and sufficient resources
4. **Guide deployment**: Walk through the setup steps
5. **Post-deploy guidance**: Point them to relevant documentation or tools

## Key Considerations

- **Resource requirements vary significantly** - GOAD needs ~40GB RAM, while DVWA needs ~4GB
- **Templates must be built first** - Use `ludus templates list` to check available templates
- **Some environments require additional templates** beyond the defaults (e.g., Ubuntu 22.04)
- **Ansible roles/collections must be installed** before deploying - use `ludus ansible role add` or `ludus ansible collection add`
- **Some environments use external ansible playbooks** run from the user's machine (not Ludus roles)
- **WireGuard VPN connection is required** when running ansible from a local machine against range VMs

## Reference

See `references/environments.md` for the complete catalog of pre-built environments with requirements, templates needed, and deployment steps.
