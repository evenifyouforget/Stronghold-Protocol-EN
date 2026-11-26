# Hellagur (he/him)

## Mod Z Description

Attributes increased: ATK +150

Gains membership in Raid.

Gains max HP +50 and 1% sanctuary after each attack, up to 80 stacks, kept even after redeploying or dying. On each deployment (including the first deployment), gain 1 cumulative Waxing, up to 10 stacks: +20% healing received, +20 ASPD Tenacity, +1% of ATK dealt as Corrosion.

### Commentary

First time I've written a module that gives an Alliance membership.

Together with Kazimierz, this should be quite strong.

Clarification: The buff isn't meant to increase cumulatively across rounds. It's within the same battle. Raid is capable of deploying the same operator several times within a round.

## Claude's notes

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

One operator (custom tier 6, elite) on the route, a non-elite Eunectes blocking one tile ahead (Siege for Eunectes
herself), 90 s, flat test map, seed 5. Numbers are the operator's own damage (Corrosion / Burn burst damage included,
element gauge fill not); kills in brackets. `mobs` = 24 of Demon / Shield / Hammer / Avenger; `heavy` = 8 Hammers
(10k HP, 1000 DEF); Mech. Monster / Death Knight alone (40k HP each; the Mech. Monster revives once, so ~39–40k means its first life
went down and more means the second took damage). Script:
scratchpad `modz-bench/bench-all.mjs`.

| Scenario      | Skill | none    | SBL-X   | SBL-Y   | Z       |
| ------------- | ----- | ------- | ------- | ------- | ------- |
| mobs          | S1    | 7k (2)  | 7k (2)  | 7k (2)  | 13k (2) |
| mobs          | S2    | 10k (2) | 19k (3) | 18k (3) | 15k (3) |
| mobs          | S3    | 23k (2) | 29k (2) | 28k (2) | 39k (2) |
| heavy         | S1    | 3k      | 7k      | 5k      | 7k      |
| heavy         | S2    | 4k      | 9k      | 8k      | 13k     |
| heavy         | S3    | 8k      | 12k     | 10k     | 14k     |
| Mech. Monster | S1    | 2k      | 7k      | 7k      | 13k     |
| Mech. Monster | S2    | 3k      | 8k      | 15k     | 21k     |
| Mech. Monster | S3    | 4k      | 7k      | 7k      | 17k     |
| Death Knight  | S1    | 0       | 0       | 2k      | 0       |
| Death Knight  | S2    | 0       | 0       | 2k      | 0       |
| Death Knight  | S3    | 130     | 436     | 5k      | 640     |

- **Z beats X and Y nearly everywhere** (Mech. Monster: 13–21k vs 7–15k), except mobs S2 (Z 15k vs X 19k) and the
  Death Knight (none of his modules do much there; Y 2–5k, Z under 1k).
- One deployment: the attack stacks build within the battle (as you clarified: within one battle, not across rounds,
  which is how the code does it), but Waxing stays at 1. Redeploys (Raid) would add Waxing, so a battle with Raid
  should be a bit better for Z than this.
- Alone, with test enemies, not a full board. A rough comparison only.

### Team bench (2026-11-13): Raid + Kazimierz team

Team bench: a team I picked, real enemies on one lane (flat map), 90 s, seeds 1–3 averaged. Wave: 8 each of Demon /
Shield / Hammer / Avenger with **HP ×4** (so the team can't kill everything and team damage isn't capped), plus a
Mech. Monster at 30 s. Script: scratchpad `modz-bench/team-bench.mjs`. Team: Qiubai, Surtr (Raid), Nearl the Radiant Knight (Raid and Kazimierz), Degenbrecher, Młynar (Kazimierz);
Raid tier 1 (20 layers), Kazimierz tier 1. Two placements for him: in the lane, or one row off it (where only a Raid
jump brings him to the enemies).

| Module | In the lane: his damage | Team  | Off the lane: his damage | Deployments | Team  |
| ------ | ----------------------- | ----- | ------------------------ | ----------- | ----- |
| none   | 38k                     | 1051k | 0                        | 1           | 1044k |
| SBL-X  | 48k                     | 1065k | 0                        | 1           | 1044k |
| SBL-Y  | 47k                     | 1064k | 0                        | 1           | 1044k |
| Z      | 74k                     | 1084k | 122k                     | 2.7         | 1079k |

- **Z beats X / Y by about 55 % in the lane.** Off the lane, only Z does anything (X / Y aren't Raid members), and
  Raid's jumps give him 1–2 more deployments, so more Waxing: 122k, his best result.
- Team damage moves only 2–3 %: the rest of this team does most of the work.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** Joins Raid (redeploys feed his stacks); HP and Sanctuary grow over the battle, Waxing per deployment.
- **Verdict (compared with the operator's own official modules, from the benches above):** **Good.** Beats X / Y by about 55 % in a Raid lane; off the lane only Z contributes (Raid membership).
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                           | What the simulation does                                                                                | For Fish                                                         |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| "Sanctuary" and "Corrosion": what are they?                 | Game status keywords; in game they have tooltips. Sanctuary +1% per attack, 80 stacks at most.          | None (tooltip covers it).                                        |
| "Max HP +50" per attack: capped? Carried to the next round? | No cap; kept through retreats and defeats within a battle (reset between battles: not checked in code). | Confirm the reset each battle; the text could say "this battle". |
| Waxing: per stack?                                          | Yes, per stack, 10 stacks at most.                                                                      | Text: "per stack".                                               |

Sanctuary is already used by Haruka and Silence the Paradigmatic. It's a keyword.

Corrosion is an elemental damage type, already used by Clementia and Thumpy.

Max HP is not carried over between rounds. It is part of the same stack that gives sanctuary, so capped at 80 multiples.

Waxing gives those 3 effects per stack. So overall it caps at +200% healing received, +200 ASPD Tenacity, and +10% of ATK dealt as Corrosion.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Hellagur: Would be great as a tier 5 option to stabilize. Raid/Assist Op is actually a very good combo because the 20% damage reduction has great synergy with Hellagur.

So... no rework necessary?

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

No v2: your note was "So... no rework necessary?". Nothing to review beyond the current text; [Raid] with the extra Waxing behaviour still tests as bounded (Corrosion 1% of ATK per Waxing, up to 10). If you add a Tenacity or Sanctuary change later I will bench it.
