# Contributing to Ludus Skills

Thanks for your interest in improving the Ludus skills! This guide covers how to contribute new skills, update existing ones, and submit changes.

## Repo Structure

```
skills/
├── <skill-name>/
│   ├── SKILL.md              # Skill definition with YAML frontmatter
│   └── references/
│       └── <reference>.md    # Supporting reference material
```

Each skill has:
- **`SKILL.md`** — The main skill file. Contains YAML frontmatter (`name`, `description`, `metadata`) and markdown instructions that guide AI agents.
- **`references/`** — Detailed reference material the agent can consult. Schema docs, error catalogs, command references, etc.

## Adding a New Skill

1. Create a directory under `skills/` with a kebab-case name
2. Add a `SKILL.md` with the required frontmatter:

```yaml
---
name: my-skill
description: One-line description of what this skill does
metadata:
  tags:
    - ludus
    - relevant-tag
  author: your-username
---
```

3. Write agent instructions in the markdown body:
   - **When to Use** — What triggers this skill
   - **Key Principles** — Important rules the agent should follow
   - **Workflow** — Step-by-step guidance for the agent
   - **Reference** — Point to files in `references/`

4. Add reference files in `references/` with extracted documentation

## Updating Existing Skills

When Ludus adds new features, config options, CLI commands, or environments:

1. Update the relevant `references/*.md` file with the new content
2. Update the `SKILL.md` if the agent guidance needs to change
3. Source content from the [Ludus docs](https://docs.ludus.cloud) or the [ludus2 repo](https://gitlab.com/badsectorlabs/ludus)

## Guidelines

- **Keep reference files factual** — Extract from official docs, don't speculate
- **Keep SKILL.md actionable** — Write clear instructions an AI agent can follow
- **Test your changes** — Install locally with `npx skills add ./ludus-skills` and verify the agent picks up your instructions
- **One skill per concern** — Don't overload a single skill; create a new one if the scope is distinct

## Submitting Changes

1. Fork the repo
2. Create a branch: `git checkout -b my-change`
3. Make your changes
4. Test locally: `npx skills add ./ludus-skills && npx skills list`
5. Submit a merge request with a clear description of what changed and why

## Syncing with Ludus Docs

The reference files are extracted from these sources in the [ludus2 repo](https://gitlab.com/badsectorlabs/ludus):

| Skill | Source |
|-------|--------|
| range-config | `docs/docs/configuration.mdx` |
| troubleshooting | `docs/docs/troubleshooting/*.md` |
| environment-guide | `docs/docs/environment-guides/*.md` |
| ludus-cli | `docs/docs/cli.md`, `ludus-client/cmd/*.go` |

When Ludus docs are updated, the corresponding reference files here should be updated to match.
