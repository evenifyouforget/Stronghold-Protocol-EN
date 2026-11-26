# Mod Z / W v2: where each module stands (2026-11-20)

Local file, not committed. One line per module: is the definition settled, what I would build as it reads, and what is still open. The detail and evidence are in each operator's file ("Claude's review of v2" and the updates under it). "Default" = what I would build unless you say otherwise.

| Module | Status | Default I would build | Still open |
|---|---|---|---|
| Typhon Z | settled | [Precision]; max SP at the first skill end, once per battle | "first time": per battle (my default) or per deployment? |
| Typhon W | **needs a bench** | the v2 text, built as drafted | whether the 30 revived enemies add or lose Kjerag stacks (you argue they compensate; not measured); it also needs extra-enemy plumbing |
| Rosa Z | settled | [Precision] added | none |
| Eunectes Z | settled | [Durable]; +3 per kill in range, 20 times per battle | none (optional: smaller cap) |
| Fiammetta Z | settled, one default | v2 as written; the Laterano ATK cap doubles (x3 at 500+ stacks) | "adjacent" = the 8 surrounding tiles (my default). Measured: +44% / +85% damage on the 13% of human boards with 6 Laterano members |
| Hellagur Z | settled | unchanged | none |
| Phantom Z | settled | [Victoria], [Raid], [Resilient]; Isomorph items without Damazti; **+3** stacks per deployment, 10 times | confirm the +3 (your "+3 x10 x5") replaces the +5 in the v2 text |
| Saileach Z | settled | unchanged | none |
| Saileach W | settled | [Aid]; +2 (+4 with 3+ Aid) stacks to all active Alliances after each cast | optional trigger limit per battle; stacks count toward tiers (my default: yes) |
| Shining Z | settled, one default | v2 text | does the start-of-battle Immortality count against her cooldown? (my default: no) |
| Siege Z | settled | [Swift]; DP limit 999 (already in PR #184); the DP-to-SP drain | none |
| Siege W | settled, one default | [Marvel]; 3 DP per Marvel stack | the 50-per-round cap applies to what she converts (my default) |
| Thorns Z | settled | v2 text: max SP at the first skill end | no Alliance yet (your note); none suggested |
| Viviana Z | **settled but probably weak** | v2 (RES -2 and DEF -200 per Burn burst) | measured: removing boss DEF entirely is worth about +12% on human boss boards, so the shred barely helps physical teams. Keep as is, or change to a "damage taken +X%" debuff (I can bench one)? |
| Weedy Z | settled | [Aegir] added | none |
| Weedy W | settled, wording | v2 text; Slippery goes only on enemies already on the field when the skill is activated | not measured (her skills don't cast on their own in my rig); keep that wording explicit |
| Rosa W | **built (PR #198), benched** | Aid + Marvel (keeps Assist Operator); Takes Off in the skill: +2 targets, ASPD -30, ATK scale x2, Bind 5 s, unbound first; +5 stacks per kill in range, 10 per battle | whether the stack line should be skill-only (my default: no); a real-board bench |
| Viviana W | **built (PR #198), benched** | Durable + Agile; Physical; ASPD copy; 10% ATK Corrosion; per burst -150 DEF and Illuminated (10 at most), permanent | stacks only while she is on the field (my default); a cap on the copy if it proves too strong; a real-board bench |
| Viviana V | **built (PR #199), benched** | Fish's draft 2026-11-25: free Nearl, Alliances for Mlynar / Nearl / Degenbrecher, Glimmering Touch with recorded boss damage, three combos | on 53 human boss boards +5.6 points of pool kills (9 of 18 losses won); Degenbrecher lands on boss-body floor tiles (checked) |
| Zuo Le Z | settled | [Swift]; Burn 5% and Arts 10% of ATK on every hit | none |
| Kal'tsit Esperanta Z | **not settled** | nothing yet | needs a new damage-reduction stat and per-piece granted memberships; is the 50% flat, applied after other reductions, or additive? |

## Rule: read the kit and theorycraft before any bench (Fish, 2026-11-24)

Before benching or balance-reviewing any Mod Z / W (and before deciding "overpowered" or "weak"):

1. **Read the operator's actual kit:** every skill (which one is the SPA skill), talents, trait, the numbers (`data/backups.json`
   `units[charId].forms[…]`, the kit in `server/sim/content/kits/`), and what her skills' costs and cadence are.
2. **Read what each Alliance's effect does** (`data/bonds.json`) and write down, before measuring, **which Alliances should feed
   which part of the kit and why** (damage, SP, speed, survivability), and which should not.
3. **Probe single battles** (one battle, one variable at a time, a dummy in range: `untracked/kaltsit-2026-11/probe.mjs`) to find
   what limits the operator, and to check the hypotheses. Minutes, not hours.
4. **Only then** choose the boards, the skill and the arms of a bot bench from that, and say in the write-up why those were chosen.
   Never a board or skill picked because a gift scenario or a baseline arm already exists.

Why: the first Kal'tsit Esperanta Z bench was on a Kjerag board (no synergy) with her skill 3 (the free-redeploy skill, useless in SPA)
because both were at hand; its numbers were void and I had already called the module "not overpowered" from them.

## Needs a decision before building

1. **Typhon W:** build as drafted and bench after, or bench the Kjerag effect first? (My advice: build, then bench; it is the biggest build and the least certain.)
2. **Viviana:** keep the DEF shred (weak but harmless) or change the lever.
3. **Kal'tsit:** worth the work? It is the heaviest build and I cannot yet tell if the 50% reduction is too strong.

## Before the in-game text is final

These are your plain-English definitions. The in-game text goes through the player-text blind read (as for #182) once the effects are settled, since the first versions of the existing text scored 60% with readers.
