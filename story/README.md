# LEAVE NO TRACE — Story Nodes

*Working title. Werewolf: The Apocalypse, 3-session scenario. Living doc — v0.4.*

**Setting:** *Emberlight*, a regional burn in the Australian bush, on/beside an ancient spirit moot. Keep the fictional location deliberately invented/unspecific.
**Premise (player-facing):** The players are new Garou — enthusiastic pups who have volunteered to help **the Wardens**, a small pack that each year recruits volunteers to run the festival. They are handed a clear job (help the moot close cleanly by the Temple burn).
**Premise (GM-side truth):** The Wardens are a dwindling pack, struggling to grapple with a history they inherited from the destroyed Bunyip. Revealed in play (~N11), never in the pitch.

**Core question (LOCKED):** *When peace depends on a silence, do you keep the peace or break the silence?*

**Why volunteer pups, not Wardens:** a silence is kept by those trained to keep it; newcomers are who *can* break one. The third act must escalate the pups into authority by **clear sight**, not rank — the Wardens fall/falter, and the moot turns to the ones not implicated in the lie.

**Open placeholders:** festival name, effigy name, exact site, scenario title; final names for *Old Smoke* and *the Deep*.

Per-node entries live in this directory. Each follows the Story Graph entry shape declared in [../CLAUDE.md](../CLAUDE.md). The Mermaid graph below is the visual surface — click any node to jump to its file.

---

## SESSION 0 & CULTURAL CARE

This story touches real, ongoing, painful Australian history. Handle with care, not for shock.

- Open Session 0 (ideally every session) with a genuine **Acknowledgement of Country** for the land the group is actually playing on.
- Agree **lines** (never on screen) and **veils** (off screen) — frontier violence is a strong veil/line candidate.
- Adopt a no-questions-asked pause tool (X-card or Script Change), usable by anyone anytime.
- Name the three traps aloud so the whole table watches for them: **saviourism, noble-savage, erasure.**
- **Scope:** the moral reckoning is the *Garou's* — the colonising tribes facing an inherited wrong. The story is not about Aboriginal people and does not depict or speak for them; engagement is with history, land, spirits, and canon.
- **Erasure guard:** the Bunyip *Garou tribe* was destroyed in canon; Aboriginal *peoples* are living and continuous. Hold that distinction; the absence in the moot is a *Garou* absence.
- **No saviour ending:** the founding wound is never *healed* by the players. Best outcome = break the silence, name the wrong, relinquish authority. No spirit grants the players absolution.

---

## BACKSTORY SPINE *(working model — confirm)*

**Root cause — the Deep is exhausted from holding a silence.** The Wardens have run the moot the comfortable way: tilted toward water/growth/joy, leaning on the billabong-spirit **the Deep** to quietly soothe the angry and dry spirits — including whatever stirred after the Bunyip's destruction. The Deep faded not from neglect but from *overwork in service of a lie*. Cascade:

- Lost pact-party → power vacuum → the jaggling **The Wait** rises and contests the pact (the immediate crack).
- The deeper, longer-suppressed grievance over the Bunyip's destruction surfaces behind that crack (the founding wound).
- Parched land → extreme fire danger → **Old Smoke** is hungry, hard to keep controlled.

**Aggravators (what tips the Deep over *this year*):**

- *Extraction (foreground):* a Pentex front (the same Wyrm-tendril as Brandon's "Endron" camp) drains the broader water system via data-centre cooling / fracking / irrigation. One enemy, two hands; a tangible investigation lead.
- *Festival imprint (reserve for the "debris" discussion):* attendees leave no physical trace but a lasting spiritual one.

**Reframe note:** the cycle-imbalance theme is about the *Wardens'* partiality (always choosing the pleasant half), NOT a lost age of Indigenous harmony.

---

## THE CLOCKS

Advance whether or not the players act. Keep visible (the What/Where/When handout doubles as a countdown).

- **Moot Clock** — time until the moot must close cleanly (Temple burn, Day 5).
- **Fire Clock** — rising fire danger; tied to Old Smoke's pact. A total fire ban blocking the Effigy Burn = no cleansing, and Old Smoke may burn uncontrolled.
- **Infection Clock** — the BSD camp's spread; corrupted attendees, feral-pest Banes, consumed Warden time.
- **First Change Clock (Mango)** — fed by the Infection Clock; if ignored she Changes in the Effigy Burn crowd (N16).

---

## NODE LEGEND

**Act / Type** — **Function** (reveal / choice / escalate) — **In** — **Out** — **Present** — **Clocks** — **Notes**.

---

## Story Graph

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

Edge style: solid `-->` is a hard edge; dashed `-.->|faint|` is a faint / seeded edge (currently only `N3 ⇢ N8`). Star (`★`) marks key revelations / reversals / choices / climaxes.

---

## ACT I — "Gates Open" (Session 1 · Days 1–2)

- [N1 — Arrival and the Gate](n01-arrival-and-the-gate.md) — *Location.* Players arrive at Emberlight. Greeter ritual, dust, the bush, tone-setting.
- [N2 — Volunteer Onboarding: the Job](n02-volunteer-onboarding.md) — *Scene.* The Wardens welcome the pups as volunteers and assign the four-task list.
- [N3 — The Opening Moot](n03-the-opening-moot.md) — *Setpiece.* Players witness/renew the core pact, including the keystone pact with Old Smoke.
- [N4 — The Jaggling's First Move](n04-the-jagglings-first-move.md) — *Scene.* The Wait refuses a term: the old pact bound its predecessor, not it.
- [N5 — Rumours of the Camp](n05-rumours-of-the-camp.md) — *Scene.* Everyone raves about one theme camp; an attendee returns "changed." Mango is among its guests.
- [N6 — Act I Turn: a Warden Falls](n06-act-i-turn-a-warden-falls.md) — *Setpiece.* A Warden is incapacitated — likely Nanna Static.

## ACT II — "Dust and Smoke" (Session 2 · Day 3)

- [N7 — The Jaggling's Grievance](n07-the-jagglings-grievance.md) — *Investigation.* The Wait's claim proves *legitimate*; behind the procedural crack lies the older, suppressed grievance.
- [N8 — The Old River Red Gum  ★KEY REVELATION★](n08-the-old-river-red-gum.md) — *Revelation.* The founding wound: the moot sits on Country whose original Garou custodians, the Bunyip, were destroyed by other Garou.
- [N9 — Inside the Camp](n09-inside-the-camp.md) — *Investigation.* Players infiltrate the BSD camp — genuinely the best camp on the playa.
- [N10 — The Camp's Engine](n10-the-camps-engine.md) — *Discovery.* The hidden mechanism — spiral pit, hypnotic beat, feral-pest Banes; trail links to a Pentex extraction front.
- [N11 — A Warden's Secret](n11-a-wardens-secret.md) — *Scene.* A sept elder has known the founding wound for years and chose managed silence.
- [N12 — Midpoint: Job vs. Right Thing  ★KEY REVERSAL★](n12-midpoint-job-vs-right-thing.md) — *Revelation.* The pact is unjust at root, AND the BSDs are exploiting that fracture.
- [N13 — The Fire Clock Turns](n13-the-fire-clock-turns.md) — *Crisis.* Wind-change forecast; a possible total fire ban. A task fails. Lowest point.
- [N14 — An Unholy Alliance](n14-an-unholy-alliance.md) — *Scene.* The BSDs court the aggrieved jaggling — the Wyrm exploiting a legitimate wound.

## ACT III — "The Burn" (Session 3 · Days 4–5)

- [N15 — The Reckoning: Choose a Verdict  ★KEY CHOICE★](n15-the-reckoning.md) — *Choice.* The pups are escalated into authority by clear sight. Silence vs. truth; who holds power.
- [N16 — The Effigy Burn](n16-the-effigy-burn.md) — *Setpiece.* The effigy burns under threat of a total fire ban, the BSDs' move, and Mango's possible Change. Action-climax.
- [N17 — The Moot's Judgment  ★CLIMAX / CHOICE★](n17-the-moots-judgment.md) — *Choice.* The players render and enforce their verdict before the assembled spirits.
- [N18 — The Temple Burn](n18-the-temple-burn.md) — *Resolution.* The founding wound is named or buried deeper. The Bunyip-echo may acknowledge that the players listened — not absolution.
- [N19 — Decompression](n19-decompression.md) — *Denouement.* What kind of Wardens did they become? Costs, hooks.

---

## GRAPH EDGE LIST

N1→N2→N3 · N3→N4 · N3→N5 · N3⇢N8 (faint) · N4→N6 · N5→N6 · N4→N7 · N5→N9 · N6→N7 · N6→N9 · N7→N8 · N7→N11 · N9→N10 · N9→N11 · N8→N12 · N10→N12 · N11→N12 · N7→N14 · N10→N14 · N12→N13 · N12→N14 · N13→N15 · N14→N15 · N15→N16→N17→N18→N19

**Three-clue redundancy:** Founding wound (N8) via N7, N11, faint N3 ✔ · BSD scale (N10) via N5, N9, N14 ✔

---

## TO DO / OPEN QUESTIONS

- [ ] Confirm the backstory spine (Deep exhausted by suppression; extraction aggravator).
- [ ] Brainstorm the "debris of aggression" and the year's grievances (next turn).
- [ ] Name the festival, effigy, scenario; final names for Old Smoke & the Deep.
- [ ] Define the four moot tasks (T1–T4) in detail.
- [ ] Detail the verdict options and costs at N15.
- [ ] Confirm site flavour (forest+billabong vs. red-dirt edge).
- [ ] Slot Mango's beats across N5 / N9 / N16.
