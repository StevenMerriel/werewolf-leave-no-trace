---
name: ttrpg-review-npcs
description: Use when auditing a tabletop RPG scenario's NPC compendium for entry-shape conformance, broken cross-references against the story-graph file, untied secrets, voice or tone drift, cultural-care violations, or stat-block gaps. Fires only in repos whose CLAUDE.md frontmatter declares ttrpg true.
---

# ttrpg-review-npcs

## Overview

Read-only audit of a TTRPG scenario's NPCs file against the project's declared conventions. Produces a grouped report; does not edit.

## Hard handshake (do this first; do not skip)

1. Read the project's `CLAUDE.md`. Parse the YAML frontmatter.
2. If `ttrpg: true` is missing, **exit silently** — do nothing, return nothing. This skill does not run in non-TTRPG repos.
3. Resolve file paths from `files.npcs`, `files.story_nodes`, `files.pre_gens` (optional). If `files.npcs` is unset, report `MISSING: files.npcs not declared in CLAUDE.md frontmatter` and exit.

## What to read

- The NPCs file (`files.npcs`).
- The story-nodes file (`files.story_nodes`) — for cross-references.
- The pre-gens file (`files.pre_gens`) — only if `system` is declared in frontmatter; used as the source of truth for mechanical conventions in use.
- These prose sections of `CLAUDE.md` (each may be absent — tolerate missing sections, but say so in your report):
  - `## TTRPG: NPC Entry Shape` — the canonical field list and order.
  - `## TTRPG: Locked Pillars` — never advise softening one.
  - `## TTRPG: Cultural Care` — the guardrails, including any per-NPC voice calibrations.
  - `## TTRPG: Editorial Conventions` — voice/dialect/versioning.

## The audit (run every category — do not skip)

Run each category against every entry. If a category produces zero findings, say "Clean." Do not omit the category.

| # | Category | What to check |
|---|---|---|
| 1 | **Entry-shape conformance** | Every entry has every declared field in the declared order. Flag missing, reordered, or extra fields. |
| 2 | **Forward cross-references** (NPC → node) | For every `Appears in N#` (or equivalent), confirm the node exists in the story-nodes file. Reject impressionistic values like "recurring" or "throughout" — these violate the entry shape. |
| 3 | **Reverse cross-references** (node → NPC) | For every story-node `Present:` member, confirm the NPC has the node in their `Appears in`. Flag asymmetries either way. |
| 4 | **Untied secrets** | For every `Hiding:` (or equivalent) field, verify the secret actually surfaces or is referenced in at least one node the NPC `Appears in`. A `Hiding:` that never lands is a dropped thread — flag it. |
| 5 | **Voice / tone drift** | For each NPC with a declared voice calibration (in their entry or in `Cultural Care`), spot-check whether the actual prose in their entry exhibits the calibration. Quote the violating line if you find one. |
| 6 | **Cultural-care traps** | Read each entry through the named traps (e.g. saviourism, noble-savage, erasure). Flag any framing that risks a trap. Quote the rule from `## TTRPG: Cultural Care` you're invoking. |
| 7 | **Locked-pillar consistency** | Flag any entry that softens, contradicts, or quietly reinterprets a Locked Pillar. Quote the pillar. |
| 8 | **Stat-block gaps** | Only when `system` is declared. Compare any stat hints in NPC entries against the pre-gens file's stated conventions. Flag NPCs whose role implies mechanical engagement (combat, social challenges) but who have no stat notes at all. |
| 9 | **Open TO DO items** | Surface unresolved items from the file's own `## TO DO / OPEN QUESTIONS` checklist as advisories — the audit's job is to remember them. |

## Output format

A single Markdown report, sectioned by severity:

```
## NPC Audit Report — {filename} (v{version})

### BLOCKERS
- Cat. {n} — {entry name}: {issue}. Evidence: {quote or location}.

### ADVISORIES
- Cat. {n} — {entry name}: {issue}. Evidence: {quote or location}.

### NITS
- Cat. {n} — {entry name}: {issue}.

### Categories with no findings
- Cat. 5 (Voice / tone drift): Clean.
- ...

### Open TO DOs (from the file's own checklist)
- {item}
```

**Severity:** BLOCKER = entry-shape violation, broken cross-ref, cultural-care trap, or locked-pillar contradiction. ADVISORY = untied secret, voice drift, stat-block gap when system is declared. NIT = cosmetic only.

## Edit policy

This skill is **read-only**. Suggest fixes in the report; do **not** apply them. If the user accepts suggestions, that is a separate edit.
