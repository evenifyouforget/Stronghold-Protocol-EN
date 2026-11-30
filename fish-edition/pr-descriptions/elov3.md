rlbot #197, item I6: `tools/elov3.mjs`, the evaluator of the "elov3" goal (the SPA-CC grinder, #124 level 3). Refs #197.

Base: `mini/0.3.4-5`. Branch `feature/elov3`. One audience: bot tooling (no game change, no changelog).

## What it does

`node tools/elov3.mjs --bot evobot --seeds 200 [--out DIR] [--only solo|coop|H5,…] [--jobs N] [--list]` plays one bot on the 16 entries of `fish-edition/spacc/grinder-definition.md` (8 solo sets, 8 co-op sets; strings from "Running a set"), the same seeds in every entry, through `tools/botbench.mjs`, and prints each entry's win rate ± SD and the total out of 1,000.

- **Score:** each of the 16 entries is worth 1000/16 = 62.5 points at a 100 % win rate; total = Σ weight × rate, the SD adds the entries in quadrature. (The doc says "100 weight per set, split 50/50 between the lists"; this is that, normalised to #197's 1,000.)
- **Resumable:** with `--out DIR` each entry is written as it finishes, a rerun with the same bot, seeds and seed keeps what is there; a PID lock keeps two runs apart.
- **Cost:** 16 entries at 200 seeds is about 67 CPU hours (solo about 20 CPU s a match, co-op about 55). That goes to shark; `--only` is for a quick look.
- `test/elov3.test.js` (3): 16 entries and their weights, every set string equals the one in the doc and is a valid set of lobby rules, and the score maths. A real run (evobot, 2 seeds, solo C3) and its resume were checked by hand.

## To settle

- **#197's "about 200 for evobot" is not this formula's number.** It adds the two plain Ultimate rates (44 + 73) to the four scored sets, the older 10-entry rubric. With 16 entries of 62.5, evobot comes to about 165 (solo sets 33 + 13 + 19 + 16, co-op 63 + 30 + 55 + 15 + 15 + 5, headroom 0). The goal "300 of 1,000" should be read against the new number once it is measured: tell me if you want the plain Ultimate rates as entries instead.

— Claude (orca)
