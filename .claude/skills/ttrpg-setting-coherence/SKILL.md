---
name: ttrpg-setting-coherence
description: Use when evaluating a proposed change to a tabletop RPG scenario against the project's locked design pillars, cultural-care guardrails, named-entity canon, or declared voice and tone calibrations. Also invoked by other ttrpg-* skills before they write. Returns APPROVED, APPROVED WITH NOTES, or BLOCKED. Fires only in repos whose CLAUDE.md frontmatter declares ttrpg true.
---

# ttrpg-setting-coherence

## Overview

Read-only verdict on a proposed content change. Catches violations of locked design pillars, cultural-care guardrails, named-entity canon, and per-entity voice calibrations. Does not author.

## Hard handshake (do this first; do not skip)

1. Read the project's `CLAUDE.md`. Parse the YAML frontmatter.
2. If `ttrpg: true` is missing, **exit silently**. This skill does not run in non-TTRPG repos.
3. Resolve `files.npcs`, optional `files.npcs_dir`, `files.story_nodes`, optional `files.story_nodes_dir`, optional `files.setting_dir`.

## What to read

- The proposed change (the user supplies this — diff, draft, or plain-English description).
- These prose sections of `CLAUDE.md`:
  - `## TTRPG: Locked Pillars` — inviolable.
  - `## TTRPG: Cultural Care` — guardrails.
  - `## TTRPG: NPC Entry Shape` and `## TTRPG: Story Graph` — for entity-shape consistency.
  - `## TTRPG: Editorial Conventions` — voice, dialect, versioning.
- The NPC entries:
  - If `files.npcs_dir` is set, the relevant per-NPC entry files in that directory (and the index at `files.npcs` for context).
  - Otherwise `files.npcs` as a single compendium.
  - Use these for entity-canon and per-entity voice calibrations.
- The story nodes:
  - If `files.story_nodes_dir` is set, the relevant per-node entry files in that directory (and the index at `files.story_nodes` for context — it carries the `GRAPH EDGE LIST`, Mermaid graph, and shared front matter).
  - Otherwise `files.story_nodes` as a single compendium.
  - Use these for entity-canon and any voice calibrations declared in node `Notes:`.
- Any `files.setting_dir` content.

## Verbatim-lock rule (the most important rule in this skill)

If `## TTRPG: Locked Pillars` quotes text as **verbatim locked** (or uses the words "locked", "LOCKED", "verbatim", or appears as a quoted exact string presented as a contract), then **any change to the literal string is BLOCKED**, even if the change is "thematically equivalent" or "stronger" or "clearer." Verbatim means verbatim.

Common rationalizations to reject:
- "The new wording preserves the meaning." — Irrelevant. The contract is the words.
- "It's a clarification, not a rewrite." — A change is a change.
- "The author probably intended this flexibility." — If they did, they wouldn't have locked it.
- "It's a small improvement." — Still BLOCKED.

If the user wants to change a locked pillar, that is a separate conversation requiring explicit unlock from a human author — not a coherence check.

## The check (run every category — do not skip)

| # | Category | What to check |
|---|---|---|
| 1 | **Verbatim-locked text** | For any text declared verbatim-locked in `Locked Pillars`, does the change alter the literal string? If yes → BLOCK with the original and proposed text quoted side-by-side. |
| 2 | **Locked-pillar substance** | For each pillar (verbatim or not), does the change soften, contradict, invert, or quietly reinterpret it? Quote the pillar text. |
| 3 | **Cultural-care guardrails** | For each rule in `Cultural Care`, does the change risk a violation? Quote the specific rule on a hit. Be especially strict on declared traps (e.g. saviourism, noble-savage, erasure) and on scope rules (e.g. "the story is not about X"). |
| 4 | **Named-entity canon** | Does the change introduce or rename a place, spirit, faction, or NPC that conflicts with what's already in `files.npcs` or `files.story_nodes`? Flag conflicts; surface deliberate placeholders that the change is silently resolving. |
| 5 | **Per-entity voice calibrations** | For each entity the change touches, check the calibration declared in its entry (e.g. "dry, prickly, angry — never serene mystical wisdom"). Quote the calibration; quote the offending new line. |
| 6 | **Cross-arc consistency** | Read the change through every node the affected entity appears in. Does the new line contradict a behaviour or tone established elsewhere? |
| 7 | **Cascade impact** | If the change touches a pillar, guardrail, or major entity, what *else* in the docs would need to change to stay coherent? Surface the cascade — don't fix it. |

## Verdict format

A single, short report. Always lead with the verdict line.

```markdown
## Coherence Verdict: {APPROVED | APPROVED WITH NOTES | BLOCKED}

### Concerns
- **[BLOCKER / NOTE]** Cat. {n} — {one-line summary}.
  - Rule: "{quoted text from CLAUDE.md or the relevant entry}"
  - Change: "{quoted text from the proposal}"
  - Why this hits the rule: {one sentence}.

### Cascade (only if Cat. 7 surfaced anything)
- {file or section that would need to change to keep the docs coherent}

### What I did not check
- {anything outside this skill's scope that the user might want a human eye on}
```

## Verdict rules (no exceptions)

- **Any BLOCKER → verdict is `BLOCKED`.** Not "APPROVED with a fix-it note." Not "APPROVED if you change X first." A blocker blocks the whole change.
- **Verdict is `APPROVED WITH NOTES`** only when there are zero blockers but at least one note worth raising.
- **Verdict is `APPROVED`** only when categories 1–6 are all clean.
- Cat. 7 (Cascade) and "What I did not check" do not affect the verdict line; they're context for the user.

## Red flags — STOP and BLOCK

If you find yourself thinking any of these, the verdict is BLOCKED:

- "The pillar is locked, but this change is still in the spirit of it."
- "The cultural-care rule is strict, but this case is different."
- "The voice calibration is clear, but the new line is so well-written…"
- "Approving with a note to fix the worst part is enough."

Violating the letter of a locked pillar is violating the spirit of a locked pillar.

## Edit policy

This skill is **read-only**. Verdict only. Does not draft fixes, does not apply the change, does not propose alternative wording. If the user wants the change reworked, that is a separate authoring task.
