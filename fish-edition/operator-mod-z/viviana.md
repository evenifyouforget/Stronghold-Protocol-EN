# Viviana (she/her)

## Mod Z Description

Attributes increased: HP +500, ATK +100

Can cast Glimmering Touch: cooldown 12 seconds, initial cooldown 0 seconds. Attempts to target an enemy within the range of any Kazimierz operator, prioritizing leader enemies, and queues an explosion on their position, in a 5x5 diamond snapped to their tile. Detonates after 7 seconds, inflicting 300% ATK as Burn damage and 300% ATK as Arts damage. If enemy was already under the effect of Burn elemental burst, the Arts damage is increased to 600% ATK multiplied by the number of living Kazimierz operators.

When any enemy suffers Burn elemental burst, their RES is permanently reduced by 2, up to 10 times. This debuff remains even if Viviana dies.

## Commentary

This is based on the enemy boss Viviana.

https://arknights.wiki.gg/wiki/Viviana/Enemy

You should be able to get the vfx/sfx from there.

Functionally this feels like some kind of cross of Lemuen and Blaze alter.

600% ATK times Kazimierz operators probably sounds like a lot, but keep in mind:

- it's once every 12 seconds
- it won't trigger without an external source of burn, since burn lasts 10 s and the cooldown of this is 12 s
- her s3 already deals like 250% atk/s in basic attack damage

So it's probably fine as a payoff for getting a somewhat difficult setup?

I was really hesitant to write a Mod Z for Viviana, since I think she's probably already viable as a custom operator? (I don't pick her personally, but she shouldn't be so bad that she's unpickable)

I did want to make her sufficiently cool and live up to her boss version. The explosion should deal big damage to live up to being an explosion.

Though, most of her strength is already given from base stats, consistent burn trigger, and further res reduction.

## Claude's notes

### Draft implementation (PR #142, `server/sim/content/modZ.js`)

- Glimmering Touch is ready at once and casts whenever an enemy is in range of one of her player's Kazimierz operators
  (herself included). It targets the first such enemy, but a Leader replaces a non-Leader. 7 s later every enemy within
  2 tiles (Manhattan) of that tile takes 300 % ATK Arts (or 600 % × living Kazimierz operators if it's already in a
  Burn burst), then 300 % ATK Burn.
- My choices: she must be alive when it detonates, and her ATK at that moment counts. The effects are placeholders
  (the generic zone / AoE ones): the enemy boss's effects aren't in our assets.
- The RES −2 per Burn burst is one battle-wide handler, so it keeps working after she falls.

### Smoke (2026-11-13): her alone, 60 s, four 60k HP / 0 DEF test enemies

| Module | Her damage | Burn bursts |
| ------ | ---------- | ----------- |
| none   | 34k        | 0           |
| Z      | 186k       | 15          |

- **Her own 300 % Burn fills a normal enemy's gauge (1000) by itself** (her ATK is well above 333), so every explosion
  bursts the normal enemies it hits. Leaders (2000) need about two. Most of the gain above is those bursts and the
  RES shred, not the 600 % path.
- The 600 % path still needs another burst source, as your commentary says: her own burst ends (10 s) before her next
  cast (12 s).
- Test enemies, not a real wave. Not benched against X / Y yet.

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

One operator (custom tier 6, elite) on the route, a non-elite Eunectes blocking one tile ahead (Siege for Eunectes
herself), 90 s, flat test map, seed 5. Numbers are the operator's own damage (Corrosion / Burn burst damage included,
element gauge fill not); kills in brackets. `mobs` = 24 of Demon / Shield / Hammer / Avenger; `heavy` = 8 Hammers
(10k HP, 1000 DEF); Mech. Monster / Death Knight alone (40k HP each; the Mech. Monster revives once, so ~39–40k means its first life
went down and more means the second took damage). Script:
scratchpad `modz-bench/bench-all.mjs`.

| Scenario      | Skill | none    | AFT-D     | AFT-Y    | Z         |
| ------------- | ----- | ------- | --------- | -------- | --------- |
| mobs          | S1    | 25k (4) | 60k (7)   | 36k (5)  | 233k (24) |
| mobs          | S2    | 43k (5) | 118k (12) | 86k (10) | 214k (24) |
| mobs          | S3    | 23k (3) | 34k (4)   | 27k (3)  | 221k (23) |
| heavy         | S1    | 42k (2) | 91k (7)   | 51k (4)  | 92k (8)   |
| heavy         | S2    | 82k (8) | 106k (8)  | 83k (8)  | 90k (8)   |
| heavy         | S3    | 42k (3) | 85k (6)   | 44k (3)  | 92k (8)   |
| Mech. Monster | S1    | 32k     | 39k       | 39k      | 39k       |
| Mech. Monster | S2    | 37k     | 39k       | 39k      | 43k       |
| Mech. Monster | S3    | 28k     | 39k       | 40k      | 39k       |
| Death Knight  | S1    | 8k      | 9k        | 39k (1)  | 20k       |
| Death Knight  | S2    | 0       | 0         | 0        | 0         |
| Death Knight  | S3    | 0       | 0         | 0        | 0         |

- **Z is far ahead on mobs** (214–233k and 23–24 kills vs at most 118k / 12 for D), from the explosions bursting
  everything they hit.
- On heavies Z ≈ D (90k). Every module takes the Mech. Monster's first life (~39k), so that row doesn't separate them. The Death Knight rows are
  erratic (0 on S2 / S3 for all).
- Alone, with test enemies, not a full board. A rough comparison only.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** A Kazimierz team's AoE: Glimmering Touch bursts Burn on whatever her Kazimierz operators reach, and every Burn burst shreds RES.
- **Verdict (compared with the operator's own official modules, from the benches above):** **Very strong on mobs** (214–233k vs at most 118k for any official module): the closest to overpowered of the set. Needs the carry-rank check and probably a tuning pass (the 300 % Burn alone fills a normal enemy's gauge).
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                                 | What the simulation does                                                                                                                  | For Fish              |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| "Leaders first": what's a Leader?                                                 | The enemy with the biggest stagger gauge in range of any of her player's Kazimierz Operators (bosses first).                              | Text: "bosses first"? |
| "600% … × the living Kazimierz Operators instead": replaces what? Does she count? | Replaces the 300% Arts part (the Burn stays); counts deployed, living Kazimierz Operators of her player, herself included when she's one. | Confirm.              |
| "Up to 10 times": per enemy or global?                                            | Per enemy: each Burn burst on an enemy lowers its RES by 2, 10 times at most.                                                             | Text: "per enemy".    |

Leader/elite/normal enemies are a classification of enemies, officially, that some effects already reference.

Replaces the Arts damage. I thought the original description already said so.

Viviana can be counted among the Kazimierz operators.

Up to 10 stacks on a particular enemy. Different enemies count it independently. No limit to how many enemies can be affected.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**evenifyouforget**, 2026-11-18 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-6993334618)):

> Viviana: she's alright as a main DPS. She does solid damage with skill 3, and her burn nukes are satisfying.
>
> However, there is a severe opportunity cost to even use her:
>
> - Adding her dilutes the pool (which is more of a concern for tier 6 since you really want to get Muelsyse)
> - She's weak until promoted (no module)
> - Promoting her costs resources that could have been used to promote someone else
>
> This is a shared concern with all the other mod Z/W. It makes custom operators still weak in general, and mod Z/W doesn't do that much to solve the problem.
>
> If you don't play with a commander like Muelsyse who can consistently promote an operator, you won't even have access to the module, so she won't be particularly powerful. And if you do run Muelsyse, that means you are giving up the chance to play DYY or Jessica who are probably stronger.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Viviana: Kazi has better things to do (like go 999 and have Mlynar nuke everything). Also every DPS op in Kazi does physical...

## Mod Z Description (v2)

Attributes increased: HP +500, ATK +100

Can cast Glimmering Touch: cooldown 12 seconds, initial cooldown 0 seconds. Attempts to target an enemy within the range of any Kazimierz operator, prioritizing leader enemies, and queues an explosion on their position, in a 5x5 diamond snapped to their tile. Detonates after 7 seconds, inflicting 300% ATK as Burn damage and 300% ATK as Arts damage. If enemy was already under the effect of Burn elemental burst, the Arts damage is increased to 600% ATK multiplied by the number of living Kazimierz operators.

When any enemy suffers Burn elemental burst, they suffer RES -2 and DEF -200, stacking up to 10 times. This debuff remains even if Viviana dies.

(made her a bit more useful for physical)

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Viviana Z (v2): RES -2 and DEF -200 per Burn burst, up to 10 times

- **Feasible:** yes [code]; a one-line change to the existing shred.
- **Overpowered: yes** [tested + data]. Enemy DEF in the game data: normal median 80 (max 3,500), elite median 550 (99% are at 2,000 or below), boss median 600 (maximum 1,200, all at 2,000 or below). At -200 per burst, 5 bursts take every boss to 0 DEF and 10 bursts (-2,000) take 99% of elites there too. Simulated alone against a boss-rank enemy with DEF 1,000 (script `untracked/modz-v2/vvana-def.mjs`): 7 Burn bursts in 120 s (the 6th at about 97 s) and DEF 0 by the 5th. A board with other Burn sources gets there much faster, and Zuo Le's new Burn-on-every-hit would feed it. Going from DEF 1,000 to 0 is roughly 2 to 3x damage for a physical dealer.
- **Suggestion:** -50 per burst (-500 at 10), or a timed debuff, or not on bosses.
- **Not measured:** how fast a Yan board reaches 5 bursts on a real boss.

As Halley pointed out, opportunity cost for being a DPS operator that doesn't actaully synergize well with Kazimierz' mostly physical damage.

It's also not reasonable to expect two custom operators with Mod Z/W on the same board. It's already so expensive to get one.

### Update after your answers (2026-11-20)

**I withdraw "overpowered".** My earlier 2 to 3x claim was for a single physical dealer against a DEF 1,000 enemy in a toy setup; I had not checked it on real boards. Now measured [tested, `untracked/modz-v2/shred-boards.mjs`]: the 78 human solo boss boards, same layouts, same seeds, every enemy's DEF lowered from the first second (the best case, since the real shred needs bursts first):

| DEF lowered by             | Damage at 120 s      | Boards with 1.5x or more | 2x or more | Kill time    |
| -------------------------- | -------------------- | ------------------------ | ---------- | ------------ |
| 500                        | x1.06 (median x1.03) | 1                        | 0          | 1.05x faster |
| 1,000                      | x1.11 (median x1.05) | 6                        | 0          | 1.08x faster |
| 2,000 (the full 10 stacks) | x1.12 (median x1.05) | 6                        | 1          | 1.08x faster |

Human boss boards hit far above enemy DEF (boss median DEF is 600), so removing it entirely is worth about +12%, and about +5% on the typical board. Your two points hold: she needs a tier-6 slot and a promotion, and two Mod Z/W Operators on one board is not realistic. **If anything the DEF shred is too weak to make her "more useful for physical".** A multiplier the real boards respond to (a "damage taken +X%" debuff like Typhon W's +40%, which stacks with Fragile) would do more; I can bench one if you want.

Retraction of the Zuo Le + Viviana combination worry: both need a Mod Z/W, so they would not share a board.

## Mod W Description

ATK +200

Gains membership in Durable and Agile.

Damage type changed to Physical. All other Kazimierz operators gain +ASPD equal to the amount of +ASPD Viviana has.

Attacks deal 10% of ATK as Corrosion damage. When enemies suffer Corrosion burst, they lose an additional 150 DEF (no limit), and gain Illuminated (limit 10 stacks).

Illuminated: -5% DEF and +5% Physical damage taken.

## Claude's review of the W draft (2026-11-25)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured. **Nothing here is benched yet:** the module is not built.

**Read first:** her kit (E2 Lv60, rank 7: ATK 633, interval 1.25 s, melee Arts, block 1; S1 charge hit, S2 steals 30 ASPD and hits everything she blocks, S3 15 s double hit) [data]. She is natively [Kazimierz] only [data]. The W adds [Durable] and [Agile], so she counts in three Alliances. Agile is +10 ASPD +1 per stack, on herself and the 4 tiles around her (8 tiles at 40 stacks); Durable (3 members) splits damage onto its members and puts 40% Fragile on whoever hits them [data].

### What the three parts do

1. **Physical damage + the ASPD copy** (all other Kazimierz operators gain as much +ASPD as she has). **This is the big lever** [reasoned]. Agile alone gives her +10 + stacks; at 40 stacks that is +50, at 100 stacks +110 (ASPD +110 is about 2.1x attack rate). The copy hands that to every Kazimierz operator wherever it stands, so it is the Agile Alliance with its range removed, for one Alliance. Physical is the right type for a Kazimierz team (Halley-Lu's point); the cost is her own T1 (+9% Arts damage) no longer applies.
2. **Corrosion on every hit.** 10% of ATK per hit fills the target's Corrosion gauge: 63 per hit at her base ATK, against a gauge of 1,000 (normal and elite enemies) or 2,000 (leaders and bosses) [code: `ELEMENT_GAUGE_MAX*`]. That is 16 hits per burst on a normal enemy, 32 on a boss. Her base rate is 0.8 hits per second, and the burst has an 8 s cooldown in which the gauge does not fill [code: `ELEMENT.erosion`]. So at base ATK a boss bursts about every 48 s (2 to 3 times in the 120 s); with Kazimierz ATK stacks and ASPD it is about every 20 s (5 to 6 times) [reasoned].
3. **The two debuffs on a burst.** The extra -150 DEF is nearly decoration: my shred measurement (this file, "Update after your answers") shows -500 DEF is worth about x1.06 and -1,000 about x1.11 on human boss boards [tested]. **Illuminated is the real part:** +5% Physical damage taken per stack. At the 3 to 6 bursts a boss gets in 120 s that is +15% to +30%, and +50% at the full 10 stacks, which the boss fight only reaches with help [reasoned]. For comparison Typhon W's flat +40% is the one you approved.

### Verdict

- **Feasible:** yes, medium build [code]. Corrosion on hit is the same shape as Zuo Le Z's Burn on hit; Illuminated is a stacking debuff with a Physical damage-taken factor; the ASPD copy is a live read of her ASPD bonus (needs a rule so it does not read itself back).
- **Overpowered:** **not obviously, but the ASPD copy is the part to watch** [reasoned]. It scales with Agile stacks, which a Kazimierz board can push high. It costs a tier-6 slot, a promotion, the Agile and Durable partners, and it only feeds Kazimierz. Not measured.
- **Does it fix "weak on physical teams"?** Yes, in a way the Z's DEF shred could not (+12% at best). The Illuminated factor and the copied ASPD are multipliers on the whole physical team, not on her.
- **Can she reach a boss?** She is a melee blocker, so she only corrodes what walks into her block. A static boss on a boss board may never be in her range [reasoned, not checked]. If that is so the Corrosion half works on mobs and not on bosses.

### Questions for you

1. **Illuminated:** permanent on that enemy, or timed? One stack per Corrosion burst, from any source or only hers? -- permanent and stacking
2. **The extra -150 DEF:** permanent, or lasting 8 s like the normal burst's -120? "No limit" does nothing once DEF reaches 0 (boss median 600) [data]. -- permanent and stacking
3. **ASPD copy:** does "the amount of +ASPD Viviana has" count everything (Agile, the S2 steal, items), and may an adjacent Kazimierz operator get both the Agile bonus and the copy (about twice as much)? -- yes, copies everything
4. **Illuminated's -5% DEF:** applied to her flat -150 as well, or to the base? (Minor, given the above.) -- see how Meteor's -%DEF works

### Suggestion

Keep the draft. Wording only: say "permanent" or a duration for both debuffs, and define the copy as "all +ASPD Viviana currently has, not counting what this effect gives". If it needs a safety valve later, cap the copy (say at +100) before touching the debuffs.

### What I would bench (after the build)

A Kazimierz board with a physical carry, W against bare slot, at fixed Agile stack counts (40 and 100), on mobs and on boss boards; the Corrosion burst cadence on a boss and a normal enemy measured in single battles first.

## Built from your answers (2026-11-25, PR #198)

Your answers, as built: Illuminated and the extra -150 DEF are **permanent and stacking** (Illuminated up to 10; the DEF with no limit); the ASPD copy takes **everything** (an adjacent Kazimierz Operator gets the Agile bonus and the copy); the -5% DEF is applied **as Meteor's -%DEF is**: after the flat part (`(base + flat) x (1 + pct)`, floor 0, `server/sim/units.js`), added to the other percentages. One thing I chose that your text leaves open: the stacks come **only while she is on the field**; what is already on an enemy stays when she falls.

**Probe and bench** (`untracked/modz-w-2026-11/vvana-probe.mjs`; two Kazimierz physical carries of ATK 4,500 behind her, one 500M-HP / DEF 600 enemy walking into her block, 90 s, 3 seeds, S2; the "membership only" arm is no module with the same two Alliances, so the table is the module's own effect):

| Agile Stacks | Alliances only | Z    | W      | W over Alliances only | Corrosion bursts | ASPD her / carry |
| ------------ | -------------- | ---- | ------ | --------------------- | ---------------- | ---------------- |
| none         | 527k           | 625k | 673k   | +28 %                 | 2                | 100 / 100        |
| 40           | 778k           | 625k | 1,211k | +56 %                 | 3                | 150 / 200        |
| 100          | 1,039k         | 625k | 1,859k | +79 %                 | 3                | 210 / 320        |

- **Reading.** On a boss, with Corrosion alone (no Agile) she gets 2 bursts in 90 s and DEF 600 is down to 54 by then, as I estimated (a boss gauge is 2,000). The copy is where W gets its size: carries at +200 instead of +150 ASPD at 40 Stacks, +320 instead of +210 at 100 [tested].
- **How many Agile Stacks do real boards have?** In your 2026-11-18 records (Ultimate, no cheats), the 52 of 121 seats with Agile active held a median of **112** Stacks (p75 170); in the 19 won seats with it a median of **140** (p75 241). So 100 is a typical number, not a peak (`untracked/modz-w-2026-11/agile-stacks.mjs`) [data]. ASPD is capped at 600, so the copy saturates around +250 Agile Stacks.
- **Kazimierz is rare.** Only 7 of the 121 seats had it active, so W is a payoff for a build almost nobody makes yet, and it only helps once Agile is high.
- **Verdict.** Strong where it applies (+56% to +79% of team damage on top of the Alliances at 40 to 100 Stacks, against a toy board of two carries), not obviously broken because of who can reach it and the slot and promotion it costs. If it needs a brake, cap the copy (say +100) first. Not benched on a real board: that needs the board-level carry-rank harness.

### More scenarios (2026-11-25; `untracked/modz-w-2026-11/vvana-scenarios.mjs`, same toy board unless said, 3 seeds)

"W over Alliances" = team damage with W divided by the same board with her two Alliances but no module.

| Scenario                                              | W over Alliances      | What it shows                                                                                                               |
| ----------------------------------------------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Skill S1 / S2 / S3 (Agile 100)                        | x1.77 / x1.79 / x1.67 | the skill hardly matters; the copy and the debuff do not depend on it                                                       |
| Carries ATK 1,500 / 4,500 / 9,000, Agile 100          | x1.90 / x1.79 / x1.76 | holds across carry strength                                                                                                 |
| The same, no Agile                                    | x1.40 / x1.28 / x1.25 | the Corrosion half alone: +25% to +40%                                                                                      |
| **She stands off the lane** (never fights), Agile 100 | **x1.99**             | the copy needs no fight (ASPD 210 for carries that Agile alone would not reach); the Corrosion half does not run (0 bursts) |
| Agile 250 / 500                                       | x2.00 / x1.17         | at 500 Agile alone is at the ASPD cap (600), so W adds only the debuffs                                                     |
| 50 tough mobs (40k HP), carries ATK 1,500, Agile 100  | x1.55                 | kills 19 -> 30 of 50                                                                                                        |

- **The copy is the module.** It works from anywhere on the board, so Viviana W is a Kazimierz ASPD aura first and a Corrosion applier second. It saturates at the ASPD cap, which sits near 250 to 500 Agile Stacks: the higher the Agile Stacks, the less W adds.
- **On mobs her Z is much stronger than the W** (same board, Agile 0: 43 of 50 mobs killed with the Z, 11 with no module, 13 with the W; with Agile 100: Z 43, W 30). The Z is the mob module, the W the boss and physical-team module, which makes the pair distinct.
- Corrosion bursts on a boss are 3 to 4 in 90 s in every variant: Illuminated stays at 3 to 4 stacks (+16% to +22% Physical damage taken), never near the 10 it allows.

## Mod V Description

I wanted a more unique idea, but I haven't quite decided if an operator having 3 alternate modules is okay.

Attributes increased: HP +500, ATK +100

<When obtained (Elite) or promoted> Obtain Nearl the Radiant Knight. (once only this match)

Grants Mlynar membership in Durable. Grants Nearl the Radiant Knight membership in Swift. Grants Degenbrecher membership in Raid. These memberships are granted regardless of who is obtained first, and remain even if Viviana is lost later. (but still require you to get a promoted Viviana once)

Can cast Glimmering Touch: cooldown 50 seconds, initial cooldown 0 seconds. Attempts to target an enemy within the range of any Kazimierz operator, prioritizing leader enemies, and queues an explosion on their position, in a 5x5 diamond snapped to their tile. Detonates after 25 seconds, inflicting 1500% ATK as Physical damage.

Boss round only: While Glimmering Touch is queued, records 10% of the damage your operators deal to the boss (starts counting from when Glimmering Touch is queued), and displays it above the boss. Adds the recorded damage to the Physical damage on explosion.

Combo effects are active only if the corresponding operator is also on the board (even if they're dead and Viviana is dead):

- Combo: Mlynar. Mlynar always has max charge for his Liberator trait. All Kazimierz operators have +30 ASPD. Increases the Glimmering Touch recorded damage percentage by 20%.
- Combo: Nearl the Radiant Knight. Viviana and Nearl the Radiant Knight can attack enemies in each others' range. All Kazimierz operators have +30% max HP. Increases the Glimmering Touch recorded damage percentage by 60%.
- Combo: Degenbrecher. Degenbrecher can be redeployed on ranged tiles and boss tiles (normally undeployable). Raid waits 1 second to attempt redeploying operators instead of 10 seconds. All Kazimierz operators have +30% ATK. Increases the Glimmering Touch recorded damage percentage by 40%.

(with all 3, expected 10+20+40+60 = 130% of recorded damage dealt as explosion damage)

### Review of Mod V (Claude, 2026-11-25; nothing built yet)

**Facts checked in the code.** Mlynar (tier 5): Kazimierz only. Nearl the Radiant Knight (`char_1014_nearl2`, tier 6): Kazimierz + Raid already. Degenbrecher (tier 6): Kjerag, Kazimierz and Swift already, so your grants add Durable to Mlynar, Swift to Nearl (new) and Raid to Degenbrecher (new; he ends with four Alliances). The registry already holds two modules per operator for six operators (`BY_CHAR` returns a list), so a third is a technical non-issue: it needs a `V` kind and a type code, and the places that print Z / W labels (to check). The shared boss pool already reports each player's own damage (`progress.bossDmg` / `.by` per player), so "damage your operators deal to the boss" can be read from it. Raid's wait is `no_attack_duration` = 10 s (first period never), so "1 second" is a one-number change for all Raid members. Raid lands on a free tile next to the most advanced ground enemy, within 2 tiles; whether a ranged (high-ground) tile is a legal landing for a melee operator is the part that needs new code.

**What it is.** Two halves that don't depend on each other: (a) the combos, which are permanent team buffs for Kazimierz (+30 ASPD, +30% max HP, +30% ATK, plus a free tier-6 Nearl and the memberships), and (b) Glimmering Touch, a delayed boss nuke that records 10% to 130% of the team's damage. (a) is a payoff for owning Mlynar and Degenbrecher; (b) is a boss-round finisher. That is a clear identity, and different from Z (mobs) and W (ASPD copy).

**Theorycraft on Glimmering Touch (arithmetic, not benched).** Let R be the board's damage per second on the boss pool, with all three combos (130%), cast at 0 s, detonating at 25 s, cooldown 50 s, a 120 s horizon (the one my board tests use; I have not checked the Final Assault's own clock):

| Board kills the pool alone in | with V      | why                                                                            |
| ----------------------------- | ----------- | ------------------------------------------------------------------------------ |
| 20 s                          | 20 s        | dies before the first explosion                                                |
| 30 s / 45 s / 58 s            | 25 s        | at 25 s it has dealt 25R and the explosion adds 32.5R: 57.5R is the whole pool |
| 80 s                          | about 48 s  | 72% at 25 s, then 22 s more                                                    |
| 120 s                         | about 75 s  | the second explosion lands at 75 s                                             |
| 200 s                         | about 120 s | needs three explosions: borderline at 120 s                                    |

So with all three combos V turns a board that is **1.6x too weak** into a win, and never makes a quick win slower. With only the base 10% it is +10% damage over 25 s: almost nothing. It is the strongest boss effect of any module so far, and unlike Viviana W it doesn't saturate. That may be what you want (a Kazimierz capstone), but it is the number to look at.

**Questions and gaps (answer inline; my default in bold):**

1. **Is the recorded damage reduced again by DEF?** The recorded damage was already reduced by the boss's DEF when dealt; running it through DEF again would erase it (boss DEF 600+). **Recorded part is added unreduced (as true damage); only the 1500% ATK part is Physical.** -- yes, reduced again by DEF. recorded damage includes all damage types already. the recorded damage should be >> any enemy's DEF, so I don't think it's a big deal.
2. **Does the explosion's own damage get recorded?** **No** (no feedback loop). And damage past the pool's remaining HP is wasted as for everyone, so an explosion after the pool is dead does nothing. -- no.
3. **Whose damage counts?** **The player's own operators' damage to the pool** (`.by[player]`, summons and Alliance damage included, the explosion excluded). In co-op, only your own board's, not the other players'. -- only this player's damage, only the operators as written. you can include non-operator damage if you can find an easy way to explain that in the text
4. **"On the board (even if dead, even if Viviana is dead)": what if Viviana is sold or benched?** As written, once she has been promoted once, she can be sold at once: the memberships stay and the combos run off Mlynar / Nearl / Degenbrecher alone, and her tile and slot are free. **The combos need Viviana fielded this battle (alive or dead); selling or benching her switches them off, but the memberships stay for the match.** If you want her sold to keep it working, say so; it makes V a one-time purchase. -- grants apply even on the bench. if sold, already granted memberships stay, but no new memberships get granted.
5. **"On the board" for the three:** **deployed in this battle's formation, alive or dead** (not benched). -- yes.
6. **Free Nearl.** **A fresh tier-6 1-star copy outside the shop pool** (like the DIY stock, so it doesn't drain the shared pool), put on the bench or hand; if there is no room, in the next free slot at the start of the round; once per match, and not lost if Viviana is sold. Merges like any copy, so two more make a golden Nearl. -- yes.
7. **What does Glimmering Touch do outside boss rounds?** 1500% ATK is about 11k on a 5x5 diamond after 25 s, aimed at a tile an enemy has long left: close to nothing against a normal round. That is fine if you want V to be a boss and Kazimierz-team module, but then the combos are the module on ordinary rounds and the cast is a boss-only feature. Alternative: **cast only when a leader or boss is in range of a Kazimierz operator** (so it doesn't waste its cooldown), and the explosion follows the target instead of staying on the tile (the draft says "snapped to their tile": a boss field's boss barely moves, a leader does). -- still casts on normal rounds, just doesn't add recorded damage.
8. **Is the damage "5x5 diamond" one hit on every enemy in it, and does the boss count as one?** **Yes, one hit each.** -- one hit per enemy overlapped, not per tile
9. **Combo: Nearl and Viviana "attack enemies in each others' range".** Viviana is Arts melee, Nearl Physical melee: this means each can attack what the other can reach. **Needs a range union, which the engine's `enemiesInKeys` makes cheap for these two;** say if you meant only that Viviana's block and Nearl's block cover each other. -- range union.
10. **Combo: Degenbrecher on ranged tiles and boss tiles.** He is a melee operator, so ranged tiles and boss tiles are new to him: **ranged tiles (high ground) only, also as a Raid landing tile**; "boss tiles" I don't understand in this game (the boss field has the same tiles): do you mean the tiles the boss body covers, or the Final Assault field's tiles generally? -- the 3x3 bosses do not normally allow deploying on their tiles. this combo makes those tiles deployable for Raid's redeployment.
11. **Raid 1 s:** all Raid members when Degenbrecher is on the board? **Yes, all of the player's Raid members**; with a 1 s wait they redeploy almost every time they stand idle, which may be too strong; a floor of 3 s is safer. -- all Raid members, not just Degenbrecher
12. **Persistence of the memberships** "even if Viviana is lost later": **a per-match flag set once a promoted Viviana with V has existed; the memberships then apply to every copy of the three operators the player owns.** What about a new match? It starts clear. -- doesn't persist to new matches. only for this match.

**My verdict before testing.** Interesting and different, and it gives Kazimierz the endgame piece the 7-of-121 seats never had. Risks: (1) the boss finisher at 130% makes any strong Kazimierz board close to a guaranteed win, so I would test the 1.6x on real Final Assault boards (the board-level harness I don't have yet), and might start the percentages at 10 / 10 / 30 / 40 (total 90) rather than 10 / 20 / 40 / 60; (2) the sell-her-at-once loophole in question 4; (3) the build cost is three tier-5 / 6 operators of one Alliance, which keeps it rare, as intended.

**Three modules?** Technically fine. The design cost is the picker: a third Viviana module on top of Z (mob killer, decided to stay) and W (ASPD aura) means three roles in one card; I'd keep V only if it is clearly the "Kazimierz endgame" role and not a second boss module (W's boss effect is the ASPD copy).

### Mod V bench (Claude, 2026-11-25; branch `feature/modz-vvana-v`, `untracked/modz-v-2026-11/vbench.mjs`)

**Setup.** Your 53 human Final Assault boards (solo, 2026-11-18 records, won and lost, no tokens). Each board gets four extra pieces on the free melee tiles nearest its centre: Viviana, Mlynar, Nearl the Radiant Knight and Degenbrecher (golden, E2). Four arms on the same boards and 3 battle seeds each (159 fights per arm): **A** Viviana without a module; **B** V with a 0% record share (the combos and the 1500% ATK explosion only); **C** V as drafted (10/20/60/40 = 130%); **D** V with 10/10/30/40 = 90%. "Won" = the pool is empty by the level's time limit.

| Arm | pool killed in time | median kill time | lost -> won | won -> lost |
| --- | ------------------- | ---------------- | ----------- | ----------- |
| A: Viviana, no module | 141 / 159 (88.7%) | 11.8 s | | |
| B: V, explosion without the record | 143 / 159 (89.9%) | 12.1 s | 4 | 2 |
| **C: V as drafted (130%)** | **150 / 159 (94.3%)** | 12.1 s | **9** | 0 |
| D: V at 90% | 149 / 159 (93.7%) | 12.1 s | 8 | 0 |

- **It is not broken.** Of the 18 fights arm A loses, V as drafted turns 9 into wins (half) and loses none. That is +5.6 points of boss clears on boards that were not built for it. My arithmetic said "a 1.6x-too-weak board wins": it does, but it is a **rescue effect**: most boards (the median kill is 12 s) are over before the 25 s explosion, so V never changes them. Of the 78 fights both arms win, 63 are slightly faster (median ratio 0.97) and none slower.
- **90% is no safer than 130%** (8 flips against 9): the effect comes from the explosion landing at all, not from the exact percentage. I would keep 130%.
- **The combos alone (arm B) do little here** (+1.2 points, noisy: 4 up, 2 down): their buffs only reach the Kazimierz pieces, and these boards carry no real Kazimierz team. On a built Kazimierz board they are worth the most (+30% ATK, +30 ASPD, +30% HP for the whole team), which this bench does not measure.
- Hard boards, example: boss_7, damage at 120 s of A 93% (no kill), B 122%, C 161%, D 144%; the kill time falls from never to 49 s.
- Boss tiles are plain map tiles (floor, low ground, build NONE): with V, Degenbrecher's Raid landing accepts them (checked on the boss boards).
- Not measured: the free Nearl, the memberships, the Raid change on a real Raid team, and a built Kazimierz team (these boards have none).
