---
name: ttrpg-story-graph-layout
description: Use when adding, moving, removing, or auditing nodes in a tabletop RPG scenario's story-graph file. Maintains the edge-list invariant, three-clue redundancy, cross-file Appears-in updates in the NPCs file, and version-bump editorial conventions. Edit-capable. Fires only in repos whose CLAUDE.md frontmatter declares ttrpg true.
---

# ttrpg-story-graph-layout

## Overview

Manages graph mechanics on a TTRPG scenario's story nodes (per-node files in `files.story_nodes_dir` plus an index, or a legacy single compendium at `files.story_nodes`): numbering, edges, fields, invariants, the Mermaid `flowchart` in the index, and cross-file `Appears in` updates in the NPCs file. **Does not author narrative prose** for new nodes — the user supplies that.

## Hard handshake (do this first; do not skip)

1. Read the project's `CLAUDE.md`. Parse the YAML frontmatter.
2. If `ttrpg: true` is missing, **exit silently**. This skill does not run in non-TTRPG repos.
3. Resolve `files.story_nodes` (required — index or single compendium), `files.story_nodes_dir` (optional — directory of per-node entry files), `files.npcs` (the index or single compendium), and `files.npcs_dir` (optional — directory of per-NPC entry files). At least one of `files.npcs` or `files.npcs_dir` must be set. If `files.story_nodes` is unset or both NPC keys are unset, report the missing key and exit.

## What to read before any operation

- The story nodes — three structural surfaces (per the `## TTRPG: Story Graph` declaration):
  - **Directory layout** (preferred): every `*.md` in `files.story_nodes_dir` is a per-node entry except for the index and the graph file. New nodes are written as new files here. `In:` / `Out:` updates rewrite the per-node file in place. The index at `files.story_nodes` carries the `GRAPH EDGE LIST` block, the act-grouped node listing, and the shared front matter. The Mermaid `flowchart` lives in a sibling file — by convention `graph.md` in the same directory as the index (`{files.story_nodes_dir}/graph.md`).
  - **Single-file layout** (legacy): `files.story_nodes` is the single compendium containing every node as an H3 section *and* the `GRAPH EDGE LIST` block at the bottom; no separate graph file.
- The NPC entries — needed for `Present:` validation and for cross-file `Appears in` updates:
  - **Directory layout** (preferred): every `*.md` in `files.npcs_dir` is a per-NPC entry. `Appears in` updates write to these per-entry files. The index at `files.npcs` is for context only — its summaries are status-level, not node-level, and do not need updating on `Appears in` changes.
  - **Single-file layout** (legacy): `files.npcs` is the single compendium. `Appears in` updates rewrite the relevant entry block in place.
- `## TTRPG: Story Graph` — node entry shape and declared invariants (three structural surfaces, three-clue redundancy, act boundaries).
- `## TTRPG: Editorial Conventions` — versioning and TO DO discipline.

## Operations

### Operation A — Add a node

1. **Compose** with `ttrpg-setting-coherence` first. Construct a brief of the proposed node (title, function, in/out, present, notes) and run the coherence check. If it returns BLOCKED, surface the verdict and **stop**. Do not write.
2. Determine the **correct insertion point** by the declared act-boundary convention. The new node belongs at the end of its act unless the user specifies otherwise.
3. Assign the **next free N-number** in the file's sequence (don't reuse; don't gap).
4. **Populate the declared node entry shape** verbatim (every field; mark empties with the conventional placeholder, never silently drop). For `In:` / `Out:` use real node IDs or `(start)` / `(end)`.
   - **Directory layout:** create a new file at `files.story_nodes_dir`/`n{NN}-{kebab-title}.md` (zero-padded). The H1 is `# N{N} — {Title}`; star markers stay in the title.
   - **Single-file layout:** insert a new H3 block at the correct position inside `files.story_nodes`.
5. **Update the `## GRAPH EDGE LIST` block** in the index (directory layout) or at the bottom of the compendium (single-file). Add every new edge the node introduces. Preserve the existing notation (`→` hard, `⇢` faint with a parenthetical). Read the block bottom-up to confirm it stays consistent with every node's `In:` / `Out:` fields.
6. **Update the Mermaid `flowchart` block** (directory layout only) in the sibling graph file (`{files.story_nodes_dir}/graph.md`):
   - Add the new node declaration inside the appropriate act `subgraph`: `N{N}["N{N} — {Short Title}"]`.
   - Add every new edge: `-->` for hard edges, `-.->|faint|` for faint.
   - Add a `click N{N} "n{NN}-{kebab-title}.md"` navigation handler.
   - Verify the act subgraph still groups correctly (no node ends up in the wrong act).
7. **Cross-file: update each affected NPC's `Appears in`** — for every NPC listed in the new node's `Present:`, insert the new node ID in their `Appears in` field. Directory layout: edit each NPC's per-entry file under `files.npcs_dir`. Single-file layout: rewrite the entry block inside `files.npcs`. If an NPC is conditionally present (e.g. "Mardi (if alive)"), add the node ID with the same condition marker. The NPC index does **not** need updating for `Appears in` changes.
8. **Verify invariants** declared in `## TTRPG: Story Graph` still hold after the addition. The three structural surfaces (per-node `In:`/`Out:`, `GRAPH EDGE LIST`, Mermaid `flowchart`) must agree. Plus: three-clue redundancy chains for major reveals, act-boundary alignment, single-climax path to the terminus.
9. **Editorial-conventions discipline:** bump the patch version on the affected file(s) — primarily the index (`files.story_nodes`) in the directory layout. If the file has a `## TO DO / OPEN QUESTIONS` checklist that the addition touches, update it (tick resolved items; add new items the change opened up).
10. **Diff preview before writing.** Show every change as a unified diff — new per-node file, index edge-list hunk, index Mermaid hunk, NPC `Appears in` hunks. Wait for explicit user approval. Only then apply with the Write / Edit tools.

### Operation B — Move or remove a node

1. Compose with `ttrpg-setting-coherence` on the proposed move/removal. Stop on BLOCKED.
2. **Rewrite the `## GRAPH EDGE LIST`** in the index (directory layout) or compendium (single-file). Walk from `(start)` to `(end)` and confirm every node remains reachable from the climax / terminus.
3. **Update the Mermaid `flowchart` block** (directory layout only): rewrite the affected edges. On removal, delete the node declaration and its `click` handler. On a move between acts, move the node declaration into the correct `subgraph`.
4. **Re-check three-clue redundancy.** If a removed/moved node was one of the three independent paths for a major reveal, the invariant is now broken — flag as BLOCKER and stop, surfacing which chain breaks.
5. **Cross-file: update each affected NPC's `Appears in`** — remove old node IDs, add new ones. Directory layout: edit each per-NPC file under `files.npcs_dir`. Single-file layout: rewrite the entry block inside `files.npcs`.
6. **Update every other node's `In:` / `Out:` fields** that referenced the moved/removed node. Directory layout: edit each affected per-node file under `files.story_nodes_dir`. Single-file layout: rewrite each H3 block in the compendium.
7. **On removal: delete the per-node file** under `files.story_nodes_dir` (directory layout) and update the act-grouped list in the index. **On move between acts:** rename the per-node file if the act prefix in the filename changes (rare — file names use N# not act, so usually no rename needed) and move the list entry in the index.
8. Bump version; update TO DO checklist; diff preview; wait for approval; apply.

### Operation C — Check the graph (read-only)

1. No composition needed.
2. Parse every node's `In:` and `Out:` fields. Directory layout: walk every `*.md` in `files.story_nodes_dir`. Single-file layout: parse each H3 block in `files.story_nodes`.
3. Reconstruct the edge list from the per-node fields. Compare to the `## GRAPH EDGE LIST` block (in the index for directory layout, at the bottom of the compendium for single-file). Report any drift.
4. **Three-surface consistency check** (directory layout): parse the Mermaid `flowchart` in `{files.story_nodes_dir}/graph.md`. Verify every Mermaid edge corresponds to an entry in the `GRAPH EDGE LIST` and to a per-node `In:` / `Out:` field, and vice versa. Verify every Mermaid `click` handler points at a file that exists. Report any drift across the three surfaces.
5. Verify every declared invariant (three-clue redundancy chains, act-boundary alignment, terminus reachability).
6. For every node's `Present:` field, verify the NPC has the node in their `Appears in`. Report asymmetries.
7. **Output:** a short status report — `Graph: OK` or a list of drifts grouped by surface (per-node fields / edge list / Mermaid / NPC cross-refs) with specific node IDs and quoted evidence.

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

### New / changed per-node files (files.story_nodes_dir)
{unified diff per affected per-node file, or full content for new files}

### Changes to the index (files.story_nodes)
{unified diff covering GRAPH EDGE LIST hunk, act-grouped list hunk, version bump}

### Changes to the Mermaid graph ({files.story_nodes_dir}/graph.md)
{unified diff covering node declarations inside subgraphs, edges, click handlers}

### Changes to NPC entries (files.npcs_dir — Appears in updates)
{unified diff per affected NPC file}

### Invariants checked
- Three-surface consistency (per-node fields ↔ edge list ↔ Mermaid): {OK | drift listed}
- Three-clue redundancy: {chain by chain}
- Terminus reachability: {OK | broken at N#}
- Act-boundary alignment: {OK | N# is in wrong act / wrong subgraph}

### Editorial updates
- Version bump: {old → new on file(s)}
- TO DO updates: {ticks / additions, or "none"}

Apply this edit? (Y/N)
```

Wait for explicit user approval before calling Write / Edit.

## Mermaid graph format (directory layout)

The visual surface lives in its own file alongside the index — by convention `graph.md` in `files.story_nodes_dir` (i.e. `{files.story_nodes_dir}/graph.md`) — as a fenced block with language `mermaid`. The structure has three contracts:

- **One `subgraph` per act**, with a descriptive label. Example: `subgraph ACT2["Act II — Dust and Smoke"]`. Every node declaration goes inside the subgraph for its act. Moving a node between acts means moving its declaration between subgraphs.
- **Node declarations** use the form `N{N}["N{N} — {Short Title}"]`. Star markers may be compressed to a single `★` in the visible label (the per-node file's H1 carries the full marker text). The N-number prefix is mandatory.
- **Edges** use Mermaid arrow syntax:
  - `-->` for a hard edge (`→` in the GRAPH EDGE LIST).
  - `-.->|faint|` for a faint / seeded edge (`⇢` in the GRAPH EDGE LIST). The `|faint|` label is the convention; preserve it.
- **Click handlers** sit at the bottom of the block, one per node: `click N{N} "n{NN}-{kebab-title}.md"`. They make the graph a navigation surface.

When you modify the graph, preserve all four contracts. The Operation C "three-surface consistency" check verifies them.
