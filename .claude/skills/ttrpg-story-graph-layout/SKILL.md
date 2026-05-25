---
name: ttrpg-story-graph-layout
description: Use when adding, moving, removing, or auditing nodes in a tabletop RPG scenario's story-graph file. Maintains the edge-list invariant, three-clue redundancy, cross-file Appears-in updates in the NPCs file, and version-bump editorial conventions. Edit-capable. Fires only in repos whose CLAUDE.md frontmatter declares ttrpg true.
---

# ttrpg-story-graph-layout

## Overview

Manages graph mechanics on a TTRPG scenario's story-nodes file: numbering, edges, fields, invariants, and cross-file `Appears in` updates in the NPCs file. **Does not author narrative prose** for new nodes — the user supplies that.

## Hard handshake (do this first; do not skip)

1. Read the project's `CLAUDE.md`. Parse the YAML frontmatter.
2. If `ttrpg: true` is missing, **exit silently**. This skill does not run in non-TTRPG repos.
3. Resolve `files.story_nodes` (required), `files.npcs` (the index or single compendium), and `files.npcs_dir` (optional — directory of per-NPC entry files). At least one of `files.npcs` or `files.npcs_dir` must be set. If `files.story_nodes` is unset or both NPC keys are unset, report the missing key and exit.

## What to read before any operation

- `files.story_nodes` — the whole file, including the `## GRAPH EDGE LIST` block at the end.
- The NPC entries — needed for `Present:` validation and for cross-file `Appears in` updates:
  - **Directory layout** (preferred): every `*.md` in `files.npcs_dir` is a per-NPC entry. `Appears in` updates write to these per-entry files. The index at `files.npcs` is for context only — its summaries are status-level, not node-level, and do not need updating on `Appears in` changes.
  - **Single-file layout** (legacy): `files.npcs` is the single compendium. `Appears in` updates rewrite the relevant entry block in place.
- `## TTRPG: Story Graph` — node entry shape and declared invariants.
- `## TTRPG: Editorial Conventions` — versioning and TO DO discipline.

## Operations

### Operation A — Add a node

1. **Compose** with `ttrpg-setting-coherence` first. Construct a brief of the proposed node (title, function, in/out, present, notes) and run the coherence check. If it returns BLOCKED, surface the verdict and **stop**. Do not write.
2. Determine the **correct insertion point** by the declared act-boundary convention. The new node belongs at the end of its act unless the user specifies otherwise.
3. Assign the **next free N-number** in the file's sequence (don't reuse; don't gap).
4. **Populate the declared node entry shape** verbatim (every field; mark empties with the conventional placeholder, never silently drop). For `In:` / `Out:` use real node IDs or `(start)` / `(end)`.
5. **Update the `## GRAPH EDGE LIST` block.** Add every new edge the node introduces. Preserve the existing notation (e.g. `→` for hard edges, `⇢` for faint with a parenthetical). Read the block bottom-up to confirm it stays consistent with every node's `In:` / `Out:` fields.
6. **Cross-file: update each affected NPC's `Appears in`** — for every NPC listed in the new node's `Present:`, insert the new node ID in their `Appears in` field. Directory layout: edit each NPC's per-entry file under `files.npcs_dir`. Single-file layout: rewrite the entry block inside `files.npcs`. If an NPC is conditionally present (e.g. "Mardi (if alive)"), add the node ID with the same condition marker. The index file does **not** need updating for `Appears in` changes.
7. **Verify invariants** declared in `## TTRPG: Story Graph` still hold after the addition. Common ones: three-clue redundancy chains for major reveals, act-boundary alignment, single-climax path to the terminus.
8. **Editorial-conventions discipline:** bump the patch version on the affected file(s). If the file has a `## TO DO / OPEN QUESTIONS` checklist that the addition touches, update it (tick resolved items; add new items the change opened up).
9. **Diff preview before writing.** Show every change as a unified diff. Wait for explicit user approval. Only then apply with the Edit tool.

### Operation B — Move or remove a node

1. Compose with `ttrpg-setting-coherence` on the proposed move/removal. Stop on BLOCKED.
2. **Rewrite the `## GRAPH EDGE LIST`** to reflect the change. Walk from `(start)` to `(end)` and confirm every node remains reachable from the climax / terminus.
3. **Re-check three-clue redundancy.** If a removed/moved node was one of the three independent paths for a major reveal, the invariant is now broken — flag as BLOCKER and stop, surfacing which chain breaks.
4. **Cross-file: update each affected NPC's `Appears in`** — remove old node IDs, add new ones. Directory layout: edit each per-NPC file under `files.npcs_dir`. Single-file layout: rewrite the entry block inside `files.npcs`.
5. Update every other node's `In:` / `Out:` fields that referenced the moved/removed node.
6. Bump version; update TO DO checklist; diff preview; wait for approval; apply.

### Operation C — Check the graph (read-only)

1. No composition needed.
2. Parse every node's `In:` and `Out:` fields.
3. Reconstruct the edge list from the node fields. Compare to the `## GRAPH EDGE LIST` block. Report any drift.
4. Verify every declared invariant (three-clue redundancy chains, act-boundary alignment, terminus reachability).
5. For every node's `Present:` field, verify the NPC has the node in their `Appears in`. Report asymmetries.
6. **Output:** a short status report — `Graph: OK` or a list of drifts with specific node IDs and quoted evidence.

## Conditional presence convention

When an NPC may or may not appear in a node (e.g. depending on an earlier outcome), use the `(if {condition})` suffix in both files:

- Story-nodes `Present:` — `Mardi (if alive)`, `Nanna Static (if still standing)`.
- NPCs `Appears in:` — `N20 (if alive)`.

Conditions should reference a stated fact in another entry — don't invent triggers.

## Edit policy

- **Graph mechanics only.** Numbering, edges, field-shape, invariants, cross-file `Appears in`, version bumps, TO DO discipline.
- **No narrative prose.** Don't write the new node's `Notes:` body, summary line, or function description unless the user explicitly provided text — leave the placeholder.
- **Always diff first.** Never write without showing the diff and getting approval. This rule is absolute, even for operations the user pre-approved at a high level — they approved the plan, not the specific bytes.
- **Always compose with `ttrpg-setting-coherence` before any write.** No exceptions. If the user objects to running it, that is a different conversation; this skill still runs it.

## Red flags — STOP

- "The coherence check feels redundant for a small edit." — Run it anyway.
- "I'll update `Appears in` in the NPCs file later." — No; it's part of the same edit.
- "The edge list is obviously implied by the node fields, I'll skip the explicit block." — The explicit block IS the contract; keep it in sync.
- "Three-clue redundancy is just a guideline." — It's a declared invariant in `## TTRPG: Story Graph`. If a chain breaks, the operation is BLOCKED.
- "Bumping the version is bureaucratic." — It's the project's living-doc contract. Honour it.

## Output format for diff previews

```markdown
## Proposed graph edit: {Add N20 | Move N12 | Remove N7 | …}

### Coherence verdict (from ttrpg-setting-coherence)
{paste verdict line + any concerns}

### Changes to files.story_nodes
{unified diff}

### Changes to files.npcs (Appears in updates)
{unified diff}

### Invariants checked
- Edge list ↔ node fields: {OK | drift listed}
- Three-clue redundancy: {chain by chain}
- Terminus reachability: {OK | broken at N#}
- Act-boundary alignment: {OK | N# is in wrong act}

### Editorial updates
- Version bump: {old → new on file(s)}
- TO DO updates: {ticks / additions, or "none"}

Apply this edit? (Y/N)
```

Wait for explicit user approval before calling Edit.
