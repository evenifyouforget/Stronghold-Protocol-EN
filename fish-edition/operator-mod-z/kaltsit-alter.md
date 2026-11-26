# Kaltsit Esperanta (she/her)

## Mod Z Description

Attributes increased: +50% Physical and Arts DR

Gains membership in Foresight. Can hold up to 4 equipments instead of 2.

<When obtained> Immediately refreshes shop, offering 3 items, prioritizing items compatible with Damazti Isomorph.

<When obtained (Elite)> Prioritizes items compatible with Damazti Isomorph which you do not already own.

<When sold> (Once player per match) Gifts a Kaltsit Esperanta to 2 random teammates at the start of next round's Rest Phase.

### Commentary

It's possible to give her membership in 3 additional Alliances. Truly, the ultimate passport holder.

She is also capable of pulling off some normally impossible combos due to the additional item slots.

She's also good for economy - she helps activate Foresight, and she has a useful <when obtained> effect that can be amplified by Investor. And the refresh is more efficient than normal shop refreshes when fishing for specific Alliance's items.

Gifting your friends a Kaltsit Esperanta should hopefully encourage team play.

## Claude's notes

Drafted on 2026-11-13, then left out the same day (PR #142): a module is only active on the promoted form, so her
effects couldn't work on the unpromoted one as your text needs. Two other findings from the draft, in case the idea
comes back in another form:

- **4 equipment slots** were workable: one cap per piece, read by the server, the bots, the invariant check and the
  client (3 places that assumed 2).
- **<When sold> (gift to teammates)** doesn't fit: a custom operator exists only in its owner's own custom slot, so a
  teammate who didn't pick her has no Kal'tsit Esperanta piece to receive.

## Mod Z Description (v2)

Attributes increased: +50% Physical and Arts DR

Gains membership in Foresight.

<When obtained (Elite) or promoted> Gains membership in your highest stacked active alliance that she isn't already a member of. Then repeat this 2 more times.

Kal'tsit Esperanta herself and all operators sharing at least one Alliance with her have +10 starting SP.

### Discussion

A re-attempt at a Mod Z, based on the idea that Kaltsit has travelled the world and made friends everywhere, hence her title, Esperanta. Truly the global passport.

Together with her base Assist Operator, this should now result in her having 5 memberships, and possibly gaining a 6th from Isomorph.

It's difficult to control the Alliances she will get, so it's hopefully not too overpowered that she can have so many memberships?

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Kal'tsit Esperanta Z (v2): +50% damage reduction; three extra memberships on obtaining or promoting; +10 starting SP

- **Feasible, but the most work** [code].
  - "+50% Physical and Arts damage reduction" is not a stat a module can carry today; the module stat list is HP, ATK, DEF, RES and ASPD (and a flat 50% reduction needs a new stat the battle reads).
  - "Gains membership in your highest stacked active Alliance she isn't already in, three times" needs per-piece granted memberships kept in the match state, set at obtaining or promotion. Items already do this for Isomorph, so there is a pattern to follow.
  - "+10 starting SP for her and everyone sharing an Alliance with her" is easy.
  - Earlier finding that still applies: module effects only work on the promoted form, and your v2 says "or promoted", which fits.
- **Overpowered:** can't say [reasoned]. A permanent 50% damage reduction is a very large defensive stat compared with any official module (which are percentages of HP/ATK-type stats); and she would carry up to 5 memberships, which raises every Alliance she joins. I would test the damage reduction first on its own.
- **Question:** is the 50% flat, applied after other reductions, or additive with them?

## What she does, and what feeds her (2026-11-24, Claude; qualitative probe first)

**Correction first.** My first bench (below) put her on skill 3 and on a Kjerag board. Both were wrong: skill 3 is the free-redeploy
skill (Fish: not useful in SPA), skill 2 is the one to use, and Kjerag (a bonus against cold and frozen enemies) has nothing to give
her. I picked them without reading her kit. Its numbers are not an estimate of her strength; they are kept only as a record.

**Her kit** (data/backups.json, `char_1052_kalts2`): a flying Medic. Talents: +30 % HP and DEF, block +1; allies entering her range get a
shield and extra healing (x2 for Rhodes Island operators). **Skill 2** (the one for SPA): 35 SP (starts at 20, 1 SP/s), ATK +125 %, wider
range, her attacks become medical units that hit for 350 % ATK **true damage to every enemy around the target**, stagger them 5 s and heal
allies around the target for 170 % ATK; 10 shots, can be stopped at any time.

**Probe** (`untracked/kaltsit-2026-11/probe.mjs`): one battle, her on skill 2, a 100M-HP dummy in range, 120 s, the module on, one
granted Alliance at a time (3 members, 40 layers). She shoots about 10 shots per cast and recasts after about 60 s: **the SP cycle,
not the ammo, limits her.**

| What | Result over 120 s (2 casts = 74,500 on one dummy) |
|---|---|
| Swift (SP back when a skill ends) | 3 casts, **+37 %** |
| Precision (ATK +58 %) | **+27 %** |
| Yan (ATK +59 %) | about +27 % (read over 90 s) |
| Skillful (attack speed) | +21 % |
| Kazimierz (a small ATK gain) | +9 % |
| Sargon, Siracusa | 0 |
| Laterano, extra ammo (+65 % at 40 layers) | 0 over a fixed window: the cast gets longer, the shot rate and the SP cycle do not change. Its other effect (+4 % ATK per ammo spent, 6 members) was not probed |
| The module's +10 starting SP | first cast at 5.7 s instead of 15.7 s, but **no extra damage over 120 s** (two casts either way); it only matters in a short round |

The module's own part is small in damage terms: its worth is the Alliances it grants (the best partners are Swift, then the ATK
Alliances) and the damage reduction. Whether the grant picks those depends on which Alliances the board has the most Stacks in.

## Bot bench of the built Z, on boards chosen from the probe (2026-11-25, Claude)

Legacy bot, solo ABYSS, 160 paired seeds per arm (start 224873), **skill 2**, 3 operators of the board's Alliance gifted at round 5
(Swift: Thorns alter, Reinhardt, Pinecone; Precision: Titi, Cross, Snowsant; Yan: the Yan operators of the earlier plan) and Kal'tsit
gifted promoted at round 5; she was on the board in every match. Arms per board: A no custom piece, C Kal'tsit without a module,
B Kal'tsit Z. Files: `untracked/kaltsit-2026-11/` (`run3.sh`, `scn/`).

| Board | A no custom piece | C Kal'tsit, no module | B Kal'tsit Z | B vs C | B vs A |
|---|---|---|---|---|---|
| Swift | 98 | 82 | 101 | +19 (z 2.5) | +3 (z 0.4) |
| Precision | 101 | 80 | 89 | +9 (z 1.3) | -12 (z -1.5) |
| Yan | 59 | 54 | 75 | +21 (z 2.9) | +16 (z 2.4) |

(wins of 160)

**Reading.**
- The module adds **+9 to +21 wins of 160 (6 to 13 points) over her bare slot** on every board, as the probe predicted for boards that
  feed her. That is a modest, not an overpowered, gain.
- Her bare slot costs wins (-5 to -21) on every board: a custom slot only pays if the module (and what it grants) makes up for the
  piece it displaces. With the module it breaks even on a Swift board, loses on Precision (n.s.), and **wins +10 points on the weaker
  Yan board**.
- The bot does not place her or shape its board for her; a human who builds around her granted Alliances should do better. Not measured:
  which Alliances the grant actually picked in each match, the damage reduction against the boss on human boards, a Laterano board
  with 6 members.

## First bench of the built Z (Kjerag board, skill 3: see the correction above) (2026-11-24, Claude)

Legacy bot, solo ABYSS, the same 160 seeds as the Typhon bench (start 224873), 3 Kjerag operators gifted at round 5, and Kal'tsit
Esperanta (tier 6 custom slot, skill 3, promoted) gifted at round 5; she was on the board in all 160 matches of both arms. Arm A (no
custom piece) is the Typhon bench's arm A. Files: `untracked/kaltsit-2026-11/`.

| Arm | Wins | LP lost / match |
|---|---|---|
| A no custom piece | 125 (78 %) | 3.9 |
| C Kal'tsit without the module | 90 (56 %) | 4.8 |
| B Kal'tsit Z | 106 (66 %) | 4.5 |

Paired: **B vs C** (what the module adds) wins +16 (17 lost, 33 gained; z 2.3), LP lost -0.3 ± 0.2; **B vs A** wins -19 (z -2.8);
**C vs A** wins -35 (z -4.8).

**Reading.** The module is worth about +10 points of win rate over her bare slot on this bot, so it is not overpowered: even with it,
a Kal'tsit slot is worse than no custom piece on this board (the bot puts a Medic on a Kjerag board and she displaces a piece that
helps; the bot does not shape its board around her granted Alliances). The damage reduction shows as fewer LP lost (-0.3 per match),
not as wins. Not measured: the grants on a board built for them, and the damage reduction against the boss on human boards
(`untracked/boss-board-2026-11/lib.mjs` can add her to a human layout).
