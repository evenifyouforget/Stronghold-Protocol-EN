# Typhon (she/her)

## Mod Z Description

Attributes increased: HP +300

Automatically balances ATK and ASPD (+1% ATK = +1 ASPD). +100 ASPD after being deployed for 10 seconds.

### Commentary

If she has more +ATK, it gets converted into +ASPD. If she has more +ASPD, it gets converted into +ATK. One edge case worth mentioning is that +ASPD bonus is already capped at 500, so in a case where she has more than +500 ASPD, or +1000% ATK, the excess bonus should stay on +ATK, and +ASPD should be capped at 500.

"Balancing" two stats that generally multiply with each other is an elegant concept seen in some other games, and it should work here too. The beauty of it is it means she scales like O(x^2) rather than O(x), whether you get Precision or Agile. It also works with Raid (+50 ASPD), Aegir (devour to gain ATK), and a variety of other buff sources in SPA.

Typhon is a complicated case for which stat is better. +ASPD enables a stunlock on S2, and it will let her chew through her ammo faster on S3 (good for Laterano), however, her whole archetype is based on high damage per hit to deal with high DEF targets, so in most cases, +ATK is better. Mod X gives her ATK +90 and increases her DEF ignore from 50% to 60%, while Mod Y gives her ASPD +7 and 220% ATK on the first two hits of the skill. It's not trivial to do better. But I think, just by providing +100 ASPD on Mod Z, we make sure her baseline is never worse than 150% ATK and 150 ASPD, and this should beat Mod X and Mod Y in 99.9% of cases.

Not entirely sure how operator stat changes are processed, but it is necessary to apply the ATK/ASPD balancing pretty late in the modifier stack to prevent some unintentional interactions (such as only passing on half the buff to Aegir). Additionally, it must be an aura so that it correctly recalculates when ATK or ASPD are buffed/debuffed by other sources.

## Mod W

Attributes increased: HP +300, ATK +150, ASPD +10

Attacks apply Cold for 3 seconds. If target is Frozen, instead shatters all enemies in a 1.0 tile radius: removes Frozen, applies Stun for 4 seconds, and applies 40% Physical damage taken increase for 4 seconds.

### Commentary

This should be very strong on a Kjerag team. Applying Cold helps you apply Frozen and farm stacks. Shattering should let you re-apply Cold sooner and farm more stacks. And for most enemies, there should be no noticeable difference between Frozen and Stun, so it should be safe. "Physical damage taken increase" should also stack with Fragile, as it is a separate effect, just like Saria's skill 3 effect.

## Claude's notes

### Draft implementation (PR #142), redone to your updated text

- Applied last in the stat stack (after every buff, Aegir's devoured ATK included), recomputed whenever a buff or
  debuff changes. Total = ATK bonus (%) + ASPD bonus; ASPD gets half, at most +500; ATK gets the rest. A negative total
  (debuffs) is split the same way. The +100 ASPD after 10 s is part of the total.
- Checks: +50 % ATK → +25 % / +25; +100 ASPD → +50 % / +50; +1200 % ATK → ASPD +500, ATK +700 %. In battle, a +60 % ATK
  buff plus the +100 ASPD ends at +80 % / +80.
- Training (cultivation) counts as base ATK, not a bonus.

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

One operator (custom tier 6, elite) on the route, a non-elite Eunectes blocking one tile ahead (Siege for Eunectes
herself), 90 s, flat test map, seed 5. Numbers are the operator's own damage (Corrosion / Burn burst damage included,
element gauge fill not); kills in brackets. `mobs` = 24 of Demon / Shield / Hammer / Avenger; `heavy` = 8 Hammers
(10k HP, 1000 DEF); Mech. Monster / Death Knight alone (40k HP each; the Mech. Monster revives once, so ~39–40k means its first life
went down and more means the second took damage). Script:
scratchpad `modz-bench/bench-all.mjs`.

| Scenario      | Skill | none    | SIE-X   | SIE-Y   | Z       | W       |
| ------------- | ----- | ------- | ------- | ------- | ------- | ------- |
| mobs          | S1    | 5k (1)  | 8k (1)  | 6k (1)  | 12k (2) | 23k (5) |
| mobs          | S2    | 15k (2) | 20k (2) | 32k (4) | 27k (4) | 35k (6) |
| mobs          | S3    | 20k (2) | 24k (2) | 20k (2) | 31k (4) | 27k (2) |
| heavy         | S1    | 4k      | 8k      | 8k      | 24k (1) | 38k (3) |
| heavy         | S2    | 19k     | 32k (2) | 40k (3) | 52k (4) | 53k (4) |
| heavy         | S3    | 20k     | 25k     | 73k (5) | 87k (7) | 40k     |
| Mech. Monster | S1    | 10k     | 19k     | 15k     | 27k     | 51k     |
| Mech. Monster | S2    | 10k     | 30k     | 18k     | 39k     | 56k (1) |
| Mech. Monster | S3    | 26k     | 38k     | 13k     | 40k     | 39k     |
| Death Knight  | S1    | 1k      | 3k      | 3k      | 5k      | 41k (1) |
| Death Knight  | S2    | 12k     | 19k     | 17k     | 36k     | 40k (1) |
| Death Knight  | S3    | 1k      | 3k      | 11k     | 13k     | 27k     |

- **Z beats X and Y in almost every row**, often by 1.5–3× (heavy S1: 24k vs 8k). The exceptions are close: mobs
  S2 (Y 32k, Z 27k) and Mech. Monster S3 (X 38k, Z 40k). Your "should beat Mod X and Mod Y in 99.9% of cases" mostly
  holds, though not quite 99.9 %.
- **W is stronger still on S1 / S2**, and the only module that hurts the Death Knight (27–41k vs 1–19k): Cold → Frozen
  → Shatter keeps him stunned. W is below Z on S3 against heavies and the Mech. Monster.
- Alone, with test enemies, not a full board. A rough comparison only.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** A sniper carry whose ATK and ASPD buffs both pay off (Z), or a Cold / Shatter controller for Frozen teams (W).
- **Verdict (compared with the operator's own official modules, from the benches above):** **Z: strong. W: strong, and the only module that dents the Death Knight.** Both clearly beat X / Y alone (1.5–3×). Overpowered can't be judged from these benches: needs the carry-rank test on human boards (see the end).
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                                               | What the simulation does                                                                                                                                                                        | For Fish                                                                 |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Z: "each +1% ATK counts as +1 ASPD": is the ATK lost when it converts? Buffs only, or all ATK%? | All ATK% and ASPD bonuses (buffs and debuffs) are added up and split evenly between ATK and ASPD, so part of the ATK does move to ASPD; the ASPD half is capped at +500, the rest stays on ATK. | Is the even split your intent? If so the text should say "split evenly". |
| Z: "ASPD +100 from 10 seconds after deployment": lasting, or for 10 s?                          | Lasting: from 10 s after each deployment until she leaves.                                                                                                                                      | Text: "from 10 s after each deployment on".                              |
| W: "Shatter instead": instead of what? Do the neighbours need to be Frozen?                     | Instead of inflicting Cold. Every enemy within 1 tile of the Frozen target shatters, Frozen or not.                                                                                             | Confirm. Cold's duration is a placeholder (3 s): your text names none.   |
| W: "+40% physical damage": like Fragile? Does it stack with Fragile?                            | A separate damage-taken bonus for 4 s.                                                                                                                                                          | Stack with Fragile or not?                                               |

The original wording said ATK and ASPD are balanced, so I think 1:1 ratio is understood. Not sure what's going on with the current wording.

Inherent ATK and ASPD is not counted, only buffs. The "after 10 seconds" part counts as a buff so it should be subject to the balancing effect. I believe this interpretation is consistent with the rest of SPA, if not, advise me.

Starting 10 seconds after deployment, lasting for the rest of the battle.

Shatter takes place instead of applying Cold.

Branch condition for Cold vs Shatter only cares about the original target.

Shatter affects non-Frozen enemies.

+40% physical damage taken works like Saria's skill 3. It should stack multiplicatively with Fragile.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Typhon Z: Effect is fine but think she should be part of Precision as well. But I think S2 should be the permanently improved version after the first skill activation ends. Otherwise it doesn't proc early enough to be impactful.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Typhon W: Very bad. I don't think any comp wants this, not even Kjerag. Pram2 is a better capout option and midgame Kjerag wants to stackmaxx and this works against that. Think just keep Typhon Z.

## Mod Z Description (v2)

Attributes increased: HP +300

Gains membership in Precision.

Automatically balances ATK and ASPD (+1% ATK = +1 ASPD). +100 ASPD after being deployed for 10 seconds. After the first time skill ends, immediately gain max SP.

## Mod W Description (v2)

Attributes increased: HP +300, ATK +150, ASPD +10

Attacks apply Cold for 3 seconds. If target is Frozen, instead shatters all enemies in a 1.0 tile radius: removes Frozen, applies Stun for 4 seconds, and applies 40% Physical damage taken increase for 4 seconds.

Non-boss rounds only, non-unite phase only: the first 30 enemies that die this round will be re-added to the wave. Enemies resurrected this way have +100% max HP, -70% ATK, cost no LP when leaked, do not get passed on to unite phase, and are worth no bounty.

(this is my attempt to let Typhon W farm more Kjerag stacks, without directly generating Kjerag stacks. Kjerag wants lots of enemies to repeatedly freeze, and Typhon W will now drag out the wave in a mostly harmless way.)

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Typhon Z (v2): Precision, max SP after the first skill end

- **Feasible:** yes [code]. [Precision] is a membership entry; "after the first time skill ends, immediately gain max SP" is a one-time skill-end hook.
- **Overpowered:** no [reasoned]. It lets the second skill start right away, once per battle. It cannot loop.
- **Question:** "the first time" per battle, or after each deployment? I would build it per battle unless you say otherwise.

### Typhon W (v2): the wave extension (first 30 dead enemies come back)

- **Feasible, with real plumbing** [code]. The sim can spawn extra enemies (`spawnEnemy`), and there is already a flag for enemies that cost nobody LP and don't pass to the unite phase (the unite-phase runtime enemies). Still needed: no bounty for them, a cap that respects the limit on living enemies, and the server's result check must accept leaks of enemies that weren't on the wave's schedule (it rejects unknown leak keys today).
- **Overpowered: very likely** [data + reasoned]. Kjerag's freeze trait (the one on Silverash and Snowsant) has no per-battle cap in the game data, so 30 more enemies to freeze each round is uncapped stack farming for Kjerag, and Kjerag stacks stay for the match. It also drags the wave out toward the battle's time limit.
- **Suggestion:** if you keep the idea, cap the Kjerag stacks that revived enemies can give per battle (say 20, the official median), or make revived enemies unfreezable for stack purposes. I would not ship it uncapped.
- **Question:** rework, or accept uncapped Kjerag farming?

Kjerag is already uncapped technically. The problem is that it's a finicky balancing act between getting overrun vs killing the enemies too fast. Typhon W doing so much damage would have a tendency to clear the wave quickly, making less Kjerag stacks than if she wasn't used, as Halley pointed out.

### Update after your answers (2026-11-20)

**Typhon W: I withdraw "very likely overpowered".** That was my reasoning, not a measurement. Your point is the opposite direction and it is plausible: a W that kills the wave fast gives fewer freezes and so fewer Kjerag stacks, and the wave extension compensates for that. Which way it nets out I have not measured. A Kjerag bench (a Kjerag board, W with and without the 30 revived enemies, counting stacks per round) would settle it; I have not built that yet.

The feasibility notes stand: it is buildable with plumbing (extra enemies that cost no LP and give no bounty, and the server's result check must accept them).

First time = once per battle. (same with Thorns)

## Kjerag bench of Typhon W (2026-11-24, Claude)

**Setup.** Legacy bot, solo ABYSS, the same 160 seeds for every arm (start 224873), 3 Kjerag operators gifted at round 5
(Silverash alter, Pramanix, Gnosis, as in the 2026-11 gift scenario), and in arms B–D Typhon (tier 6 custom slot, promoted)
gifted at round 5 with the module. She was on the board in all 160 matches of each arm. Arms: **A** no Typhon; **B** Typhon Z;
**C** Typhon W with the revival switched off (a bench-only switch, not in the game); **D** Typhon W as built (v2). Files:
`untracked/typhon-w-2026-11/` (`run.sh`, `scn/`, `analyse.mjs`, `out/`). Paired by seed; ± is 1 SE.

| Arm | Wins | Kjerag Stacks gained in battle, R6–13 | per round R6…R13 |
|---|---|---|---|
| A none | 125 (78 %) | 181 ± 6 | 11 14 14 13 17 25 37 51 |
| B Typhon Z | 123 (77 %) | 143 ± 5 | 8 10 10 10 14 20 29 43 |
| C W, no revival | 110 (69 %) | 180 ± 7 | 9 12 14 12 17 25 37 54 |
| D W as built | 126 (79 %) | 294 ± 10 | 19 24 29 24 29 42 57 70 |

Paired differences: **D vs A** wins +1 (19 lost, 20 gained; z 0.2), Stacks **+118 ± 8**; **D vs C** (what the revival adds) wins
+16 (4 / 20; z 3.3), Stacks +120 ± 5; **C vs A** wins −15 (28 / 13; z −2.3), Stacks −2 ± 5; **B vs A** wins −2, Stacks −39 ± 6.
LP lost per match is the same in A, C and D (3.9 / 4.2 / 3.9): the revived enemies cost no LP, as designed (their leaks show
as "leaks" only: 3.7 → 10.0 per match).

**Reading.**
- The wave extension is the whole effect: about **+120 Stacks per match (+65 %)** on a Kjerag board, about 4 per revived
  enemy, growing to +19 per battle at round 13. Without it the module's own part (Cold, shatter) adds nothing to Stacks.
- On this bot **win rate does not move** (78 % → 79 %): the baseline already wins 4 in 5, and the Stacks are not what it
  loses to. Without the revival her slot costs about 9 points of win rate, the same price as the slot of Typhon Z; the
  revival pays for it, no more. A harder setting or a human board may differ; the bot places her wherever its layout puts her.
- Z loses 39 Stacks per match against no Typhon (her slot displaces a piece that gains Stacks).
- Caveat: she arrives at round 5 here; the 2026-11 runs found the bot gets her around round 11 without a gift.

**For Fish: keep, cap, rework or drop.** Keep: +65 % Stacks is a large effect for one slot, and it shows no win-rate gain here.
Cap: limit the Stacks that revived enemies can give per battle (the 30 revived enemies are the lever); the official median of 20
per battle would put the effect at about +20 per battle. Not benched yet: a human-board version (resumed human Kjerag games need
records from 0.3.4-3, TODO R2) and an arm with a fixed Typhon tile.

**Fish, 2026-11-24:** the new Typhon W looks good; keep it as built (no cap).
