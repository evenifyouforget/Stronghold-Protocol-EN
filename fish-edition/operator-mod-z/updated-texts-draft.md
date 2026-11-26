# Mod Z / W: updated texts, draft (2026-11-20)

**Status: a draft for reading. Nothing here is implemented or pushed; the game still shows the texts from #182.** Local file, not committed.

**What this is.** Every module as it would read if the playtest comments in GitHub #180 (yours and Halley-Lu's) were applied, together with your earlier clarifications, so the whole set can be read in one place. The comments themselves are copied verbatim into each `<operator>.md` under "Playtest comments".

**How to read it.** **Bold** marks what is new or changed against the text in the game now. "Now" is that current text. Where a comment was a complaint without a concrete fix, or I could not tell what it meant, the text is unchanged and the item is listed under "For you". Stats lines (HP, ATK, ...) are unchanged throughout. Alliance names are the game's own English ones.

## At a glance

| Module | What changes | From | Build |
|---|---|---|---|
| Typhon Z | + Precision | Halley-Lu | text only (Alliance list) |
| Typhon W | nothing (Halley-Lu: keep only Z) | Halley-Lu | - |
| Rosa Z | + Precision | Halley-Lu | text only (Alliance list) |
| Eunectes Z | + Durable | Halley-Lu | text only (Alliance list) |
| Fiammetta Z | replaced by an ammo-counting effect | Halley-Lu | sim change (new trigger, ammo counting) |
| Hellagur Z | nothing | Halley-Lu | - |
| Phantom Z | nothing yet; rewrite pending | Fish, Halley-Lu | - |
| Saileach Z | DP / redeploy effects replaced by Aid + Alliance stacks | Halley-Lu | sim change (new skill-cast hook; stacks added to Alliances) |
| Shining Z | + Agile; everyone starts Immortal; heal priority | Fish | sim change (start-of-battle grant, heal priority) + a display change (see below) |
| Siege Z | SP battery replaced by Marvel stacks | Halley-Lu | sim change (Alliance stacks from DP) |
| Thorns Z | skill bonuses stay on after the first cast | Halley-Lu | sim change (skill bonuses become permanent after one cast) |
| Weedy Z | examples of what counts as a buff | Halley-Lu | text only (for the example) |
| Viviana Z | nothing | Fish, Halley-Lu | - |
| Zuo Le Z | + Swift; Burn and Arts on every hit | Fish, Halley-Lu | sim change (drop the DEF-0 branch) |

## All modules

### Typhon, SIE-Z "Typhon's Z Adjustment"

Stats: HP +300

**Proposed:** **Joins the [Precision] Alliance.** Her ATK and ASPD bonuses from buffs are added up and split evenly (+1% ATK = +1 ASPD; ASPD at most +500, the rest goes to ATK); from 10 seconds after deployment, ASPD +100 for the rest of the battle, split the same way (so +50 ASPD and +50% ATK on its own)

Now: Her ATK and ASPD bonuses from buffs are added up and split evenly (+1% ATK = +1 ASPD; ASPD at most +500, the rest goes to ATK); from 10 seconds after deployment, ASPD +100 for the rest of the battle, split the same way (so +50 ASPD and +50% ATK on its own)

Where it comes from:

- + [Precision] membership (Halley-Lu).

For you:

- Halley-Lu also wrote: "I think S2 should be the permanently improved version after the first skill activation ends. Otherwise it doesn't proc early enough to be impactful." Not applied: which S2 effect becomes permanent, and does it replace the +100 ASPD at 10 s? (If this is the same idea as Thorns' below, one wording could cover both.)

### Typhon, SIE-W "Typhon's W Adjustment"

Stats: HP +300, ATK +150, ASPD +10

**Text (unchanged):** Attacks inflict Cold for 3 seconds; if the target is already Frozen, she shatters all enemies within 1 tile of it instead (Frozen or not): Frozen ends, they are Stunned for 4 seconds and take +40% Physical damage for 4 seconds (stacks with Fragile)

Where it comes from:

- No change proposed. Halley-Lu: "Very bad. I don't think any comp wants this, not even Kjerag. Pram2 is a better capout option and midgame Kjerag wants to stackmaxx and this works against that. Think just keep Typhon Z."

For you:

- Keep W as it is, rework it, or drop it? (The point about Kjerag: Shatter ends Frozen, which a stack-maxxing Kjerag board wants to keep.)

### Rosa, SIE-Z "Rosa's Z Adjustment"

Stats: ATK +700

**Proposed:** **Joins the [Precision] Alliance.** Marks enemies she damages (marks last the whole battle); when her skill ends, recovers 17 SP for each marked enemy that died during the skill, whoever killed it (no limit)

Now: Marks enemies she damages (marks last the whole battle); when her skill ends, recovers 17 SP for each marked enemy that died during the skill, whoever killed it (no limit)

Where it comes from:

- + [Precision] membership (Halley-Lu: "bare minimum").

For you:

- Halley-Lu: "strictly worse than Typhon Z"; the mod wants S3 but she may not kill most enemies on Ultimate scaling late. No further change proposed.

### Eunectes, HES-Z "Eunectes's Z Adjustment"

Stats: ATK +150, DEF +150

**Proposed:** **Joins the [Durable] Alliance.** Attack range becomes the 3×3 around her; +1 SP per second while an enemy is in range; when her S2 or S3 starts, Lures every enemy in range to her until the skill ends; each +1 ATK she gains from buffs also gives +1 DEF (up to +5000)

Now: Attack range becomes the 3×3 around her; +1 SP per second while an enemy is in range; when her S2 or S3 starts, Lures every enemy in range to her until the skill ends; each +1 ATK she gains from buffs also gives +1 DEF (up to +5000)

Where it comes from:

- + [Durable] membership (Halley-Lu: "bare minimum").

For you:

- Halley-Lu: "I don't think any comp wants this. Sargon has 10 billion damage with Passenger." No further change proposed.

### Fiammetta, ART-Z "Fiammetta's Z Adjustment"

Stats: ATK +100, RES +30

**Proposed:** **Her ATK +1% for every ammo spent by [Laterano] Operators this round. After the [Laterano] Operators in the 8 tiles around her have spent 15 ammo in total, her skill is triggered at once. If her skill is already active (S3), her attacks deal damage an additional time.**

Now: All skills become ammo skills, still started with SP (S1: 18, S2: 3, S3: 100 ammo; 1 attack = 1 ammo); during a skill, ASPD +50 and Max HP +100% (her HP keeps its percentage)

Where it comes from:

- REPLACES the ammo conversion (S1: 18, S2: 3, S3: 100 ammo; ASPD +50, Max HP +100% during a skill). From Halley-Lu's suggestion, reworded: "Doesn't raise Laterano's already poor ceiling. Would suggest something like 'ATK +1% for every ammo spent by Laterano operators this round. After Laterano operators in the 8 adjacent tiles spend a total of 15 ammo, instantly trigger her skill. If skill is already triggered (S3), attacks damage an additional time.'"

For you:

- Replace, or keep your version? Your original reason was Laterano synergy with no DPS loss, so the two aim at the same thing from different ends.
- Is the ATK bonus capped, and does it reset each round ("this round")? Does "triggered at once" skip the SP cost? Does it fire once, or each 15 ammo?
- "an additional time": a second hit of the same damage?

### Hellagur, SBL-Z "Hellagur's Z Adjustment"

Stats: ATK +150

**Text (unchanged):** Joins the [Raid] Alliance; after each attack, Max HP +50 and 1% Sanctuary (up to 80 stacks, kept through retreats and defeats, this battle only); each deployment (the first one too) gives 1 stack of Waxing (up to 10), each stack: healing received +20%, +20 ASPD Tenacity (like his talent; Tenacity doesn't stack, the highest counts), and dealing damage also deals Corrosion equal to 1% of ATK

Where it comes from:

- No change. Halley-Lu: "Would be great as a tier 5 option to stabilize. Raid/Assist Op is actually a very good combo because the 20% damage reduction has great synergy with Hellagur."

For you:

- (Relates to the tier question under General.)

### Phantom, EXE-Z "Phantom's Z Adjustment"

Stats: ATK +100

**Text (unchanged):** Joins the [Raid] and [Resilient] Alliances; [Raid] can always redeploy him as if his skill were ready, so he can make [Raid]'s move whenever no enemy is in his range

Where it comes from:

- No change applied. Halley-Lu: "Should be Vic as well. Don't know if I like this because Vic has much better things to do than to stack Resilient and Raid (cough cough agile cough cough precision)." You, on #180's Shining comment: Phantom "is probably way below the standard and will need a major rewrite."

For you:

- Add [Victoria] (the commenter is of two minds), or a bigger rewrite? Nothing concrete to draft yet; tell me a direction.

### Saileach, BEA-Z "Saileach's Z Adjustment"

Stats: HP +200, RES +30

**Proposed:** Block is always 0 and she is always Invisible; **joins the [Aid] Alliance. After she casts a skill, all active Alliances gain +2 stacks if [Aid] is active, +4 if 3 [Aid].**

Now: Block is always 0 and she is always Invisible; DP she earns is doubled; while she is alive, every Redeployment Time of yours ticks +50% faster (+300% during her skill: a 120-second timer then ends in 30 seconds)

Where it comes from:

- REPLACES "DP she earns is doubled" and the Redeployment Time speed-up (+50% / +300%). From Halley-Lu: "Unplayable. Even in SPA-CC DP is just not an issue if your units don't die. Neither is redeployment time. Think a better idea is to give her Aid and something along the lines of: After Saileach casts a skill, all active Alliances gain +2 stacks if Aid is active, +4 if 3 Aid. This does lead to some funny shenanigans if you're also stacking Swift." Block 0 / Invisible kept (not mentioned).

For you:

- How long do the added stacks last (this round, this battle, until her next cast)?
- "if 3 Aid": three [Aid] Operators on the board, or [Aid]'s third tier?
- Do the stacks go to [Aid] itself too, and do they count as real Operators for tiers (tier 3 stacks)?

### Shining, PHY-Z "Shining's Z Adjustment"

Stats: ATK +100, DEF +100

**Proposed:** **Joins the [Agile] Alliance. At the start of each battle, all your Operators are granted Immortal.** Her heals grant Immortal: for 8 seconds, lethal damage cannot bring the ally's HP below 1 (does not stack); **while her grant is off cooldown she heals allies without Immortal first**, and she also heals allies at full HP, just to grant it. Granting has a cooldown: 0 seconds at the start of each battle, +5 seconds each time one of her Immortals saves an ally

Now: Her heals grant Immortal: for 8 seconds, lethal damage cannot bring the ally's HP below 1 (does not stack); she also heals allies at full HP, just to grant it. Granting has a cooldown: 0 seconds at the start of each battle, +5 seconds each time one of her Immortals saves an ally

Where it comes from:

- + [Agile] membership (Fish, 2026-11-18).
- + everyone starts the battle with Immortal (Fish; Halley-Lu liked it).
- + she prioritises allies without Immortal while the grant is ready (your suggestion).
- Halley-Lu's variant, not applied: "Maybe Immortal can refresh every 30 seconds?" (instead of the +5 s cooldown growth).

For you:

- Does the start-of-battle Immortal count against her grant cooldown (the "+5 s each time it saves someone" fatigue)?
- Your display ask: an indicator on each Operator for Immortal ready / triggered, and on her the fatigue stacks. That's UI work; text above doesn't change for it.
- Her 8 s: the shield's duration once it triggers, as in your clarifications (ready until lethal damage, then 8 s).

### Siege, SOL-Z "Siege's Z Adjustment"

Stats: HP +300, ATK +100

**Proposed:** **Joins the [Marvel] Alliance.** DP she earns is doubled; every 0.5 seconds, DP above 90 is drained, **each 3 DP giving 1 [Marvel] stack (up to 50 per round)**

Now: DP she earns is doubled; every 0.5 seconds, DP above 90 is drained, each 1 DP giving 1 SP to every Operator of yours on the field

Where it comes from:

- REPLACES "each 1 DP giving 1 SP to every Operator of yours on the field". From Halley-Lu: "Unplayable? SP battery that takes some time to go online but by then most of the dangerous wave has passed. A funnier idea is that she also has Marvel, and instead excess DP is converted to Marvel stacks at a 3 DP to 1 Marvel stack ratio (with a cap of maybe 50 Marvel stacks/round) instead of generating SP. This does troll Vic comps a bit because Vic usually kills stuff fast."

For you:

- Replace the SP battery, or add this beside it?
- Related bug #176 (DP above the 99 cap is wasted before she drains it) matters for either version; its fix is separate.

### Thorns, LOR-Z "Thorns's Z Adjustment"

Stats: HP +250, ATK +100, ASPD +10

**Proposed:** Poison ticks 3 times as often (same damage per tick); attack range +1; **after his skill has been used once, its extra range +1, +1 target and Invisible stay on for the rest of the battle**; attacks also deal Arts damage equal to 20% of ATK and Nervous Impairment equal to 5% of ATK

Now: Poison ticks 3 times as often (same damage per tick); attack range +1; during his skill, range +1 more, +1 target, and Invisible; attacks also deal Arts damage equal to 20% of ATK and Nervous Impairment equal to 5% of ATK

Where it comes from:

- Halley-Lu: "Good as elemental tech for Op4 Gun but that's about it. Similar to Typhon, think that S3 should just jump to the infinite duration version on first skill activation." My reading of that, as written above.

For you:

- Is that what "jump to the infinite duration version" means? And should "Invisible" stay on permanently too?
- You: no complaints, but he lacks any Alliance ("competitive DPS ... only after being Isomorphed"). No Alliance suggested yet; which one, if any?

### Weedy, PUS-Z "Weedy's Z Adjustment"

Stats: HP +250, ATK +100

**Proposed:** While she is alive, every enemy's weight −2; her damage to a target not in any elemental burst all becomes Corrosion; for each +10% ATK she has from buffs **(such as Alliance bonuses, items and skills)** (up to 99 times), SP recovery +0.02 per second and the Water Cannon's Redeployment Time −1%

Now: While she is alive, every enemy's weight −2; her damage to a target not in any elemental burst all becomes Corrosion; for each +10% ATK she has from buffs (up to 99 times), SP recovery +0.02 per second and the Water Cannon's Redeployment Time −1%

Where it comes from:

- + examples of what counts as a buff, since Halley-Lu asked: "How tf am I supposed to buff her attack?" (text only).
- Halley-Lu's idea, not applied: "After an enemy goes back into the red box 3 times, it is killed."
- Halley-Lu: "Corrosion apparently doesn't work on bosses, at least in Yuri's version." Not checked in-game here; in the simulator a boss has a bigger element gauge rather than immunity.

For you:

- The "red box" idea is a different effect, not a tweak; want it drafted as an alternative?

### Viviana, AFT-Z "Viviana's Z Adjustment"

Stats: HP +500, ATK +100

**Text (unchanged):** Can cast Glimmering Touch (cooldown 12 seconds, ready at the start): targets an enemy in the range of any of your [Kazimierz] Operators, Leader enemies first; 7 seconds later its tile explodes in a 5×5 diamond, dealing Burn equal to 300% of ATK and Arts damage equal to 300% of ATK; on an enemy already in a Burn burst, the Arts damage is instead 600% of ATK × your living [Kazimierz] Operators (Viviana included); each Burn burst on an enemy lowers its RES by 2 for good (up to 10 times per enemy, kept after Viviana falls)

Where it comes from:

- No text change. Your #180 review: "alright as a main DPS ... a severe opportunity cost" (the general tier-6 point below). Halley-Lu: "Kazi has better things to do (like go 999 and have Mlynar nuke everything). Also every DPS op in Kazi does physical..."

For you:

- Nothing concrete to change; no action unless you want one.

### Zuo Le, SBL-Z "Zuo Le's Z Adjustment"

Stats: HP +400, ATK +100

**Proposed:** **Joins the [Swift] Alliance.** ATK gained from buffs is doubled; SP gained from anything other than natural recovery (such as offensive or defensive recovery) is doubled; every skill stores 1 more charge (a skill without charges gets 2); **dealing damage also deals Burn equal to 5% of ATK and Arts damage equal to 10% of ATK**

Now: ATK gained from buffs is doubled; SP gained from anything other than natural recovery (such as offensive or defensive recovery) is doubled; every skill stores 1 more charge (a skill without charges gets 2); dealing damage also deals Corrosion equal to 5% of ATK; on an enemy at 0 DEF, Burn equal to 5% of ATK and Arts damage equal to 10% of ATK instead

Where it comes from:

- + [Swift] membership (Fish: "would probably still not be overpowered"; Halley-Lu: "bare minimum").
- Corrosion and the 0 DEF clause removed; Burn and Arts always (Fish: "He'd probably be stronger without the Corrosion and 0 DEF clause, directly dealing Burn and Arts damage.").

For you:

- Burn and Arts on every hit, as your text suggests (not only against enemies at 0 DEF)? I assumed yes.
- You also noted he shoots the moment an enemy is in range, so many skill activations are low value; no change proposed.

## General (both commenters)

**Tier 6 is limiting.** Your #180 comment: Viviana is "weak until promoted (no module)", promoting costs resources, and adding her dilutes the pool; "This is a shared concern with all the other mod Z/W." Halley-Lu: "Tier 6 is extremely limiting as you mentioned. At the very least, allow the modules to come into full effect for elite tier 5 and some worse effects without elite."

For you: this is a rules change, not a text change, so it is not in the texts above. Two ways to read Halley-Lu: (a) the module's full effect on an elite tier-5 custom Operator, (b) a reduced effect (say, only the stat line and the Alliance, not the special effect) without elite. I can draft either; (b) needs you to say which effects survive.

## Summary of what needs you

1. Typhon W: keep, rework or drop. 2. Fiammetta, Saileach, Siege: replace with Halley-Lu's versions, keep yours, or both as alternatives. 3. Phantom: a direction. 4. Thorns and Typhon: the "permanent after the first cast" idea, confirm my reading. 5. Shining: whether the start-of-battle Immortal counts against her cooldown. 6. Which Alliance (if any) for Thorns. 7. The tier question.
