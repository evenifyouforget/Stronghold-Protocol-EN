# Phantom (he/him)

## Mod Z Description

Attributes increased: ATK +100

Gains membership in Raid and Resilient. Can always be redeployed by Raid as if his skill is ready.

### Commentary

Might be strong as an Alliancebot (just there to activate Alliances without otherwise contributing). Might be able to do some tricks combined with Kazimierz.

## Claude's notes

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

One operator (custom tier 6, elite) on the route, a non-elite Eunectes blocking one tile ahead (Siege for Eunectes
herself), 90 s, flat test map, seed 5. Numbers are the operator's own damage (Corrosion / Burn burst damage included,
element gauge fill not); kills in brackets. `mobs` = 24 of Demon / Shield / Hammer / Avenger; `heavy` = 8 Hammers
(10k HP, 1000 DEF); Mech. Monster / Death Knight alone (40k HP each; the Mech. Monster revives once, so ~39–40k means its first life
went down and more means the second took damage). Script:
scratchpad `modz-bench/bench-all.mjs`.

| Scenario      | Skill | none    | EXE-X   | EXE-Y   | Z      |
| ------------- | ----- | ------- | ------- | ------- | ------ |
| mobs          | S1    | 970 (1) | 887 (1) | 890 (1) | 1k (1) |
| mobs          | S2    | 4k (1)  | 5k (1)  | 5k (1)  | 8k (1) |
| mobs          | S3    | 2k (1)  | 2k (1)  | 2k (1)  | 3k (1) |
| heavy         | S1    | 701     | 796     | 798     | 831    |
| heavy         | S2    | 2k      | 3k      | 3k      | 4k     |
| heavy         | S3    | 2k      | 3k      | 3k      | 3k     |
| Mech. Monster | S1    | 189     | 367     | 236     | 224    |
| Mech. Monster | S2    | 876     | 2k      | 2k      | 2k     |
| Mech. Monster | S3    | 189     | 214     | 236     | 224    |
| Death Knight  | S1    | 0       | 0       | 0       | 0      |
| Death Knight  | S2    | 0       | 0       | 0       | 0      |
| Death Knight  | S3    | 94      | 0       | 421     | 334    |

- **All modules are tiny here** (under 8k), since he leaves early and his strength is redeploying. Z only adds its
  ATK +100 alone: Raid isn't active, so "Raid treats his skill as ready" never matters.
- Not measurable this way. It needs a match with Raid active.
- Alone, with test enemies, not a full board. A rough comparison only.

### Team bench (2026-11-13): Raid team

Team bench: a team I picked, real enemies on one lane (flat map), 90 s, seeds 1–3 averaged. Wave: 8 each of Demon /
Shield / Hammer / Avenger with **HP ×4** (so the team can't kill everything and team damage isn't capped), plus a
Mech. Monster at 30 s. Script: scratchpad `modz-bench/team-bench.mjs`. Team: Qiubai, Nearl the Radiant Knight, Surtr, Hellagur (no module); Raid tier 1 with 20 layers.

| Module | His damage | His deployments | Team damage | Kills / leaks |
| ------ | ---------- | --------------- | ----------- | ------------- |
| none   | 5k         | 2.7             | 551k        | 10 / 22       |
| EXE-X  | 8k         | 2.7             | 560k        | 10 / 22       |
| EXE-Y  | 8k         | 3.0             | 559k        | 10 / 22       |
| Z      | 43k        | 6.7             | 599k        | 12 / 20       |

- **Z works and is a big step up for him: 5× his own damage, +7 % team damage.** Without Z he isn't a Raid member at
  all. With it, Raid jumps him next to enemies again and again (about 4 more deployments per battle).
- He also falls more often with Z (team operator deaths 12 vs 9): he keeps jumping into the enemies.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** Raid always redeploys him as if his skill were ready: more redeploy casts in a Raid team.
- **Verdict (compared with the operator's own official modules, from the benches above):** **Good in Raid, nothing outside it.** 5× his own damage and +7 % team damage in a Raid team.
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                                        | What the simulation does                                                                                                                                                                | For Fish                                                          |
| ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| "[Raid] always treats his skill as ready": meaningless without knowing what Raid checks. | Raid members jump to a new tile when no enemy is in range and their skill is ready (or they've been idle a while); he always counts as ready, so he jumps whenever nothing is in range. | Text: "he can always make Raid's jump when no enemy is in range". |

"Raid can always redeploy Phantom as if his skill was ready."

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Phantom: Should be Vic as well. Don't know if I like this because Vic has much better things to do than to stack Resilient and Raid (cough cough agile cough cough precision)

## Mod Z Description (v2)

Attributes increased: ATK +100

Gains membership in Victoria, Raid, and Resilient. Does not need Damazti Isomorph to gain a membership from a Isomorph-compatible item.

(the intention is that he can gain up to 2 additional memberships by equipping 2 more Isomorph-compatible items)

Can always be redeployed by Raid as if his skill is ready. When deployed (or redeployed), gain +5 stacks to all his own active Alliances (up to 10 triggers per battle).

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

Context for stack numbers [data]: in the 60 won solo human games (records of 2026-11-18) a board's total stacks across all its Alliances grew by a median of about +110 to +150 per round (median total 2,430 by round 15). The official in-battle stack traits that have a per-battle cap have a median cap of 20 and a largest of 200 (35 capped traits; 25 have none). Stacks gained in a battle stay for the rest of the match, and the cap per Alliance is 999 (boards at 999 kill a leader in 2 to 4 game seconds). The server also checks every battle result: reported stack gains may not exceed 60 + 4 x round plus what the official traits can add (`layerAllowanceOf` in `server/match/fields.js`), so any module that adds stacks needs a matching allowance there, or its matches fail verification [code].

### Phantom Z (v2): [Victoria], [Raid], [Resilient], Isomorph items without Damazti Isomorph, +5 stacks on every deployment (10 times per battle)

- **Feasible:** yes [code]. Memberships from items come from `bondsMeta.js` (an item that can give a bond, worn together with a bond-giving item); letting him count as the carrier needs a small change there. The deployment stacks need the result-check allowance.
- **Overpowered: likely, through the stacks** [data + reasoned]. +5 on each of his active Alliances for up to 10 deployments is +50 per Alliance per battle, and he has up to 5 Alliances (3 own + 2 from items), so up to +250 per battle against a whole board's natural +110 to +150 per round. Two items of two memberships each also make him the Alliance passport you wanted, so the total is high.
- **Suggestion:** keep the memberships; cut the stack effect to something like +2 for 5 triggers, or only the Alliance he has least of.

+3 x10 x5 and that should be fine, then?

Phantom is also very weak as an operator. He's not also a contender for a serious DPS option like Degenbrecher (who also generates stacks).

### Update 2 (2026-11-20)

You proposed +3 x 10 triggers x 5 Alliances: that is +30 per Alliance per battle and at most +150 in total, and only after he has all 5 memberships (3 own, plus 2 from Isomorph-compatible items) and gets 10 deployments (Raid redeploys). That is inside the official range (median per-battle cap 20, largest 200), and the realistic number is lower, since it needs the late-game items. **I agree it is fine, and that he is a weak Operator.** I withdraw "likely overpowered" for him.

Build detail: the result-check allowance would be 30 per Alliance (3 x 10), a bounded number.

Yes, +3 instead of +5.
