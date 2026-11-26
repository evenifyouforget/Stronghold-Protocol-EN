# Weedy (she/her)

## Mod Z Description

Attributes increased: HP +250, ATK +100

All enemies Weight -2 while Weedy is alive. All of Weedy's damage is converted to Corrosion if the target is not under any elemental burst effect. For each 10% ATK increase Weedy has (counting up to 99 stacks), Weedy has +0.02/s natural SP regeneration and Water Cannon's redeployment time -1%.

### Commentary

Weedy will probably never be a boss killer. But we can make her very good at shifting and killing normal mobs.

Scaling with ATK means she should benefit more from being in Aegir, though she's a questionable choice to give Aegir membership to, compared to a boss DPS character.

Clarification: before DEF is correct, as if the damage type was altered from Physical to Corrosion. Likewise with any Arts/True damage she would normally deal.

## Claude's notes

### Draft implementation (PR #142, `server/sim/content/modZ.js`)

- Each hit Weedy lands on an enemy that isn't bursting is cancelled. Its **full amount before DEF** goes into the Corrosion
  gauge instead (my choice: the text doesn't say how much). At ~734 ATK one hit fills ~73 % of a normal enemy's gauge
  (1000) and ~37 % of a leader's (2000).
- A Corrosion burst on an enemy is the official one: 5000 flat damage and DEF −120, then an 8 s lockout where no gauge
  fills (her hits deal normal damage then).
- Enemy weight −2 and the SP part are in. The Water Cannon redeploy part is in too: when the cannon leaves, its 35 s
  redeploy is cut by 1 % per +10 % ATK she has at that moment (+50 % ATK: 33.3 s). With Mod Z the cannon uses the
  no-module version (35 s, no PUS-X perks); PUS-Y's is 27 s.

### Bench 1 (2026-11-13): Weedy alone vs. X / Y, real enemies, 90 s, flat test map

One Weedy (custom tier 6, elite) on the route, plus a non-elite Eunectes blocking one tile ahead. Numbers are Weedy's
own damage. Enemies: `mobs` = 24 of Demon / Shield / Hammer / Avenger mixed; `heavy` = 8 Hammers (10k HP, 1000 DEF);
leaders = Mechanical Monster or Death Knight alone (40k HP).

| Scenario      | Skill        | X          | Y          | Z (direct + bursts) | Z bursts  |
| ------------- | ------------ | ---------- | ---------- | ------------------- | --------- |
| mobs          | S1           | 7k         | 7k         | 41k (6k + 35k)      | 7         |
| mobs          | S2           | 6k         | 7k         | 39k (4k + 35k)      | 7         |
| mobs          | S3           | 29k        | 33k        | 48k (13k + 35k)     | 7         |
| heavy         | S1           | 1k         | 1k         | 21k (1k + 20k)      | 4         |
| heavy         | S2           | 1k         | 1k         | 10k (0k + 10k)      | 2         |
| heavy         | S3           | 7k         | 7k         | 38k (8k + 30k)      | 6         |
| Mech. Monster | S1 / S2 / S3 | 0 / 0 / 2k | 0 / 0 / 2k | 5k / 5k / 11k       | 1 / 1 / 2 |
| Death Knight  | S1 / S2 / S3 | 0 / 0 / 2k | 0 / 0 / 2k | 0 / 0 / 5k          | 0 / 0 / 1 |

(The same run without the blocker gave the same picture, slightly lower.)

### Reading

- **Z isn't strong because Weedy's damage got good:** her direct damage is the same as with X / Y. All the gain is the
  bursts: about **5000 every ~12 s per enemy she's hitting** (≈ 400 DPS each), and it **ignores DEF**. That's why Z is
  5–20× X / Y against Shields and Hammers (1000 DEF, where her normal hits do ~nothing) but only ~1.5× in `mobs` S3,
  where her skill already hits soft enemies hard.
- **Bosses:** a leader's gauge is twice as big and it walks past fast, so 0–2 bursts (5–10k of a 40k leader). Your
  "never a boss killer" holds.
- **My earlier "very strong" came from the first smoke test's fake enemies** (9000 HP, 200 DEF, slow): a 5000 burst is
  half of one, so kills jumped (13–20 vs. 2–5). Real waves are tankier, and most enemies still leaked past her alone.
- **The real lever is the conversion rate.** Converting the full pre-DEF hit makes the gauge fill in ~2 hits, so the
  8 s lockout is the actual cap. Converting the damage **after DEF** would make her useless again against armour (her
  hits on 1000 DEF are near the minimum). A fixed fraction (e.g. 25–50 % of the pre-DEF hit, like official element
  operators) would make bursts slower and tie them to her ATK, which also fits the "scales with ATK / Ægir" idea.
- Nothing here shows the "shifting" side (weight −2 plus her pushes). That needs a bench where pushing someone into a hole
  or back along the route matters.

Not yet benched: a full board (teammates, real stages, real round HP scaling), and the other Mod Z.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** Corrosion bursts: her damage fills the Corrosion gauge, weight −2 helps her pushes.
- **Verdict (compared with the operator's own official modules, from the benches above):** **Good on mobs, weak on bosses** (0–2 bursts on a leader). The gain is the bursts, not her direct damage; the conversion rate is the lever.
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                  | What the simulation does                                                          | For Fish                    |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------- | --------------------------- |
| "not in an elemental burst": which burst?                          | Any element burst.                                                                | Confirm.                    |
| "Each +10% ATK she has": buffs only? "+0.02 per second": per step? | Her ATK bonus at that moment, every +10% (99 steps at most): SP +0.02/s per step. | Text: "per +10% ATK bonus". |

Any elemental burst.

Buffs only, as in the rest of SPA.

+0.02/s works like Ptilopsis.

+0.02/s SP and Water Cannon redeployment time reduction both scale with the buff that depends on ATK.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Weedy: Unplayable. How tf am I supposed to buff her attack? Also Corrosion apparently doesn't work on bosses, at least in Yuri's version. I think a really funny idea could be "After an enemy goes back into the red box 3 times, it is killed."

## Mod Z Description (v2)

Attributes increased: HP +250, ATK +100

Gains membership in Aegir.

(this just gives her an easy way to buff her ATK. and she's Aegir race in canon so it's technically lore accurate)

All enemies Weight -2 while Weedy is alive. All of Weedy's damage is converted to Corrosion if the target is not under any elemental burst effect. For each 10% ATK increase Weedy has (counting up to 99 stacks), Weedy has +0.02/s natural SP regeneration and Water Cannon's redeployment time -1%.

## Mod W Description

Attributes increased: HP +250, ASPD +30

Gains membership in Swift.

Skill SP requirement -30% (stacks additively with similar buffs). On skill activation, inflicts all enemies with Slippery, and sets Water Cannon's cooldown to 1 second if it is currently on cooldown with a remaining timer longer than 1 second. Slippery stacks up to 5 times, lasting forever.

Slippery: -1 Weight per stack, and every 0.5 seconds, if touching a red box (Incursion Point), takes 1000/2000/4000/8000/16000 True damage.

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Weedy Z (v2): [Aegir]

- **Feasible:** yes [code].
- **Overpowered:** no [reasoned]. Her SP and Water Cannon bonus counts final ATK over base ATK (`atkGain`), so the devour's ATK counts. It is capped at 99 steps (+990% ATK), which no realistic board reaches.

### Weedy W (v2): [Swift]; SP requirement -30%; Slippery; Water Cannon cooldown to 1 s

- **Red box (your answer, 2026-11-20): where enemies spawn.** Feasible [code]: the sim has no such state today, but the first point of each enemy route is the spawn tile, and a check every 0.5 s for an enemy within about half a tile of it is a few lines. The SP requirement and the Water Cannon cooldown are easy.
- **Rarely fires as drafted** [code + reasoned]. A push moves an enemy at most 3.5 tiles (force level capped at 3), so only enemies within about 3.5 tiles of their spawn, or pushed back repeatedly, ever touch it. Slippery only goes on enemies on the field at the cast, so after the first seconds of a wave nobody is near the spawn.
- **The trap:** if Slippery also went on enemies that spawn later, each would take at least 16,000 true damage within 0.5 s of appearing (32,000 at 5 stacks). In the data that kills 99% of normal enemies (median HP 3,800), 63% of elites with one tick (86% with two), and 12% of bosses (29% with two). Please keep "enemies already on the field when the skill is activated" in the text.
- **Verdict:** keep; niche wave control, not a power spike. To make it matter more, add a push back toward the spawn rather than raising the damage numbers.

Rarely fires: are you sure, even with high Swift stacks and Elite active?

### Update after your answers (2026-11-20)

**Weedy W: you are right that "rarely fires" was too strong.** I assumed a cast every 30 s or so. Her S3 costs 37 SP and her S2 78 SP (natural regeneration is 1 SP/s), so natural casts are about 25 to 40 s apart, but Swift (a chance of 12 SP at skill end, and 15 more for everyone at 40 stacks), the -30% requirement and her own ATK-based SP regeneration can cut that a lot, and Slippery goes on every enemy on the field at each cast, including ones that have just spawned.

What decides the damage is how long a new enemy stays in the spawn tile, about 2 to 3 seconds at a speed of 0.4 to 0.5 tiles per second and about 1 second for fast ones. With casts 10 s apart a new enemy gets a stack while it is still on the spawn about 1 time in 4; at 5 s about 1 in 2. But it usually has 1 stack when it leaves the box: 1,000 true damage every 0.5 s (2,000/s). The median normal enemy has 3,800 HP, so it dies only if it stays about 2 s. Higher stacks (4,000 to 32,000/s) need an enemy to stay or be pushed back repeatedly. So at high cast rates it clears a share of the weakest spawns; it becomes a real kill zone only if casts come every 2 s or less.

**Not measured:** in my test rig her skills did not cast on their own (0 casts of S3 in 120 s), so I could not measure her actual cast rate; the figures above are arithmetic. Verdict: a moderate wave-control effect at high Swift, not a power spike. I would still keep the explicit text about enemies already on the field.
