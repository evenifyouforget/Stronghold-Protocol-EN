# Shining (she/her)

## Mod Z Description

Attributes increased: ATK +100, DEF +100

When healing allied units, applies immortality: When taking lethal damage, HP cannot go below 1 for 8 seconds. Immortality cannot stack. Cooldown for applying immortality is initially 0, but increases by 5 seconds every time immortality is actually triggered. Can heal allies that are already at max HP. (just to apply Immortality)

### Commentary

She's competing for the slot of a healer, which already makes her feel like a wasted slot. She's gotta be the best healer ever if she's going to be worth picking.

At high difficulties, it's common for units to be one-shotted, making heals not really an effective way to keep the team alive. That's what immortality hopes to fix.

## Claude's notes

### Team bench (2026-11-13)

Team bench: a team I picked, real enemies on one lane (flat map), 90 s, seeds 1–3 averaged. Wave: 8 each of Demon /
Shield / Hammer / Avenger with **HP ×4** (so the team can't kill everything and team damage isn't capped), plus a
Mech. Monster at 30 s. Script: scratchpad `modz-bench/team-bench.mjs`. Enemy ATK ×3. Team: Nearl the Radiant Knight, Surtr, Qiubai, Exusiai the New Covenant, Lemuen. "absent" = the
team without her.

| Module | Team damage | Operator deaths | Prevented deaths (all sources) | Kills / leaks |
| ------ | ----------- | --------------- | ------------------------------ | ------------- |
| absent | 601k        | 5               | 48                             | 18 / 15       |
| none   | 612k        | 6               | 49                             | 18 / 15       |
| PHY-Y  | 617k        | 6               | 49                             | 18 / 15       |
| PHY-X  | 613k        | 6               | 49                             | 18 / 15       |
| Z      | 623k        | 6               | 66                             | 18 / 15       |

- **Immortal works:** about 17 more prevented deaths per battle (the ~48 others are teammates' own effects, Nearl's
  and Surtr's).
- **The gain is small here:** +1–2 % team damage over X / Y, same deaths and kills. The saves happen, but each one only
  buys a moment unless she heals the operator back up, and her cooldown grows by 5 s per save.
- A team without its own survival effects would show more. This one already has Surtr and Nearl.

She would stand out more in a team that doesn't drain its own HP.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** A healer whose heal also saves allies from a lethal hit.
- **Verdict (compared with the operator's own official modules, from the benches above):** **About right, small.** The saves happen (~17 per battle), +1–2 % team damage over X / Y. Not implemented: healing allies already at full HP just to grant Immortal (your text has it; the in-game text leaves it out).
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                                                                  | What the simulation does                                                                    | For Fish                                                    |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| "grows by 5 seconds each time an Immortal takes effect": granted or saves? Per target or global? Reset each round? | When it actually saves someone; one cooldown per Shining (global); starts at 0 each battle. | Confirm; text: "each time it saves someone", "each battle". |

Immortality can be considered to have two states: ready, and active. Ready transitions to active when the operator would suffer lethal damage that is not already blocked by another kind of immortality.

The fatigue effect counts only when Immortality transitions from ready to active.

Count resets each round.

Can potentially trigger multiple times on the same target operator in rare circumstances.

One cooldown per Shining, in the case of multiple Shining.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**evenifyouforget**, 2026-11-18 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-6993472487)):

> Shining is a little underwhelming. This impression might be because I can't really tell if Immortality is being applied or not. The UI/VFX could use some work here. There could be an indication of Immortality ready/Immortality triggered, and how many stacks of [Immortality Granting Fatigue] Shining has.
>
> A QoL buff that might help her performance: Shining applies Immortality immediately to all operators at the start of the battle. When [Grant Immortality] is off cooldown, Shining prioritizes healing allies who do not have Immortality.
>
> This should make her Immortality application much more consistent, and prevent operators from getting sniped in the first few seconds of battle before Shining had a chance to grant Immortality.

**evenifyouforget**, 2026-11-18 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-6993567278)):

> Furthermore, I would suggest that Shining be able to do something useful even if the sheer survivability power she grants is completely unnecessary compared to other healers.
>
> > Gains membership in Agile.
>
> This is beneficial for herself already, as +ASPD will let her heal more frequently and have less gaps in Immortality application. It also means activating Agile is easier, and Agile is a relatively difficult Alliance to get normally due to not being Isomorphable.
>
> Making the standard this powerful means Phantom is probably way below the standard and will need a major rewrite.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Shining: Actually a fine tech option at tier 6 if you go infinite, assuming it works properly. I like your idea of giving everyone Immortal at the start of the stage. Maybe Immortal can refresh every 30 seconds?

## Mod Z Description (v2)

Attributes increased: ATK +100, DEF +100

Gains membership in Agile.

When healing allied units, applies immortality: When taking lethal damage, HP cannot go below 1 for 8 seconds. Immortality cannot stack. Cooldown for applying immortality is initially 0, but increases by 5 seconds every time immortality is actually triggered. Can heal allies that are already at max HP. Shining applies Immortality immediately to all operators at the start of the battle. When [Grant Immortality] is off cooldown, Shining prioritizes healing allies who do not have Immortality.

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

### Shining Z (v2): [Agile], Immortality for everyone at battle start, heals those without it first

- **Feasible:** yes [code]. The full-HP heal part is already in the game (#182). Still to build: the start-of-battle grant and the heal priority. I have not built these yet.
- **Overpowered:** no [reasoned]. It is purely defensive: Immortality only stops death for 8 seconds once per Operator and its fatigue grows each time it saves someone. [Agile] adds ASPD to her and the Operators around her, which is modest.
- **Question:** does the start-of-battle Immortality count against her grant cooldown (the +5 s fatigue)? I would say no, otherwise 8 starting grants cost her 40 s. -- Cooldown only increases when an operator takes lethal damage that triggers Immortality. It's not on grant.
- **Display:** your ask for an Immortality ready/triggered indicator is UI work and should come with it.
