---
ttrpg: true
system: "Werewolf: The Apocalypse 5e"
files:
  npcs: nonplayer_characters/README.md
  npcs_dir: nonplayer_characters/
  story_nodes: story/README.md
  story_nodes_dir: story/
  pre_gens: pregenerated_character_options/README.md
  pre_gens_dir: pregenerated_character_options/
  moot_tasks: moot_tasks/README.md
  moot_tasks_dir: moot_tasks/
  player_characters: player_characters/README.md
  player_characters_dir: player_characters/
  campaign_notes_dir: campaign_notes/
  setting_dir: setting/
---

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is **not a software codebase.** It is a tabletop RPG design project: *Leave No Trace*, a 3-session scenario for **Werewolf: The Apocalypse 5th Edition** set at *Emberlight*, an invented regional burn festival in the Australian bush. The repo holds living design documents — there is no build, lint, test, or formatter to run.

## Repository layout

- [nonplayer_characters/](nonplayer_characters/) — one file per NPC, plus a [README index](nonplayer_characters/README.md) with one-line summaries (currently v0.4). When adding an NPC, add both the file and the index entry.
- [pregenerated_character_options/](pregenerated_character_options/) — one file per pre-gen PC, plus a [README index](pregenerated_character_options/README.md) with the party-shape table, cross-party map, and designer notes (currently v0.2). When adding a pre-gen, add both the file and the table row.
- [story/](story/) — one file per node (N1–N19), plus a [README index](story/README.md) with the act-grouped node listing, the `GRAPH EDGE LIST`, and the backstory spine / clocks / cultural-care preamble (currently v0.9). The Mermaid story graph is split out into [`story/graph.md`](story/graph.md). When adding/moving/removing a node, update the per-node file, the index edge list, and the Mermaid graph in lockstep.
- [moot_tasks/](moot_tasks/) — one file per prepped Moot Task (T1–T4), plus a [README index](moot_tasks/README.md) (currently v0.1). Per-task files are optional — the headline overview in [`story/README.md`](story/README.md) under `## THE FOUR MOOT TASKS` is the GM minimum; prep per-task files as table-prep approaches. T1 (`t1-the-drop.md`) is the first prepped entry. T-task outcomes feed forward into story nodes (most consequentially T1 → N4 via the spirit-court).
- [player_characters/](player_characters/) — one file per live PC, plus a [README index](player_characters/README.md) (currently v0.1) and a [`party-shape-notes.md`](player_characters/party-shape-notes.md) auspice-shine audit. Live PCs are copies of pre-gens that diverge as the campaign progresses; pre-gens stay canonical and unchanged. Custom PCs follow the same PC Entry Shape. Stub files prefix with `_` (e.g. `_ahroun-stub.md`); rename once locked.
- [campaign_notes/](campaign_notes/) — one file per played session (`session-N-notes.md`), plus a [README index](campaign_notes/README.md) (currently v0.1) and a copyable [`session-1-notes-template.md`](campaign_notes/session-1-notes-template.md). GM-owned; records what was played (vs. what was planned), outcomes pinned forward, table feedback.
- [setting/](setting/) — empty; **planned per-entry split.** Confirm with the user before populating; when populating, preserve the entry shapes declared below.
- [.remember/](.remember/) — for the `remember` skill; gitignored.

No commits yet; no PR/CI workflow established.

## TTRPG: Locked Pillars

These are inviolable. Do **not** soften, rephrase, or quietly reinterpret without explicit user direction.

1. **Core question (verbatim, LOCKED):** *When peace depends on a silence, do you keep the peace or break the silence?*
2. **Volunteer pups, not Wardens.** The PCs are new Garou who have *volunteered* to help the Wardens run the festival. They are outsiders to the moot's history — that's why they (not the Wardens) can break its silence. The third act escalates them into authority **by clear sight, not by rank**.
3. **No saviour ending.** The founding wound is never *healed* by the players. The best outcome is: break the silence, name the wrong, relinquish self-appointed authority. No spirit grants the players absolution.

## TTRPG: Cultural Care

This story touches real, ongoing, painful Australian history. Handle with care, not for shock.

- **Scope.** The moral reckoning is the **Garou's** — colonising tribes facing an inherited wrong. The story is **not** about Aboriginal people, does not depict them, and does not speak for them. Engagement is with history, land, spirits, and canon.
- **Erasure guard.** The Bunyip **Garou tribe** was destroyed in canon; Aboriginal **peoples** are living and continuous. Hold that distinction in every line — the absence in the moot is a *Garou* absence.
- **The three named traps** (watch for them constantly): **saviourism, noble-savage, erasure.**
- **PC framing.** No PC appropriates Aboriginal culture; no PC is coded as Indigenous; no PC's arc is to "save" the wronged.
- **Voice — the Old River Red Gum / Bunyip-echo.** *Dry, specific, prickly, angry — never serene mystical wisdom.* It witnesses, and may acknowledge being heard; it does **not** forgive or absolve.

## TTRPG: NPC Entry Shape

Every NPC entry lives in its own file under [nonplayer_characters/](nonplayer_characters/) and follows this shape. Preserve it; new entries should match.

```markdown
# {Burn name} — {True name} {optional ★structural★ marker}

*(optional GM meta-note in italics, e.g. "(run as a complication, not a thread)")*

- **Faction/nature:** {tribe/auspice or spirit nature}
- **Role:** {what they do in the scenario}
- **Wants:** {their goal}
- **Hiding:** {what they conceal — often the entry's hook}
- **Stat notes:** {optional W5 mechanical hints}
- **Identifying:** {visual / vocal / behavioural descriptors that make the NPC recognisable at the table}
- **Voice:** {optional; for spirits and NPCs with locked tonal calibrations}
- **Appears in:** {N# list, T-task list, "shine moments", or "recurring"} **Status:** {alive / active / dwindling / etc.} {optional note}
- **Structural use:** {required only for ★structural★ entries — explains what plot work the NPC does and why a GM should plan around them}
```

**Spirits** use `Nature:` instead of `Faction/nature:`. The Bunyip-echo and a few other spirits include an explicit `Voice:` field for locked tonal calibrations.

**★structural★ marker.** Append `★structural★` to the H1 title for entries that carry plot weight beyond texture — characters who unlock specific clues, embody a structural mechanic, or whose absence in a scene changes the play. Mark sparingly. Every ★structural★ entry must include a `Structural use:` bullet explaining the plot work.

The [nonplayer_characters/README.md](nonplayer_characters/README.md) is the human-readable index — one-line summary per NPC linked to its file. The index may use H3 sub-headings inside H2 category sections to group entries by camp or function (e.g. `### Greeters & Crew`, `### Camp Pavlova`, `### Sunny's camp`). When you add an NPC, add both the file and the index entry; if you change a summary, keep it in sync with the entry it links to.

## TTRPG: PC Entry Shape

Every pre-generated PC lives in its own file under [pregenerated_character_options/](pregenerated_character_options/) and follows this shape. Preserve it; new entries should match.

```markdown
# {BURN} — {Real name}

*{Tribe} · {Auspice} · {Breed} · {pronouns} · {age}*

**Backstory.** {paragraph}

**Personality.** {paragraph}

**Why {pronoun} volunteered.** {paragraph}

**Starting kit.**

- **Rage X** · **Willpower Y** · **Harmony Z**
- Signature Skills: ...
- **Signature Gift:** ...
- **Possession:** ...

**Hooks.**

- *To another PC:* ...
- *To an NPC:* ...

**Secret.** {paragraph}
```

The bold lead-ins (`**Backstory.**`, `**Personality.**`, etc.) are inline emphasis at the start of their paragraphs — not headings. The italic subtitle line directly under the H1 is the at-a-glance metadata.

The [pregenerated_character_options/README.md](pregenerated_character_options/README.md) is the human-readable index — the *Party shape at a glance* table is the navigation surface (each burn name links to the per-PC file), plus the cross-party map, designer notes, and TO DO. When you add a pre-gen, add both the file and the table row.

## TTRPG: Player Character Live Document Shape

Once the campaign starts, **live PCs** live in [player_characters/](player_characters/) — one file per PC in actual play. Live PCs start as copies of files from [pregenerated_character_options/](pregenerated_character_options/) and diverge as choices are made at the table. The pre-gens stay canonical and unchanged; write campaign-time updates against the live files.

- **File shape.** Live PCs follow the same PC Entry Shape declared above. Custom-rolled PCs use the same shape.
- **Mark divergences from the pre-gen** in a small italic block under the H1: e.g. *(Live PC. Updated from pre-gen at Session 0: Signature Gift swapped from Persuasion to Call of the Ridden. Source: [`../pregenerated_character_options/hertz.md`](../pregenerated_character_options/hertz.md).)*
- **`## Session updates`** is the convention at the bottom of each live PC file — append dated H3 entries as the campaign progresses, linking to the matching `campaign_notes/session-N-notes.md`.
- **Stub files prefix with `_`** (e.g. `_ahroun-stub.md`) so they sort to the top as visible placeholders. Rename to `<burn-name>.md` once locked.
- **The [`party-shape-notes.md`](player_characters/party-shape-notes.md)** is the **auspice-shine audit** for the actual playing party — which scenes serve the party shape cleanly, which need broadening, and per-PC gift-to-scene wiring suggestions. Consult before prepping any scene.

## TTRPG: Story Graph

Every node lives in its own file under [story/](story/) and follows this shape. Preserve it; new nodes should match.

```markdown
# N{N} — {Title}

*Act {I/II/III} / {Location|Scene|Setpiece|Investigation|Revelation|Discovery|Choice|Crisis|Resolution|Denouement}.* {one-line summary}

- **Function:** {reveal / choice / escalate / setpiece / etc.}. **In:** {N# list or (start)} — **Out:** {N# list or (end)}
- **Present:** {NPC list, optional}
- **Clocks:** {affected clocks, optional}
- **Notes:** {optional}
```

Star markers (`★KEY REVELATION★`, `★KEY REVERSAL★`, `★KEY CHOICE★`, `★CLIMAX★`) stay in the H1 title alongside the node name.

**Three structural surfaces — must stay in lockstep:**

1. **Per-node `In:` / `Out:` fields** — the authoritative record of each edge, declared in the per-node file under `story/`.
2. **`## GRAPH EDGE LIST` block in [story/README.md](story/README.md)** — a single-line edge-list expression (`N1→N2→N3 · N3→N4 · …`). Must agree with every node's `In:` / `Out:`. Faint edges use `⇢` with a parenthetical like `(faint)`.
3. **Mermaid `flowchart TD` block in [story/graph.md](story/graph.md)** — the visual surface, in its own file alongside the index. One `subgraph` per act; `-->` for hard edges, `-.->|faint|` for faint edges; one `click N{N} "n{NN}-{slug}.md"` handler per node for navigation. Must agree with the edge list and with the per-node `In:` / `Out:` fields.

**Other invariants:**

- **Three-clue redundancy.** Major reveals must have three independent paths. Currently asserted in the index just below the `GRAPH EDGE LIST`:
  - *Founding wound* (N8) via N7, N11, faint N3.
  - *BSD scale* (N10) via N5, N9, N14.
- **Act boundaries.** N1–N6 = Act I. N7–N14 = Act II. N15–N19 = Act III. The act-grouped lists in the index (`## ACT I — …`), the Mermaid `subgraph`s, and the node numbering must agree.

**Deliberate placeholders** — do **not** quietly resolve these; surface them. Currently open: the **scenario title** (still "Leave No Trace" working title). Already resolved and locked: festival name (*Emberlight*); effigy name (*the Lyrebird* — mimicry-as-cover-for-the-deeper-thing); site flavour (dusty bush in the Murray catchment); great-spirit names (*Old Smoke*, *the Beckoning Deep*, *the Old River Red Gum / Bunyip-echo*).

The [story/README.md](story/README.md) is the human-readable index — shared front matter (Setting / Premise / Locked core question), Session 0 & Cultural Care, the backstory spine, the clocks, the node legend, the Mermaid graph, the act-grouped node listings, the `GRAPH EDGE LIST`, and the TO DO. When adding a node, update the per-node file, the index's act-grouped list, the `GRAPH EDGE LIST`, and the Mermaid graph in one atomic change.

## TTRPG: Moot Task Entry Shape

Every prepped Moot Task entry lives in its own file under [moot_tasks/](moot_tasks/) and follows this shape. Preserve it; new entries should match.

```markdown
# T{N} — {Title}

*{Daypart / timing context}.* {one-line summary}

- **Function:** {what plot work this task does in the scenario}.
- **Camps/parties:** {who's involved on the human side}.
- **Spirits:** {totems / spirits and their roles}.
- **Outcomes:** {short list of outcome states, or pointer to outcome matrix inline below}.
- **Feeds into:** {N# nodes this task's outcome affects, and how}.
- **Present:** {NPC list, optional}.
- **Clocks:** {affected clocks, optional}.
- **Notes:** {optional}.
```

The headline block above is **mandatory** if the task gets a per-file prep. The thirteen-section extended template (see [`story/_node-template.md`](story/_node-template.md)) carries through unchanged for richly prepped tasks; copy it into the per-task file and fill it in (numbering can start fresh as §1–§13 or extend with task-specific reference sections such as §Drop Bear cosmology, §What actually happened, §Outcome matrix — see [`moot_tasks/t1-the-drop.md`](moot_tasks/t1-the-drop.md) for the worked example).

**Optional per-task prep is the norm.** Most tasks live as the paragraph-tier overview in [`story/README.md`](story/README.md) under `## THE FOUR MOOT TASKS` until the GM is sitting down to prep that session. Grow a task from overview to prepped file when (a) the task carries structural weight at a specific node — T1's outcome-matrix wires directly into N4; (b) the task has its own cosmology / vocabulary / setpiece worth pre-loading; or (c) the table session is imminent.

The [moot_tasks/README.md](moot_tasks/README.md) is the human-readable index — one-line summary per task linked to its file (or to the `story/README.md` overview section for unprepped tasks). When you add a prepped per-task file, update both the file and the index entry.

## TTRPG: Node Detail Template

Per-node files can be richly prepped using a thirteen-section extended template, kept as [story/_node-template.md](story/_node-template.md). The template covers everything a GM wants at the table for a high-prep node: scene snapshot, opening read-aloud, setting palette, beats, NPC engagement, foreshadow inventory, FAQ, Gift opportunities, Form & Veil considerations, Rage triggers, transition, pacing markers, GM notes.

- **The headline block** (`# N{N} — {Title}` plus the italic Act/Type subtitle and the `Function:` / `In:` / `Out:` / `Present:` / `Clocks:` / `Notes:` bullets) is **mandatory** — every node has at least this, because the story-graph skill reads it and the `GRAPH EDGE LIST` invariants depend on it.
- **The thirteen extended sections are optional.** Use them when a node is being prepped for actual play and the GM needs depth. Drop sections that don't apply — the template is not a checklist that must be filled.
- **When to grow a node from headline-only to full template:** when you're sitting down to prep a specific table session and you need the texture. Skeleton nodes far from prep are fine as headline-only.
- **The template is a starting point.** Copy `story/_node-template.md` into the per-node file and fill it in. Don't link to or reference the template from the per-node file — pull the structure in.

The skills (`ttrpg-story-graph-layout` in particular) only care about the headline block. The extended sections live alongside but don't change the graph mechanics.

## TTRPG: Editorial Conventions

- **Australian English** spelling and idiom throughout.
- **Living-doc pattern.** Every doc opens with a version line (`v0.x`) and closes with a `## TO DO / OPEN QUESTIONS` checklist. On a substantive change, **bump the patch version** and update the relevant checklist items (tick what's now resolved; add what the change opened up).
- **Tone is calibrated per-spirit / per-NPC.** Honour the calibrations stated in their entries (e.g., the Bunyip-echo voice above; Cooee's "comic-eerie"; Sunny "everything hidden, magnetic"). When in doubt, match the entry; do not impose a generic register.
- **Affordances, not prescribed actions.** Scenes describe **situations** (what's happening), **affordances** (what tools the PCs' Gifts / Skills / forms make available), and **consequences** (what each kind of engagement produces). Scenes do **not** prescribe specific PC actions ("Hertz does X", "the Ahroun shifts to Crinos"). The scenario creates triggers; the players choose responses. This applies to combat shifts, Gift uses, social engagement, perception choices, and *especially* to Rage triggers and form choices — those are player decisions driven by Rage checks at the table, not pre-baked outcomes. When rewriting §4 Beats, §8 Gift opportunities, and §10 Rage triggers, write them as situations + affordances + consequences; never as "this PC does this." See [`story/n06-act-i-turn-a-warden-falls.md`](story/n06-act-i-turn-a-warden-falls.md) for the worked example.

## TTRPG: Campaign Notes

Session-by-session play logs live in [campaign_notes/](campaign_notes/) — one file per played session, GM-owned.

- **Naming convention:** `session-N-notes.md` where N is the session number.
- **A pre-filled template** lives at [`session-1-notes-template.md`](campaign_notes/session-1-notes-template.md) — copy it for each new session.
- **What to record:** date; PCs present; scenes hit in order (with one-line plan-vs-play summary per scene); key player choices; outcomes pinned forward (state flags for future sessions); spirit-side standings; cliffhanger / where we left off; table feedback; TODOs for next prep.
- **Cross-references** to the canonical design surfaces (story nodes, NPCs, moot tasks) are by relative link. The `campaign_notes/` directory records *what was played*; the rest of the repo records *what was planned*.

## System notes (W:tA 5e)

- Rage is auspice-determined at creation (Ahroun 5 / Galliard 4 / Philodox 3 / Theurge 2 / Ragabash 1).
- Willpower = Composure + Resolve; Harmony defaults to 7 for Homid Garou; starting rank is **Cliath**; Renown starts at 1 in the auspice's primary category (Glory / Honor / Wisdom).
- Keep any new mechanical content W5-conformant; the [Pre-Gens header](Leave-No-Trace_Pre-Gens.md) is the local source of truth for conventions in use.

## Skills available

This repo bundles three TTRPG-design skills under [.claude/skills/](.claude/skills/) so they ship with the repo. Each fires only when this file's frontmatter declares `ttrpg: true`.

- **`ttrpg-review-npcs`** — use when auditing the NPC entries under [nonplayer_characters/](nonplayer_characters/) for entry-shape conformance, broken cross-references against the story-nodes file, voice drift, untied secrets, or stat-block gaps. Read-only / advisory.
- **`ttrpg-setting-coherence`** — use **before** applying any substantive content edit, to check the change against the Locked Pillars and Cultural Care sections above. Returns APPROVED / APPROVED WITH NOTES / BLOCKED. Read-only / advisory.
- **`ttrpg-story-graph-layout`** — use when adding, moving, or removing nodes in [Leave-No-Trace_Story-Nodes.md](Leave-No-Trace_Story-Nodes.md). Maintains the `GRAPH EDGE LIST` invariant, the three-clue redundancy chains, and `Present:` cross-references. Edit-capable; composes with `ttrpg-setting-coherence` before any write.

## Tooling

- **Markdown linter:** [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) via [pre-commit](https://pre-commit.com), runs against staged Markdown files on every commit. Rules in [.markdownlint-cli2.jsonc](.markdownlint-cli2.jsonc); hook config in [.pre-commit-config.yaml](.pre-commit-config.yaml).
- **One-time setup per clone:** `pip install pre-commit && pre-commit install` (or `brew install pre-commit && pre-commit install`).
- No build, test, or formatter — content is plain Markdown.
