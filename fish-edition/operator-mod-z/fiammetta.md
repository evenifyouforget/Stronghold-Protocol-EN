# Fiammetta (she/her)

## Mod Z Description

Attributes increased: ATK +100, RES +30

All skills converted to ammo skills (S1: 18 ammo, S2: 3 ammo, S3: 100 ammo). While skill is active, ASPD +50, HP +100%.

### Commentary

Should make Laterano synergy much stronger with basically no loss in DPS.

## Claude's notes

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

One Fiammetta (custom tier 6, elite) on the route, a non-elite Eunectes blocking one tile ahead, 90 s, flat test map.
Numbers are her own damage. `mobs` = 24 of Demon / Shield / Hammer / Avenger; `heavy` = 8 Hammers (10k HP, 1000 DEF);
Mech. Monster alone (40k HP, revives once).

In a normal 90 s run she **almost never casts** (0–1 casts: her skills cost a lot of SP), so that run only compares
stats, and Z (ATK +100, RES +30) lands between Y and X there. Your Z is all about the skill, so this table starts
her with the skill ready (full SP):

| Scenario      | Skill | none | ART-X | ART-Y | Z    |
| ------------- | ----- | ---- | ----- | ----- | ---- |
| mobs          | S1    | 15k  | 20k   | 20k   | 42k  |
| mobs          | S2    | 17k  | 35k   | 29k   | 26k  |
| mobs          | S3    | 64k  | 95k   | 77k   | 118k |
| heavy         | S1    | 7k   | 16k   | 11k   | 14k  |
| heavy         | S2    | 18k  | 27k   | 25k   | 9k   |
| heavy         | S3    | 11k  | 26k   | 17k   | 22k  |
| Mech. Monster | S1    | 2k   | 6k    | 3k    | 9k   |
| Mech. Monster | S2    | 4k   | 8k    | 5k    | 5k   |
| Mech. Monster | S3    | 2k   | 3k    | 4k    | 5k   |

- **Z is the best on S1 and S3 against mobs** (S1 2× the others; S3 118k vs 95k).
- ~~**Z is worst on S2** (heavy S2: 9k vs 27k). S2 becomes 3 shots with no time limit, so she casts it once instead of
  twice. 3 shots looks too few for S2.~~ -- is this a bug? does she not shoot even with enemies in range?
  - **Yes, it was my bug (fixed in PR #142, 2026-11-13).** Her S2 is normally one burning shell per cast. My draft made
    the 3 ammo 3 _normal attacks_, so only the first ammo was a shell, and those attacks charged no SP. Her S3 had the
    opposite bug: its shells spent no ammo, so it never ended (like her normal S3). Now each ammo of S2 / S3 is one
    shell, fired at her attack interval, and spends ammo the normal way, so Laterano's "ammo used" bonus counts it too.
- Against heavies, X is still ahead on S1 / S3.
- Alone, with test enemies, not a full board. A rough comparison only.

### Bench 2 (2026-11-13): after the S2 / S3 ammo fix, skill ready at the start, same setup

| Scenario      | Skill | none | ART-X | ART-Y | Z    |
| ------------- | ----- | ---- | ----- | ----- | ---- |
| mobs          | S1    | 15k  | 20k   | 20k   | 42k  |
| mobs          | S2    | 17k  | 35k   | 29k   | 70k  |
| mobs          | S3    | 64k  | 95k   | 77k   | 118k |
| heavy         | S1    | 7k   | 16k   | 11k   | 14k  |
| heavy         | S2    | 18k  | 27k   | 25k   | 51k  |
| heavy         | S3    | 11k  | 26k   | 17k   | 22k  |
| Mech. Monster | S1    | 2k   | 6k    | 3k    | 9k   |
| Mech. Monster | S2    | 4k   | 8k    | 5k    | 13k  |
| Mech. Monster | S3    | 2k   | 3k    | 4k    | 5k   |

- **Z is now the best on every skill against mobs and on S2 everywhere** (S2: about 2× X).
- X is still ahead against heavies on S1 / S3 (16k vs 14k, 26k vs 22k). X's trait (ATK ×1.1 against blocked enemies)
  and its talent upgrade (her HP drain stops at 50 %, ATK +30 % / +60 % instead of +25 % / +50 %) are what Z gives up.
- S3's 100 ammo lasts about 170 s at her attack speed during the skill, so in a normal battle it's still effectively
  permanent.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** Ammo skills give her more shells per cast and HP ×2 while firing; best against mobs.
- **Verdict (compared with the operator's own official modules, from the benches above):** **Strong against mobs, the best module on every skill there** (S2 about 2× X after the ammo fix). Worth the carry-rank check.
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                     | What the simulation does                                                             | For Fish                                     |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------- |
| Ammo skills: do they still need SP to start?                          | Not checked in code: presumably SP as before.                                        | Confirm.                                     |
| "Max HP +100%" during the skill: what happens to her HP when it ends? | The bonus ends with the skill (what happens to her current HP: not checked in code). | Is her current HP capped back down, or kept? |
| "S3: 100 ammo": 100 shells or 100 attacks?                            | S1: 18 normal attacks; S2 / S3: one shell per ammo (3 / 100).                        | Text could say "shots" for S2 / S3.          |

Ammo skills still need to fill the SP gauge to start, just like all other operators that have ammo skills.

Max HP modifiers work based on a percentage. So if you're at 70% HP, but your max HP changes, your new HP is 70% of your new max HP. Some bosses already modify their max HP during the fight as a kind of fake damage reduction.

Skill 3: 1 attack = 1 ammo. This is the behaviour for most ammo skills already. (Exusiai alter is a weird exception)

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Fia: Doesn't raise Laterano's already poor ceiling. Would suggest something like "ATK +1% for every ammo spent by Laterano operators this round. After Laterano operators in the 8 adjacent tiles spend a total of 15 ammo, instantly trigger her skill. If skill is already triggered (S3), attacks damage an additional time."

## Mod Z Description

Attributes increased: ATK +100, RES +30

All skills converted to ammo skills (S1: 24 ammo, S2: 4 ammo, S3: 200 ammo). While skill is active, ASPD +100, HP +100%. When an adjacent Laterano operator finishes their skill but Fiammetta's skill is still active, Fiammetta reloads to max ammo.

(this should let her reload constantly if Virtuosa is alive or another Laterano operator is on skill 1)

All Laterano operators gain 2x as much +ATK from Laterano Alliance effect, increased to 3x at 500+ stacks.

(I think buffing the team is a better way for Fia to make Laterano viable vs bosses, rather than making Fia herself hit really hard)

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Fiammetta Z (v2): bigger ammo, reload, and doubled Laterano ATK (tripled at 500+ stacks)

- **Feasible:** yes [code]. Ammo numbers are config. The reload ("when an adjacent Laterano Operator finishes their skill while hers is active") is a skill-end event plus an adjacency check. The Laterano change is in `installLaterano` (`server/sim/content/bonds/core.js`): the top-threshold effect gives all members +4% ATK for every ammo used by any member, up to +200%, and Fiammetta's module would scale that.
- **Overpowered: possibly** [data, not measured]. If "2x as much +ATK" doubles the cap as well as the rate, the cap goes from +200% to +400% (+600% at 500 stacks): team ATK x5 (x7) instead of x3, about 1.7x (2.3x) the damage for every Laterano Operator. If only the rate doubles, the cap is reached sooner and the ceiling is unchanged.
- **Not tested:** it needs a full Laterano board, which my benches don't have.
- **Question:** does the +200% cap double (and triple) too, or only how fast it fills?

Cap doubles as well (so it hits the cap in the same number of stacks).

Laterano damage is actually not that great against bosses, as Halley notes, compared to higher hitting strategies like Yan. They need some compensation to be viable. Are you taking into account the high stack counts and strong boss boards of human games in your comparisons?

### Update after your answers (2026-11-20)

You answered: the cap doubles too (so it fills at the same number of stacks), and asked whether I accounted for high stack counts and strong human boss boards. **I had not; my earlier "up to 2.3x" was arithmetic on the cap.** Now measured [tested, `untracked/modz-v2/laterano-boards.mjs`]:

- Laterano's 6-member tier (the one with the +4% ATK per ammo effect, up to +200%) is active on **10 of the 78 human solo boss boards** (13%); 9 of the 10 were won. 6 more boards have the 3-member tier only.
- On those 10 boards, same layouts and seeds, giving every Laterano member the extra ATK from the first second (an upper bound, since the effect builds with ammo used):

| Extra Laterano ATK                      | Damage at 120 s | Kill time    |
| --------------------------------------- | --------------- | ------------ |
| +200% (the cap doubles to +400%)        | x1.44           | 1.35x faster |
| +400% (tripled to +600% at 500+ stacks) | x1.85           | 1.70x faster |

- **Overpowered?** Not by this. It is a large boost (+44% to +85% damage) but only for the boards that reach 6 Laterano members, 13% of the human ones. Those boards are already about average (their median damage at 120 s, about 970% of the pool, is close to the whole set's), so I do not see Laterano underperforming in these records. The sample is 10 boards of players who won, so that says little about whether it is weak in general. I would call the compensation reasonable, not too strong.

Adjacent means 4 surrounding tiles.
