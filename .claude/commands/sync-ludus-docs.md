---
description: Compare each skill's reference docs against upstream Ludus documentation and apply content-only updates while preserving structure. Uses parallel research subagents that return evidence only — the main agent drafts all edits.
---

# Sync Ludus Skills With Upstream Docs

You are bringing this repository's skill reference files up to date with the official Ludus documentation at https://docs.ludus.cloud. The work is parallelized with subagents — one per skill — but **subagents only gather evidence**. They do not propose edit wording, they do not rate their own confidence, and they do not draft new content. The main agent is the only thing that composes text that ends up in a file, and it must always have seen the upstream page firsthand before doing so.

## Why this shape

An earlier version of this command let subagents propose finished edits with self-rated confidence. It produced: a hallucinated schema field (`primary_dns_server`) marked HIGH confidence, a "missing flag" report for a flag that was already present in the file, and "not found upstream" claims that were actually "I didn't look at the right page." Every one of those failures had the same root cause: delegated judgment without delegated evidence. This version fixes that by making subagents return **only** verifiable pointers and forcing the main agent to re-fetch before writing.

## Ground rules

- **Preserve structure.** No reorganization, no heading renames, no reordering, no new top-level sections, no new files. Only factual content changes: command names, flag names, field names, enumerated values, error messages, environment lists, default values, version-specific behavior, links.
- **Upstream is source of truth.** If the local reference disagrees with docs.ludus.cloud, the local reference is wrong — unless the upstream page contradicts the rest of the site (e.g., stale page still showing an old CLI shape).
- **No speculative edits.** Every applied change must have a verbatim upstream quote in the main agent's own context window at the moment of the edit. If you don't have the source text in front of you, re-fetch before editing.
- **Do not commit.** Stop after applying edits and summarize. The user reviews and commits.

## Step 1 — Inventory (main agent, no subagents, no web fetches)

Use `Glob` / `Read` locally to list the skills under `skills/` and their reference files. Build a mapping of `{skill, local_reference_path, upstream_entry_urls[]}` using the table below. If a new skill has been added since this command was written, add it to the inventory with its best-guess URL list and note that the mapping is unverified. If a skill has been removed, drop it.

**Canonical skill ↔ upstream URL mapping:**

| Skill | Local reference | Upstream entry URLs |
|---|---|---|
| `ludus-cli` | `skills/ludus-cli/references/commands.md` | `https://docs.ludus.cloud/docs/using-ludus/cli`, `https://docs.ludus.cloud/docs/quick-start/using-cli-locally`, `https://docs.ludus.cloud/docs/quick-start/testing-mode`, `https://docs.ludus.cloud/docs/quick-start/create-a-user`, `https://docs.ludus.cloud/docs/using-ludus/snapshots`, `https://docs.ludus.cloud/docs/using-ludus/blueprints`, `https://docs.ludus.cloud/docs/using-ludus/templates`, `https://docs.ludus.cloud/docs/using-ludus/roles`, `https://docs.ludus.cloud/docs/using-ludus/tags`, `https://docs.ludus.cloud/docs/using-ludus/sharing`, `https://docs.ludus.cloud/docs/using-ludus/file-share` |
| `range-config` | `skills/range-config/references/schema.md` | `https://docs.ludus.cloud/schemas/range-config.json`, `https://docs.ludus.cloud/docs/configuration`, `https://docs.ludus.cloud/docs/quick-start/testing-mode` |
| `environment-guide` | `skills/environment-guide/references/environments.md` | `https://docs.ludus.cloud/docs/category/environment-guides` (index — have the agent enumerate every linked environment page from here) |
| `troubleshooting` | `skills/troubleshooting/references/common-errors.md` | `https://docs.ludus.cloud/docs/category/-troubleshooting`, `https://docs.ludus.cloud/docs/troubleshooting/wireguard`, `https://docs.ludus.cloud/docs/troubleshooting/api-key-issues`, `https://docs.ludus.cloud/docs/troubleshooting/packer-cache-cleanup`, `https://docs.ludus.cloud/docs/troubleshooting/client`, `https://docs.ludus.cloud/docs/troubleshooting/network/` |

If the inventory step finds any URL in the table above returns 404, record it but do not attempt to guess replacements — pass the dead URL to the subagent so the subagent can report it.

## Step 2 — Dispatch research subagents in parallel

Send a **single message** containing one `Agent` tool call per skill. Use `subagent_type: "Explore"` with thoroughness `"medium"`. Each agent's job is **evidence collection only**. Adapt the template below per skill, substituting the absolute paths and the URL list from Step 1. Do **not** reword the output contract — it is load-bearing.

```
You are collecting evidence to audit a local skill reference file against the
official Ludus documentation. You are NOT editing files. You are NOT proposing
finished text. You are NOT rating your own confidence. Your job is to surface
pointers the main agent can verify.

LOCAL FILE: <absolute path to the skill's reference file>
SKILL SCOPE: <absolute path to the skill's SKILL.md — read first for scope>
UPSTREAM ENTRY URLS (fetch every one, plus any linked subpages that map to
content in the local file):
  - <url 1>
  - <url 2>
  - ...

--- METHOD ---

1. Read the SKILL.md to understand what the reference file is meant to cover.
2. Read the local file in full. Keep line numbers available — you will cite
   them.
3. For every upstream URL in the list above, call WebFetch. For each fetched
   page, also fetch any linked subpage that maps onto a section of the local
   file. Record the full list of URLs you actually fetched.
4. Compare the local file against the fetched upstream content.

--- OUTPUT CONTRACT ---

Return a markdown report with these sections, in this order. No prose
introduction. No summary. No self-assessment.

### Fetched URLs
Bullet list of every URL you actually fetched. Mark 404s with `[404]` and
redirects with `[REDIRECT → new-url]`.

### Discrepancies
For each discrepancy, one entry in this exact shape:

    - **file:line** `<absolute/path>:<line number>`
      **local (verbatim):** "<exact substring from the local file, copy-paste
      accurate, no paraphrase, no ellipsis in the middle>"
      **upstream (verbatim):** "<exact substring from the fetched upstream
      page, copy-paste accurate>"
      **source:** <url of the fetched page the upstream quote came from>

If you cannot provide a verbatim upstream quote, do NOT include the entry.
Flag it under "Uncertain" instead.

### Missing from local
For upstream material that has no counterpart in the local file. One entry per
missing item, in this shape:

    - **topic:** <one-line description>
      **source:** <url>
      **slots under local section:** <heading from the local file this would
      belong under, or "unknown">

Do NOT write the content that would be added. One line + URL. The main agent
will fetch and draft.

### Not found upstream
For local content you could not find on any page you fetched. One entry per
item, in this shape:

    - **file:line** `<path>:<line>` — "<local verbatim quote>"
      **searched:** <comma-separated list of URLs you checked for this>

"Not found" is only valid if you list the URLs you actually checked. If you
did not specifically search for an item, do not include it here.

### Uncertain
Anything you noticed but could not verify. One line each, URL if relevant.
The main agent will decide whether to investigate.

--- RULES ---

- Verbatim means verbatim. Copy-paste the string. No summarizing, no fixing
  typos, no normalizing whitespace inside the quote.
- Do not propose edit wording. Do not write "change X to Y". Report the two
  strings and let the main agent decide.
- Do not rate confidence. The absence/presence of a verbatim upstream quote
  is the confidence signal.
- Do not invent field names, flag names, or command names. If the upstream
  wording is ambiguous, put the item under "Uncertain" with the ambiguous
  quote.
- Keep the whole report under 800 words. Punch list over prose.
```

Dispatch all agents in one message so they run concurrently. Wait for every agent to return before moving on.

## Step 3 — Triage reports (main agent)

For each report:

1. Read the **Fetched URLs** section first. If an agent's fetched-URL list is missing entries from the mapping in Step 1, note it — some coverage is missing, so any "Not found upstream" entry from that agent is suspect.
2. Process **Discrepancies**. For each entry, confirm that:
   - The `local (verbatim)` string actually appears in the local file at the cited line. `Grep` for it if in doubt. Any mismatch means drop the entry and flag it.
   - The `upstream (verbatim)` quote looks plausible. If it references a field name, flag name, or command you have not personally seen this session, **re-fetch the source URL yourself** before planning the edit. This is non-negotiable. The old command's worst failure was pasting an agent-written field name without seeing upstream.
3. Process **Missing from local**. Treat every entry as a to-do for the main agent: `WebFetch` the URL, read the source, decide whether the addition fits the existing structure, and if so draft the addition yourself. Never paste an agent's prose into a file.
4. Process **Not found upstream**. Do NOT delete local content based on this. If the item looks genuinely stale, move it to the final summary as a flag for the user. If the `searched` list in the agent report is thin, assume the agent missed it and leave the local content alone.
5. Process **Uncertain**. These do not enter the edit pipeline at all. They go into the final summary for the user to decide on.

## Step 4 — Apply edits (main agent)

For each surviving edit:

- Use `Edit` (never `Write`) with the verbatim local string from the discrepancy entry as `old_string`.
- For content additions, draft the new text yourself from the upstream page you just re-fetched. Match the local file's tone and formatting. Slot it under an existing section — never introduce a new top-level heading.
- Do not touch `SKILL.md` files unless the main agent itself has verified a factual error there against a re-fetched upstream page.
- After each file's edits, re-read the touched region once to confirm headings, TOCs, and surrounding structure are intact.

**Gate before every `Edit` call:** ask yourself "do I have the upstream quote that justifies this change in my own context right now?" If the answer is no, re-fetch before editing. If the only source is the subagent's report, re-fetch.

## Step 5 — Summarize

Produce a final summary containing:

- **Files changed** — one line per file, with a one-line description of each change and the upstream URL.
- **Flagged for user review** — items that didn't meet the edit bar: uncertain entries, conflicting information, stale-looking local content, dead upstream URLs. Include the source URL or the relevant local file:line so the user can investigate.
- **Coverage gaps** — any upstream entry URL from Step 1 that an agent failed to fetch, with the skill it affected. This tells the user where the audit is weak.
- **Next step** — remind the user that nothing has been committed and ask whether to proceed with any of the flagged items.

## Reminders

- Do **not** commit. The user reviews and commits.
- Do **not** run `npx skills add` or any install / validation command unless the user asks.
- Do **not** invoke other skills (brainstorming, writing-plans, etc.). This is a targeted sync, not a design task.
- The subagents gather evidence. The main agent makes every decision and composes every byte of text that ends up in a file.
