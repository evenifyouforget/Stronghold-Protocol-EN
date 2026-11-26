# Thorns (he/him)

## Mod Z Description

Attributes increased: HP +250, ATK +100, ASPD +10

Poison ticks 3x as often. Attack range +1. While skill is active, additional attack range +1, attack targets +1, and is Invisible. Attacks deal an additional 20% ATK as Arts damage and 5% of ATK as Nervous Impairment.

### Commentary

Another simple mod that powercreeps both existing mods and hopes to make Thorns a viable carry in the boss.

Invisibility (permanent with s3) should give synergy with Siracusa.

## Claude's notes

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

One operator (custom tier 6, elite) on the route, a non-elite Eunectes blocking one tile ahead (Siege for Eunectes
herself), 90 s, flat test map, seed 5. Numbers are the operator's own damage (Corrosion / Burn burst damage included,
element gauge fill not); kills in brackets. `mobs` = 24 of Demon / Shield / Hammer / Avenger; `heavy` = 8 Hammers
(10k HP, 1000 DEF); Mech. Monster / Death Knight alone (40k HP each; the Mech. Monster revives once, so ~39–40k means its first life
went down and more means the second took damage). Script:
scratchpad `modz-bench/bench-all.mjs`.

| Scenario      | Skill | none    | LOR-X   | LOR-D   | Z       |
| ------------- | ----- | ------- | ------- | ------- | ------- |
| mobs          | S1    | 5k (2)  | 15k (3) | 13k (3) | 18k (3) |
| mobs          | S2    | 36k (3) | 44k (5) | 30k (3) | 33k (3) |
| mobs          | S3    | 5k (2)  | 16k (3) | 13k (3) | 20k (3) |
| heavy         | S1    | 5k      | 17k     | 10k     | 13k     |
| heavy         | S2    | 13k     | 35k (1) | 11k     | 17k     |
| heavy         | S3    | 4k      | 16k     | 9k      | 12k     |
| Mech. Monster | S1    | 11k     | 39k     | 40k     | 17k     |
| Mech. Monster | S2    | 6k      | 19k     | 8k      | 8k      |
| Mech. Monster | S3    | 10k     | 39k     | 40k     | 23k     |
| Death Knight  | S1    | 3k      | 9k      | 5k      | 6k      |
| Death Knight  | S2    | 2k      | 6k      | 3k      | 6k      |
| Death Knight  | S3    | 2k      | 9k      | 5k      | 6k      |

- **Z is below X.** Z wins only mobs S1 / S3 (18–20k vs 15–16k). X is clearly better on heavies and leaders
  (heavy S2: 35k vs 17k; Mech. Monster S1 / S3: 39k vs 17–23k).
- The 10 % Arts + 5 % Nervous Impairment riders and the range don't make up for X's own perk here.
- Alone, with test enemies, not a full board. A rough comparison only.

### Bench 2 (2026-11-13): your update (poison 3× as often, 20 % Arts), same setup

| Scenario      | Skill | none | LOR-X   | LOR-D   | Z       |
| ------------- | ----- | ---- | ------- | ------- | ------- |
| mobs          | S1    | 5k   | 15k (3) | 13k (3) | 25k (3) |
| mobs          | S2    | 36k  | 44k (5) | 30k (3) | 57k (5) |
| mobs          | S3    | 5k   | 16k (3) | 13k (3) | 26k (5) |
| heavy         | S1    | 5k   | 17k     | 10k     | 36k (3) |
| heavy         | S2    | 13k  | 35k (1) | 11k     | 41k (2) |
| heavy         | S3    | 4k   | 16k     | 9k      | 32k (2) |
| Mech. Monster | S1    | 11k  | 39k     | 40k     | 50k     |
| Mech. Monster | S2    | 6k   | 19k     | 8k      | 23k     |
| Mech. Monster | S3    | 10k  | 39k     | 40k     | 45k     |
| Death Knight  | S1    | 3k   | 9k      | 5k      | 14k     |
| Death Knight  | S2    | 2k   | 6k      | 3k      | 15k     |
| Death Knight  | S3    | 2k   | 9k      | 5k      | 14k     |

- **Z now beats X and Δ in every row**, about 2× X on heavies and the Death Knight. The leaders' extra damage is the
  3× poison (Arts, ignores DEF), which reaches the Mech. Monster's second life.
- Why the first version lost: X's real perk was its talent, the poison stacking up to 4 times (about 4× the poison
  damage on one target). Z kept the unmodded talent, so its better stats couldn't make up for that.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** Poison 3× as often plus Arts and Nervous riders on every hit; more range and Invisible during his skill.
- **Verdict (compared with the operator's own official modules, from the benches above):** **Strong after your update:** beats X and Δ in every row, about 2× X on heavies and the Death Knight. Worth the carry-rank check.
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                     | What the simulation does                                                                         | For Fish                                                         |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| "Poison ticks 3 times as often": same total faster, or 3× the damage? | Ticks 3× as often; same damage per tick, so 3× the damage (per-tick damage not checked in code). | Confirm; text: "poison deals 3× the damage (ticks 3× as often)". |

Same damage per tick, but 3x as many ticks overall, achieved by cutting the tick interval in 1/3.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**evenifyouforget**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-6997296441)):

> Thorns is alright. I don't really have any complaints about him in particular. The +1 range makes it way easier to get his skill 3 online, and being able to deal Physical + Arts + Nervous Impairment means he can get damage in vs any boss. You can't really go wrong with him.
>
> It is a little painful that he lacks any Alliance membership. He was a competitive DPS for me, only after being Isomorphed. But he does his job. Elemental damage is already premium, and you'd take Thorns Mod Z for the same reason as you'd take Tragodia. No more getting cooked due to lack of any elemental damage. It makes runs more reliable and helps the winrate overall.
>
> Well, that was just one test game with cheats. Not like I know what the real winrate is yet.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Thorns: Good as elemental tech for Op4 Gun but that's about it. Similar to Typhon, think that S3 should just jump to the infinite duration version on first skill activation.

## Mod Z Description (v2)

Attributes increased: HP +250, ATK +100, ASPD +10

Poison ticks 3x as often. Attack range +1. While skill is active, additional attack range +1, attack targets +1, and is Invisible. Attacks deal an additional 20% ATK as Arts damage and 5% of ATK as Nervous Impairment. After the first time skill ends, immediately gain max SP.

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Thorns Z (v2): max SP after the first skill end

- **Feasible:** yes [code], a one-time skill-end hook.
- **Overpowered:** no [reasoned]. Once per battle: it starts the second skill immediately, which is the same idea as Typhon's. It cannot loop.
- **Open from before:** you said it hurts that he has no Alliance. No Alliance is suggested yet.
