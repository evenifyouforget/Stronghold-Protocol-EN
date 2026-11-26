# Eunectes (she/her)

## Mod Z Description

Attributes increased: ATK +150, DEF +150

Attack range expanded to a 3x3 around herself. If an enemy is in attack range, natural SP recovery +1/s (stacks with other sources of SP). On skill activation (except skill 1), Lures all enemies in attack range to her position for the duration of the skill. For every +1 to her ATK, also gains +1 DEF (stacks up to 5000).

### Commentary

Fixes the biggest problem that makes her useless against static bosses. Also this probably makes her capable of having the highest DEF of any unit in SPA.

## Claude's notes

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

One operator (custom tier 6, elite) on the route, a non-elite Eunectes blocking one tile ahead (Siege for Eunectes
herself), 90 s, flat test map, seed 5. Numbers are the operator's own damage (Corrosion / Burn burst damage included,
element gauge fill not); kills in brackets. `mobs` = 24 of Demon / Shield / Hammer / Avenger; `heavy` = 8 Hammers
(10k HP, 1000 DEF); Mech. Monster / Death Knight alone (40k HP each; the Mech. Monster revives once, so ~39–40k means its first life
went down and more means the second took damage). Script:
scratchpad `modz-bench/bench-all.mjs`.

| Scenario      | Skill | none    | HES-X   | HES-Y   | Z       |
| ------------- | ----- | ------- | ------- | ------- | ------- |
| mobs          | S1    | 14k (2) | 15k (2) | 21k (2) | 18k (2) |
| mobs          | S2    | 19k (2) | 26k (3) | 35k (4) | 28k (1) |
| mobs          | S3    | 15k (1) | 21k (2) | 15k (2) | 52k (5) |
| heavy         | S1    | 4k      | 6k      | 9k      | 7k      |
| heavy         | S2    | 11k     | 18k (1) | 15k (1) | 21k (1) |
| heavy         | S3    | 1k      | 9k      | 6k      | 25k (2) |
| Mech. Monster | S1    | 4k      | 7k      | 13k     | 13k     |
| Mech. Monster | S2    | 12k     | 17k     | 20k     | 19k     |
| Mech. Monster | S3    | 1k      | 40k     | 42k     | 42k     |
| Death Knight  | S1    | 607     | 1k      | 4k      | 3k      |
| Death Knight  | S2    | 278     | 361     | 1k      | 11k     |
| Death Knight  | S3    | 278     | 361     | 1k      | 594     |

- **Z is a big step up on S3** (mobs 52k vs 21k for X; heavy 25k vs 9k), where the lure and the 3×3 range work
  together.
- On S1 (no lure, as your text says) and S2, Z is about even with Y.
- Alone, with test enemies, not a full board. A rough comparison only.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** S2 / S3 with the lure pull a wave onto her 3×3 range; the SP from enemies in range keeps the skill coming.
- **Verdict (compared with the operator's own official modules, from the benches above):** **Good, a real upgrade on S3** (mobs 52k vs 21k for X). Fixed 2026-11-17: the lure was also on S1, which your text excludes.
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                     | What the simulation does                                                                      | For Fish                       |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------ |
| "each +1 ATK also gives +1 DEF (up to +5000)": base ATK or bonus ATK? | Bonus ATK only (what she gains).                                                              | Text: "each +1 ATK she gains". |
| "Lures every enemy in range to her": pull, or taunt?                  | At the start of S2 / S3 (not S1), every enemy in range is pulled to her until the skill ends. | Confirm "pulled to her".       |

+ATK counts buffs, yes. I'm actually not sure what is the standard for SPA, but I think Alliance buffs and items are counted, while the operator's inherent ATK from their module is not counted? I want to keep the behaviour as close to standardized as possible.

Lure: it's Lure. Same as Tragodia skill 2's cat. Lure is a keyword. Taunt and pull are different keywords. Pull would need to specify a shift force level. Taunt would need to specify a taunt level (generally +1). But Lure is correct.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Eunectes: I don't think any comp wants this. Sargon has 10 billion damage with Passenger. Should have Durable bare minimum.

## Mod Z Description (v2)

Attributes increased: ATK +150, DEF +150

Gains membership in Durable.

Attack range expanded to a 3x3 around herself. If an enemy is in attack range, natural SP recovery +1/s (stacks with other sources of SP). On skill activation (except skill 1), Lures all enemies in attack range to her position for the duration of the skill. For every +1 to her ATK, also gains +1 DEF (stacks up to 5000).

When an enemy dies in her range, +3 to all her active Alliances. (up to 20 triggers per battle)

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

Context for stack numbers [data]: in the 60 won solo human games (records of 2026-11-18) a board's total stacks across all its Alliances grew by a median of about +110 to +150 per round (median total 2,430 by round 15). The official in-battle stack traits that have a per-battle cap have a median cap of 20 and a largest of 200 (35 capped traits; 25 have none). Stacks gained in a battle stay for the rest of the match, and the cap per Alliance is 999 (boards at 999 kill a leader in 2 to 4 game seconds). The server also checks every battle result: reported stack gains may not exceed 60 + 4 x round plus what the official traits can add (`layerAllowanceOf` in `server/match/fields.js`), so any module that adds stacks needs a matching allowance there, or its matches fail verification [code].

### Eunectes Z (v2): [Durable], and +3 stacks to all her active Alliances per enemy that dies in her range (20 times per battle)

- **Feasible:** yes [code]. A death event plus a range check, then in-battle stack gains. It needs an allowance in the server's result check (above).
- **Overpowered: likely** [data + reasoned]. That is up to +60 stacks per battle on each of her active Alliances (she has [Durable] and her own), and her Lure pulls enemies onto her so the 20 triggers are easy. Against a natural per-Alliance growth of about 15 to 25 per round, one Eunectes would take her Alliances toward 999 in about 15 rounds on her own. It is about 3x the median official cap of 20.
- **Suggestion:** a per-battle cap near the official range, for example +2 per kill and 10 triggers (+20 per Alliance per battle), or limit it to the single most-stacked active Alliance.

Again, opportunity cost. Getting another efficient stack generator like Degenbrecher + Raid is maybe comparably expensive.

### Update after your answers (2026-11-20)

**I withdraw "likely overpowered".** Your opportunity-cost point is fair: an efficient stack generator costs a tier-6 slot, and the official ones (25 of the 60 in-battle stack traits have no per-battle cap in the game data) are at least as strong. My numbers stand (up to +60 per Alliance per battle, about 3x the median official cap of 20), but I only compared against the natural growth of a board, not against those uncapped generators or their price. **Verdict now: strong, comparable to Degenbrecher + Raid by your reading; I cannot call it overpowered.** If you want a safety margin, a cap of +2 per kill (+40 per battle) is the mild version.

Still needed whatever you decide: the server's result check needs an allowance for these stacks (see the feasibility note above).
