# Zuo Le (he/him)

## Mod Z Description

Attributes increased: HP +400, ATK +100

Gains twice as much ATK from buffs. Gains twice as much SP from sources other than natural SP regeneration. All skills can store 1 additional charge. When dealing damage, deals 5% of ATK as Corrosion damage. If enemy is already at 0 DEF, no longer deals Corrosion damage, instead deals 5% of ATK as Burn damage and 10% of ATK as Arts damage.

### Commentary

SP buff and additional charge should make him much more consistent, together with Swift or any SP generator.

It's a bit awkward for him not to go all in on Arts/Burn, but considering he is physical, I thought Corrosion was fitting. This should synergize with his skills, as s3 is also multi-hit.

## Claude's notes

### Draft implementation (PR #142)

- "ATK from buffs ×2" is applied last in the stat stack: final ATK = base + 2 × (final − base) when it's above base.
  Debuffs aren't doubled. Training (cultivation) counts as base.
- SP: everything except natural recovery is doubled. His skills are all auto-recovery, so this only matters with
  outside SP (Swift, SP items, …). His starting SP isn't doubled (my choice).
- +1 charge on whichever skill he has.
- The riders follow every HP hit he deals (not element damage, not themselves): 5 % ATK Corrosion, or, on an enemy at
  0 DEF, 5 % ATK Burn plus 10 % ATK Arts.

### Smoke (2026-11-13): him alone, 60 s, four 60k HP / 0 DEF test enemies

No module 114k, Z 240k (4 Burn bursts). The enemies had 0 DEF, so this ran only the Burn + Arts branch. Not benched
against X / Y yet.

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

One operator (custom tier 6, elite) on the route, a non-elite Eunectes blocking one tile ahead (Siege for Eunectes
herself), 90 s, flat test map, seed 5. Numbers are the operator's own damage (Corrosion / Burn burst damage included,
element gauge fill not); kills in brackets. `mobs` = 24 of Demon / Shield / Hammer / Avenger; `heavy` = 8 Hammers
(10k HP, 1000 DEF); Mech. Monster / Death Knight alone (40k HP each; the Mech. Monster revives once, so ~39–40k means its first life
went down and more means the second took damage). Script:
scratchpad `modz-bench/bench-all.mjs`.

| Scenario      | Skill | none    | SBL-X   | SBL-Y   | Z        |
| ------------- | ----- | ------- | ------- | ------- | -------- |
| mobs          | S1    | 8k (2)  | 9k (2)  | 19k (3) | 23k (3)  |
| mobs          | S2    | 40k (6) | 64k (9) | 60k (8) | 95k (12) |
| mobs          | S3    | 58k (6) | 72k (8) | 72k (9) | 65k (7)  |
| heavy         | S1    | 14k     | 18k (1) | 20k (1) | 24k (1)  |
| heavy         | S2    | 29k     | 46k (1) | 54k (3) | 64k (5)  |
| heavy         | S3    | 39k     | 49k     | 51k     | 63k (4)  |
| Mech. Monster | S1    | 12k     | 39k     | 39k     | 39k      |
| Mech. Monster | S2    | 24k     | 39k     | 40k     | 39k      |
| Mech. Monster | S3    | 34k     | 39k     | 40k     | 39k      |
| Death Knight  | S1    | 0       | 0       | 24k     | 0        |
| Death Knight  | S2    | 0       | 0       | 36k     | 0        |
| Death Knight  | S3    | 37k     | 41k (1) | 38k (1) | 41k (1)  |

- **Z is the best module on S1, S2 and the heavies** (mobs S2: 95k vs 64k for X; heavy S2: 64k vs 54k for Y).
- On mobs S3 it's a little below X / Y (65k vs 72k). Every module takes the Mech. Monster's first life (~39k); the Death
  Knight rows are erratic.
- Alone, with test enemies, not a full board. A rough comparison only.

Z will probably win by way more with Yan active due to the doubled buffs. Even more with Swift as well.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** Buff-stacking: doubled buffed ATK and doubled SP gifts, an extra charge, damage riders.
- **Verdict (compared with the operator's own official modules, from the benches above):** **Strong:** the best module on S1, S2 and the heavies (mobs S2: 95k vs 64k for X).
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                               | What the simulation does                                               | For Fish                          |
| --------------------------------------------------------------- | ---------------------------------------------------------------------- | --------------------------------- |
| "Every skill stores 1 more charge": skills without charges too? | Every skill gets +1 charge.                                            | Confirm for skills that had none. |
| "Instead": do Burn + Arts replace the Corrosion?                | Yes, on an enemy at 0 DEF.                                             | Confirm.                          |
| "anything but natural recovery": on-hit / on-attacked SP too?   | Yes, all SP except natural recovery is doubled; the starting SP isn't. | Confirm.                          |

Skills without charges now have charges. 1 charge + the 1 additional charge.

Burn + Arts replaces Corrosion.

Offensive/defensive recovery is not considered natural SP recovery. I believe this is consistent with Ptilopsis not generating SP for offensive recovery skills.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**evenifyouforget**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-6996734320)):

> Zuo Le is alright. He shoots as soon as there's an enemy in range, so a lot of his skill activations are low value.
>
> Corrosion is also awkward. As a Yan member, you're probably aiming to build for Burn, and you can't really make use of Corrosion and Burn at the same time. He'd probably be stronger without the Corrosion and 0 DEF clause, directly dealing Burn and Arts damage.
>
> I thought about maybe converting all his damage to Weakness, or letting him directly reduce DEF, but it doesn't feel like it fits.
>
> He probably won't be struggling to get Physical damage in, considering he already has doubled ATK buffs. In a real game, Corrosion can only trigger so many times, but he did good damage, so his ATK must have already been above the enemy's DEF. He should be a viable main DPS if Isomorphed into Aegir.
>
> Giving him free membership in Swift would probably still not make him overpowered.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Zuo Le: Should be Swift bare minimum.

## Mod Z Description (v2)

Attributes increased: HP +400, ATK +100

Gains membership in Swift.

Gains twice as much ATK from buffs. Gains twice as much SP from sources other than natural SP regeneration. All skills can store 1 additional charge. When dealing damage, deals 5% of ATK as Burn damage and 10% of ATK as Arts damage.

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Zuo Le Z (v2): [Swift]; Burn 5% and Arts 10% of ATK on every hit

- **Feasible:** yes [code]; drop the DEF-0 branch and the Corrosion.
- **Overpowered:** no on its own [reasoned]. It is about +15% of ATK as extra damage per hit, and the Burn part fills the Burn gauge rather than dealing HP damage. [Swift] gives a chance to regain 12 SP at skill end, doubled by his own "twice as much SP" (24), so his skill should loop more; worth a bench.
- **Watch the combination:** his Burn on every hit feeds Viviana's DEF shred. In a game with both, the shred reaches full stacks much faster.

### Update after your answers (2026-11-20)

Retraction: the "Zuo Le + Viviana" combination note above no longer applies. Both need a Mod Z/W and you do not expect two on one board.
