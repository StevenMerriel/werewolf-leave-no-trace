# LEAVE NO TRACE — Story Graph

*Visual node-and-edge map of the scenario's story-graph. Companion to [README.md](README.md), which holds the per-node listings, the textual `GRAPH EDGE LIST` canonical, the act-grouped browsable lists, and the shared front matter.*

Renders natively on GitHub — open this file on the web UI to see the diagram. Each node label is `click`-linked to its per-node entry; clicking N8 in the rendered graph opens `n08-the-old-river-red-gum.md`.

```mermaid
flowchart TD
    subgraph ACT1["Act I — Gates Open"]
        N1["N1 — Arrival and the Gate"]
        N2["N2 — Volunteer Onboarding"]
        N3["N3 — The Opening Moot"]
        N4["N4 — The Jaggling's First Move"]
        N5["N5 — Rumours of the Camp"]
        N6["N6 — Act I Turn: a Warden Falls"]
    end
    subgraph ACT2["Act II — Dust and Smoke"]
        N7["N7 — The Jaggling's Grievance"]
        N8["N8 — The Old River Red Gum ★"]
        N9["N9 — Inside the Camp"]
        N10["N10 — The Camp's Engine"]
        N11["N11 — A Warden's Secret"]
        N12["N12 — Midpoint ★"]
        N13["N13 — The Fire Clock Turns"]
        N14["N14 — An Unholy Alliance"]
    end
    subgraph ACT3["Act III — The Burn"]
        N15["N15 — The Reckoning ★"]
        N16["N16 — The Effigy Burn"]
        N17["N17 — The Moot's Judgment ★"]
        N18["N18 — The Temple Burn"]
        N19["N19 — Decompression"]
    end

    N1 --> N2 --> N3
    N3 --> N4
    N3 --> N5
    N3 -.->|faint| N8
    N4 --> N6
    N5 --> N6
    N4 --> N7
    N5 --> N9
    N6 --> N7
    N6 --> N9
    N7 --> N8
    N7 --> N11
    N9 --> N10
    N9 --> N11
    N8 --> N12
    N10 --> N12
    N11 --> N12
    N7 --> N14
    N10 --> N14
    N12 --> N13
    N12 --> N14
    N13 --> N15
    N14 --> N15
    N15 --> N16 --> N17 --> N18 --> N19

    click N1 "n01-arrival-and-the-gate.md"
    click N2 "n02-volunteer-onboarding.md"
    click N3 "n03-the-opening-moot.md"
    click N4 "n04-the-jagglings-first-move.md"
    click N5 "n05-rumours-of-the-camp.md"
    click N6 "n06-act-i-turn-a-warden-falls.md"
    click N7 "n07-the-jagglings-grievance.md"
    click N8 "n08-the-old-river-red-gum.md"
    click N9 "n09-inside-the-camp.md"
    click N10 "n10-the-camps-engine.md"
    click N11 "n11-a-wardens-secret.md"
    click N12 "n12-midpoint-job-vs-right-thing.md"
    click N13 "n13-the-fire-clock-turns.md"
    click N14 "n14-an-unholy-alliance.md"
    click N15 "n15-the-reckoning.md"
    click N16 "n16-the-effigy-burn.md"
    click N17 "n17-the-moots-judgment.md"
    click N18 "n18-the-temple-burn.md"
    click N19 "n19-decompression.md"
```

## Conventions

- **Three act `subgraph`s** so the visual layout reflects act boundaries. Moving a node between acts means moving its declaration between subgraphs.
- **Hard edges** `-->` are the GRAPH EDGE LIST `→` arrows.
- **Faint edges** `-.->|faint|` are the seeded / dashed connections (currently only `N3 ⇢ N8` — the faint founding-wound seed from the opening moot).
- **Star (`★`)** marks key revelations / reversals / choices / climaxes — see the full marker text in each node's per-file H1 (`★KEY REVELATION★`, `★KEY REVERSAL★`, `★KEY CHOICE★`, `★CLIMAX / CHOICE★`).
- **`click`** handlers, one per node, point at the per-node file under [story/](.). Click navigation works in GitHub's rendered view.

## Consistency contract

This file is one of three structural surfaces declared in [../CLAUDE.md](../CLAUDE.md) `## TTRPG: Story Graph`. All three must agree:

1. Per-node `In:` / `Out:` fields in the [n*-*.md](.) entries.
2. The textual `## GRAPH EDGE LIST` block in [README.md](README.md).
3. The Mermaid `flowchart` above.

If you change one, change all three in the same commit. The `ttrpg-story-graph-layout` skill maintains this lockstep automatically when adding, moving, or removing nodes.
