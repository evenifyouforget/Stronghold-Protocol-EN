# Siege (she/her)

## Mod Z Description

Attributes increased: HP +300, ATK +100

Generates twice as much DP. Constantly consumes any excess DP above 90 to provide 1 SP to all allies per 1 DP consumed.

### Commentary

Might be very strong as an SP bot.

## Claude's notes

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

One operator (custom tier 6, elite) on the route, a non-elite Eunectes blocking one tile ahead (Siege for Eunectes
herself), 90 s, flat test map, seed 5. Numbers are the operator's own damage (Corrosion / Burn burst damage included,
element gauge fill not); kills in brackets. `mobs` = 24 of Demon / Shield / Hammer / Avenger; `heavy` = 8 Hammers
(10k HP, 1000 DEF); Mech. Monster / Death Knight alone (40k HP each; the Mech. Monster revives once, so ~39–40k means its first life
went down and more means the second took damage). Script:
scratchpad `modz-bench/bench-all.mjs`.

| Scenario      | Skill | none    | SOL-X   | SOL-Y   | Z       |
| ------------- | ----- | ------- | ------- | ------- | ------- |
| mobs          | S1    | 336 (1) | 989 (1) | 488 (1) | 502 (1) |
| mobs          | S2    | 4k (1)  | 40k (1) | 23k (1) | 24k (1) |
| mobs          | S3    | 4k (1)  | 16k (3) | 7k (2)  | 7k (2)  |
| heavy         | S1    | 308     | 398     | 358     | 368     |
| heavy         | S2    | 3k      | 5k      | 4k      | 5k      |
| heavy         | S3    | 5k      | 9k      | 6k      | 7k      |
| Mech. Monster | S1    | 280     | 359     | 325     | 335     |
| Mech. Monster | S2    | 2k      | 3k      | 3k      | 3k      |
| Mech. Monster | S3    | 5k      | 8k      | 6k      | 7k      |
| Death Knight  | S1    | 0       | 0       | 0       | 0       |
| Death Knight  | S2    | 0       | 0       | 0       | 0       |
| Death Knight  | S3    | 0       | 0       | 0       | 0       |

- **Z ≈ Y, and both are below X** (mobs S2: X 40k, Y 23k, Z 24k).
- Alone, the DP → SP part only feeds himself, and the doubled DP has nowhere to go, so this bench can't show it. It
  needs a full board.
- Alone, with test enemies, not a full board. A rough comparison only.

### Team bench (2026-11-13)

Team bench: a team I picked, real enemies on one lane (flat map), 90 s, seeds 1–3 averaged. Wave: 8 each of Demon /
Shield / Hammer / Avenger with **HP ×4** (so the team can't kill everything and team damage isn't capped), plus a
Mech. Monster at 30 s. Script: scratchpad `modz-bench/team-bench.mjs`. Team: Bagpipe, Flametail (Vanguards, DP), Qiubai, Exusiai the New Covenant, Lemuen. "absent" = the team
without him.

| Module | Team damage | His damage | Average DP | SP from his drain |
| ------ | ----------- | ---------- | ---------- | ----------------- |
| absent | 684k        | –          | 62         | –                 |
| none   | 762k        | 8k         | 66         | –                 |
| SOL-X  | 811k        | 87k        | 71         | –                 |
| SOL-Y  | 788k        | 34k        | 67         | –                 |
| Z      | 775k        | 36k        | 72         | 0                 |

- **X is best, Z ≈ Y.** X's own perk (its trait: ATK / DEF, and its talent) is what Z gives up.
- **The DP → SP part never ran.** In this battle he fell at ~25 s and was down until ~85 s, while DP passed 90 (from
  ~60 s). The drain only runs while he's on the field. Most teammates' skills were also full by then, so SP had nowhere
  to go.
- So Z only pays off if he survives and DP stays above 90 while teammates need SP. In this bench, his doubled DP
  mostly ends up stuck at the 99 cap.

Um, you should run a Victoria team with no vanguards other than Siege if you really want her to shine? Probably with 3 durable and 1 healer as well, so the team doesn't die instantly.

### Victoria team bench (2026-11-17, your request: Siege the only Vanguard, 3 durable, 1 healer)

Script: `untracked/modz-bench/team-bench.mjs siegeVic` (the 2026-11-13 team bench, recovered). Victoria 2 (6 members):
Vina Victoria and Horn hold the lane, Catherine, Reed the Flame Shadow heals, Blaze the Igniting Spark is the SP-hungry
carry. Same wave, enemy ATK ×1.5, 90 s, seeds 1–3 averaged. "Drain SP" = SP her Z gave teammates.

| Siege's tile, skill             | Module       | Team damage | Kills / leaks | Teammates' casts | Average DP | Drain SP |
| ------------------------------- | ------------ | ----------- | ------------- | ---------------- | ---------- | -------- |
| — (absent)                      | —            | 276k        | 32 / 1        | 4                | 55         | –        |
| in front of the line, S2        | none         | 258k        | 32 / 1        | 4                | 57         | –        |
| in front of the line, S2        | X            | 259k        | 32 / 1        | 4                | 59         | –        |
| in front of the line, S2        | Z            | 261k        | 32 / 1        | 4                | 64         | 6        |
| beside the lane (no combat), S1 | none / X / Y | 276k        | 32 / 1        | 4                | 66–68      | –        |
| beside the lane (no combat), S1 | **Z**        | **283k**    | **32 / 0**    | **6**            | 67         | **82**   |
| beside the lane (no combat), S2 | Z            | 278k        | 32 / 1        | 5                | 55         | 14       |

- **The drain works when she survives:** beside the lane with S1 (her DP skill), Z handed out 82 SP; the team cast 6
  skills instead of 4, dealt +2.6 % and leaked nothing. That is the SP-battery role.
- **In front of the line she falls** (she is the first thing the wave meets) and the team does worse than without her,
  with any module: DP rarely passes 90, so the drain hardly runs (6 SP).
- **Verdict: about right, niche.** Z is a real but small team buff, only when she is kept alive and the team has
  skills waiting for SP. Not overpowered. X is still the better module for her own fighting.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** An SP battery: doubled DP above 90 becomes SP for the team, if she survives.
- **Verdict (compared with the operator's own official modules, from the benches above):** **About right, niche** (Victoria bench 2026-11-17 above): +2.6 % team damage and 2 more casts when kept alive beside the lane; nothing in front of the line.
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                                                       | What the simulation does                                                                                                                      | For Fish  |
| ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| "DP above 90 is drained continuously": whose DP, at what rate? "Every allied Operator": incl. the hand? | Her player's DP; drained every 0.5 s (placeholder: your text names no rate); each DP gives 1 SP to every Operator of her player on the field. | The rate. |

DP is a global resource of the player that battle, used to deploy fallen operators who are ready to deploy, according to their DP cost. Most players should know what DP is.

Benched operators aren't participating in battle, so their SP is irrelevant.

Every 0.5s is okay. That's a nice clarification.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Siege: Unplayable? SP battery that takes some time to go online but by then most of the dangerous wave has passed. A funnier idea is that she also has Marvel, and instead excess DP is converted to Marvel stacks at a 3 DP to 1 Marvel stack ratio (with a cap of maybe 50 Marvel stacks/round) instead of generating SP. This does troll Vic comps a bit because Vic usually kills stuff fast.

## Mod Z Description (v2)

Attributes increased: HP +300, ATK +100

Gains membership in Swift.

Raises DP limit to 999. Generates 2x as much DP. Every 0.5s, consumes any excess DP above 90 to provide 1 SP to all allies per 1 DP consumed.

## Mod W Description

Attributes increased: HP +300, ASPD +30

Gains membership in Marvel.

Raises DP limit to 999. Generates 2x as much DP. Every 0.5s, consumes any excess DP above 90 to generate 1 Marvel stack per 3 DP consumed. (capped at +50 Marvel stacks per round)

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Siege Z (v2): [Swift]; DP limit 999; the DP-to-SP drain

- **Feasible:** yes. The DP limit of 999 while she is on the field is already built (PR #184, #176) [code].
- **Overpowered:** no [reasoned]. [Swift]'s effect is a chance to regain 12 SP at skill end; combined with the SP battery it helps loops, but she still needs enemies to die to earn DP.

### Siege W (v2): [Marvel]; DP limit 999; 3 DP drained per Marvel stack (at most 50 per round)

- **Feasible:** yes [code]. Same drain as Z with a different payout; needs a result-check allowance (50 per battle).
- **Overpowered:** no [data]. [Marvel] pays 20 Funds per 100 stacks and a stack-based chance of a free shop refresh. +50 stacks a round is about 10 Funds a round plus a small refresh chance; over a 14-round match about 700 stacks (140 Funds). Moderate, not breaking.
- **Question:** does the 50-stack cap apply to what she converts, or to the Alliance total? I would cap the conversion.
