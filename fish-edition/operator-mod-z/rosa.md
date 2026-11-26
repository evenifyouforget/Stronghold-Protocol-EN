# Rosa (she/her)

## Mod Z Description

Attributes increased: ATK +700

Marks enemies that she deals damage to; On skill end, recover 17 SP for each marked enemy that died during the skill.

## Commentary

Rosa is pretty much powercreeped by Typhon at this point. She has a lot of catch up to do.

S2 is her ongoing DPS skill, and S3 is her utility skill mostly used for the Bind infliction or when the stage has ASPD debuffs. S2 has a long downtime of 80 seconds at skill level 7, while S3 is a somewhat more okay 34 seconds. Still a lot of time that you can't really wait in SPA.

Hence I proposed solving her SP issues with a "refund on kill" type gimmick that doesn't require her to do the last hit. It fully refunds S3 with 2 kills, and S2 with 6 kills. S3 is most likely the better skill for mob clearing, though it won't scale with ASPD.

Additionally, the baseline ATK increase of Mod Z is huge. This should comfortably beat Mod X (ATK +90, 160% ATK scale against enemies with weight 3 or higher) considering her base ATK is around 1100.

## Claude's notes

### Carry rank test (2026-11-13, PR #142 draft, `untracked/carry-rank/carry-rank-modz.mjs`)

The study's method (`ai-players/04-predictive-and-carry-rank.md`, `--pool wrap`). The board's top boss-damage operator is
replaced by Rosa (each skill, each module) on its tile, with its items. The board fights each boss of its round with an
unkillable pool; the score is the pool damage at the 120 s countdown, as % of the real pool (it can pass 100 %). Boards:
8 of the 12 won solo human boards (the 4 records from 2026-10-21 are gone). Modules only exist on an elite slot, so
only the 42 elite board × boss pairs (7 boards) compare them.

"Rosa's own" = the board with Rosa minus the board with the slot empty; "share" = that over the carry's own.

| Elite pairs (42)             | % of pool, median            | Own damage, median          | Share of the carry's own | ≥ the carry |
| ---------------------------- | ---------------------------- | --------------------------- | ------------------------ | ----------- |
| The human's carry            | 1741 %                       | +549 %                      | 100 %                    | —           |
| Slot empty                   | 867 %                        | 0                           | 0                        | —           |
| Qiubai S1 (reference)        | 1322 %                       | +176 %                      | 42 %                     | 12 / 42     |
| Logos (custom t6) S2         | 948 %                        | +190 %                      | 27 %                     | 3 / 42      |
| Rosa S1 none / X / Y / **Z** | 903 / 907 / 903 / **906 %**  | +23 / +61 / +37 / **+26 %** | 3 / 5 / 3 / **4 %**      | 0–2 / 42    |
| Rosa S2 none / X / Y / **Z** | 903 / 907 / 903 / **906 %**  | +27 / +40 / +36 / **+30 %** | 3 / 4 / 3 / **4 %**      | 0–1 / 42    |
| Rosa S3 none / X / Y / **Z** | 958 / 1008 / 977 / **993 %** | +16 / +38 / +24 / **+35 %** | 4 / 6 / 4 / **5 %**      | 1 / 42      |

(Medians of differences don't add up exactly; the full tables, with the 14 non-elite pairs too, come from
`node analyze-rosa.mjs rosa-0*.jsonl`.)

### Same Rosa alone, one tanky target (500 DEF, 30 RES), 60 s

| Skill | none | X   | Y   | Z       |
| ----- | ---- | --- | --- | ------- |
| S1    | 22k  | 26k | 32k | **47k** |
| S2    | 21k  | 24k | 30k | **45k** |
| S3    | 18k  | 21k | 27k | **41k** |

### Reading

- **Z works as written:** +700 ATK roughly doubles her damage on one target (2× no module, 1.5× Y). It does beat X.
- **But she's no boss carry with any module.** About 750 DPS alone is nothing next to a leader pool of millions: in a
  carry's slot she adds ~3–6 % of what the human's carry adds, and the board ends up close to "slot empty". Nobody in the
  table reaches the human carries either (Qiubai is best at 42 %), but Rosa is ~10× further away.
- **The refund doesn't help on bosses:** it needs marked enemies to die during the skill, and a leader round has few
  adds. Each skill was cast about once a minute in the single-target test. Her case for Mod Z is mob rounds, where the
  first smoke test showed S3 looping (15 casts and 40 kills in 90 s, vs. 2 casts and 0 kills without the module, on
  weak fake enemies). That needs a mob-round bench on real waves to confirm.

### Bench (2026-11-13): Z vs. the official modules, alone, real enemies, 90 s

Same setup as the other operators' benches (one Rosa, a non-elite Eunectes blocking, 90 s, seed 5). Her own damage,
kills in brackets.

| Scenario      | Skill | none    | SIE-X   | SIE-Y   | Z       |
| ------------- | ----- | ------- | ------- | ------- | ------- |
| mobs          | S1    | 7k (1)  | 15k (2) | 9k (1)  | 14k (3) |
| mobs          | S2    | 7k (1)  | 14k (2) | 9k (1)  | 14k (3) |
| mobs          | S3    | 13k (1) | 24k (1) | 18k (1) | 27k (3) |
| heavy         | S1    | 8k      | 20k (1) | 11k     | 22k (1) |
| heavy         | S2    | 7k      | 15k (1) | 9k      | 18k (1) |
| heavy         | S3    | 24k (1) | 38k (3) | 32k (3) | 88k (8) |
| Mech. Monster | S1    | 15k     | 28k     | 19k     | 29k     |
| Mech. Monster | S2    | 12k     | 23k     | 16k     | 25k     |
| Mech. Monster | S3    | 15k     | 28k     | 20k     | 31k     |
| Death Knight  | S1–S3 | 4k      | 7k      | 5k      | 8k      |

- **Z ≥ X nearly everywhere** (X is 1k ahead on mobs S1). **The big gain is S3 against heavies: 88k vs 38k**, where
  kills during the skill keep refunding SP. Elsewhere Z ≈ X: the +700 ATK roughly matches X's own perk.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** Mob rounds: S3 kills keep refunding SP, so the skill loops; the +700 ATK covers the rest.
- **Verdict (compared with the operator's own official modules, from the benches above):** **About right.** Z ≥ X nearly everywhere, big on S3 against heavies (88k vs 38k). Not a boss carry with any module (3–6 % of a human carry's damage in the carry-rank test).
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                                        | What the simulation does                                                                          | For Fish                                                  |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| "each marked enemy that fell during it": any killer? Marks from before the skill? A cap? | Any killer counts; a mark from any time in the battle counts (only her own damage marks); no cap. | Confirm; the text could say "(by anyone)" and "no limit". |

Any killer is ok.

Marks last forever, even between skills.

No mark cap.

No cap on the number of dead enemies that can be counted.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Rosa: Looks strictly worse than Typhon Z. Mod wants S3 but I don't think she will even be able to kill most enemies on Ult scaling in late rounds. Also should be part of Precision bare minimum.

## Mod Z Description (v2)

Attributes increased: ATK +700

Gains membership in Precision.

Marks enemies that she deals damage to; On skill end, recover 17 SP for each marked enemy that died during the skill.

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Rosa Z (v2): only [Precision] added

- **Feasible:** yes, a membership entry [code].
- **Overpowered:** no [reasoned]. The earlier verdict still stands (about right on mobs, not a boss carry). Precision's top effect makes all ranged Operators and the Precision ones ignore 30% DEF and RES once 3 different Precision Operators are on the field, which she helps reach; that is a team effect, not a Rosa one.

## Mod W Description

Attributes increased: ATK +150

Gains membership in Aid and Marvel.

Takes Off (always active). While skill is active, attack targets +2, ASPD -30, 2x ATK scale (so stacks multiplicatively with similar buffs), attacks inflict Bind for 5 seconds, prioritizes enemies without Bind.

When an enemy dies in her range, +2 stacks to all her active Alliances (up to 10 triggers per round).

(note about ATK scale: calculated the same way as "attacks deal 200% ATK as damage")

## Claude's review of the W draft (2026-11-25)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured. **Nothing here is benched yet:** the module is not built.

**Read first:** her kit (E2 Lv60, rank 7: ATK 1,007, interval 2.4 s, Physical sniper, range 4-3, heaviest enemy first) [data]. S1 here is the generic ATK +60% (30 s, 35 SP, start 10); S2 split shot (+1 target, ATK +60%, 60 s, 80 SP, start 45); S3 shoots Bind forks at the 3 heaviest enemies for 7 s (34 SP, start 12). SP regenerates 1 per second and not while the skill runs [data]. Natively she is only an Assist Operator; the W gives [Aid] and [Marvel] [data]. Bosses and leaders are not immune to Bind (they are immune to stun, sleep, cold, freeze, levitate and fear) [code].

### What the draft does

- **While the skill is active:** x2 ATK scale and ASPD -30 is x1.4 damage per target per second; +2 targets makes it 3 targets (4 with S2). That is about x4.2 to x5.6 of her old output against a crowd, and only x1.4 against a single boss [reasoned].
- **Every hit Binds for 5 s** and prefers unbound targets. Her interval is about 3.4 s with the -30 ASPD, so each volley re-binds the old targets and picks up 2 to 3 new ones: close to a permanent root on whatever is in her range, on bosses as well [reasoned]. That is crowd control more than damage.
- **Kills give +2 stacks, up to 10 times per round,** so at most +20 per round to Aid and Marvel (and any Alliance an item gives her).

### Findings

1. **Wording conflict:** "Takes Off (always active). While skill is active, ..." says both. The two readings differ a lot: always on is a permanent x4 crowd-killer with a permanent root; skill-gated is on about 45 to 50% of the time with S1 or S2 (cycle 65 s for S1, 140 s for S2) and about 17% with S3 (7 s of every 41) [reasoned]. Please say which. -- only Takes Off is always active. the rest is only when skill is on
2. **S3 does not fit the module.** It lasts 7 s and already Binds, so the W's effect would be on for a sixth of the time. The module wants S1 or S2, which the bot and the player have to pick on purpose. -- S2 is intended
3. **It is not a boss fix.** Boss damage goes up x1.4 during the skill only, and ATK +150 is a fifth of the Z's +700. In the carry-rank test (this file) the Z's own share was 4 to 6% of the carry's damage; I expect the W to stay in the low single digits against a boss [reasoned]. If the aim is "Rosa kills late Ultimate enemies", the module as drafted helps mobs, not heavies or bosses. -- is it not fine to let Rosa play a more supporting role?
4. **The +2 stacks are modest.** +20 per round at most, to two Alliances, against Saileach W's +2 or +4 to every active Alliance after each cast. Over a 20-round game +400 Marvel stacks is +80 Funds and more free refreshes: a small economy effect (it serves the Funds goals of #197), not a power effect. -- could buff it to +5 then? trigger limit is per battle.
5. **Assist Operator:** the W gives two memberships; does she keep Assist Operator (Kal'tsit does)? "Per round" or "per battle" for the 10-trigger cap (Eunectes Z is per battle)? -- keeps Assist Operator
6. **Priority:** "prioritizes enemies without Bind" replaces her heaviest-first rule. Among the unbound ones, heaviest first? -- yes

### Verdict

- **Feasible:** yes, medium build [code]: Bind exists, extra targets and an attack-scale multiplier exist (S2, Typhon), the stack grant is the Phantom / Saileach shape.
- **Overpowered:** no [reasoned]. Strong on mob waves if always on; not a boss carry either way.
- **Does it fix her?** Partly. It gives her a job (a Bind-stalling sniper that keeps enemies in range), but not the damage she lacks.

### Suggestion

Decide (1) first. If you want a boss role, the lever is what the Z used: refunding SP on kills (so the skill, and with it the W, is up more of the time), or a damage-taken debuff on the bound (a Bound enemy takes +X% damage), which is the kind of multiplier real boards respond to (see Viviana's note above). I can bench either.

Fish: So my question now is can she generate enough wave-clearing value and economy value to justify not being a bosskiller. If not, then I'll see about redesigning her into a bosskiller role. But I think more non-bosskillers with more varying purposes is interesting.

## Built from your answers (2026-11-25, PR #198)

Your answers, as built: only the **effects after "Takes Off" are skill-only** (ATK scale x2, ASPD -30, +2 targets, Bind 5 s, unbound first; "Takes Off" is just the name); **S2 is the skill it is meant for**; she **keeps Assist Operator**; among unbound enemies **heaviest first**; the 10 triggers are **per battle**; and the stacks are **+5** (50 a battle, the same as Siege W's 50 a round: your "could buff it to +5 then?"). One thing I chose that your text leaves open: the stack line is **not tied to the skill** (it is its own paragraph).

**A bug I fixed on the way:** "in her range" first used the enemy's centre rounded to a tile (as Eunectes Z does); an enemy's body covers tiles, so 4 kills in 5 did not count. It is now the engine's own range test. **Eunectes Z uses the same round-off; I have not checked whether it undercounts there.**

**Probe** (`untracked/modz-w-2026-11/rosa-probe.mjs`; Rosa alone on S2, 150 s, 3 seeds, a stream of enemies walking past; none = no module):

| Enemies | | killed | leaked | her damage | Aid / Marvel stacks |
| ------- | - | ------ | ------ | ---------- | ------------------- |
| 50 mobs (6k HP, 150 DEF) | none / Z / **W** | 8 / 13 / **28** | 42 / 37 / **22** | 83k / 146k / **238k** | 0 / 0 / **45** |
| 120 weak (3k HP, 50 DEF) | none / Z / **W** | 17 / 19 / **67** | 103 / 101 / **53** | 95k / 166k / **262k** | 0 / 0 / **50** (the cap) |
| 20 heavies (40k HP, 600 DEF) | none / Z / **W** | 1 / 2 / **1** | 19 / 18 / **19** | 61k / 123k / **249k** | 0 / 0 / **0** |

- **Wave-clearing: yes.** Alone she kills 2 to 4 times as many mobs as with the Z and halves the leaks, in a single cast (her skill was up 40% of the 150 s; S2 is a 60 s skill every 140 s). On S1 it is the same shape with fewer kills (16 and 37) [tested].
- **Economy: yes, about Siege W's size.** 45 to 50 Marvel stacks a battle is +9 to +10 Funds a round and more free refreshes, and as many Aid stacks (DEF and redeploy time). Over 15 mob rounds that is about 140 Funds, against the human median of 182 spent in a whole game [reasoned from the table and the Marvel text]. That is with Rosa as the main killer; on a real board others take some of the kills.
- **Heavies and bosses: no.** She doubles her own damage (249k against the Z's 123k) but 20 heavies of 40k HP are 800k, and nothing dies; Bind holds them in place, which helps the rest of the board [tested].
- **Verdict.** A mob-and-economy supporter, as you hoped, with a real number behind it. Whether it is enough to skip the boss-killer redesign is your call; I would keep it, and leave the boss role to another operator. Untested: how it plays beside a full board, and with S2's cadence on a real SP budget (S2 is down 60% of the time).

### More scenarios (2026-11-25; `untracked/modz-w-2026-11/rosa-scenarios.mjs`, 3 seeds, S2, 50 mobs of 6k HP unless said)

| Scenario | none / Z / W |
| -------- | ------------ |
| Short battle, 60 s: kills | 3 / 6 / 10 (stacks 20) |
| 90 s: kills | 6 / 11 / 26 (stacks 45) |
| **Beside three killers** (ATK 1,200), 120 s: kills / leaks | 31 / 38 / **50** kills; 19 / 12 / **0** leaks; her own kills 8 / 13 / 23; stacks 50 |
| Beside three killers (ATK 3,000): her own kills | 2 / 5 / 12; stacks **50** (the cap) |
| Leader (3M HP) + 40 adds: adds killed; leaked | 7 / 11 / **24**; 34 / 30 / **17**; stacks 40; her damage to the leader 15k / 44k / 27k (of 3M) |
| 20 heavies, nobody else: first leak at | 67 s / 67 s / **77 s** |
| S1 vs S2, W kills at 60 / 90 / 120 s | S1 11 / 15 / 16, S2 10 / 26 / 28 |

- **She keeps her value beside a real team.** With three killers beside her the stacks stay at the 50 cap even when she is a minor killer (2 to 12 of 50 kills), and with ATK-1,200 killers the W makes the difference between 19 leaks and none.
- **S2 is the right pick** from about 90 s (S1 is ahead only at 60 s by a hair); at 60 s neither has time to matter.
- **Bind is a delay, not a wall:** +10 s before the first heavy gets through; she binds 3 at a time, and it does nothing to the front of a long stream.
- **On a leader she does less than the Z** (27k against 44k): the "unbound first" rule sends her shots to the adds. That is the cost of the support role, and small next to 3M HP.
