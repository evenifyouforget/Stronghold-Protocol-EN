rlbot #197, I6 follow-up: elov3 counts the plain Ultimate win rates, as Fish meant. Refs #197.

Base: `mini/0.3.4-5`. Branch `feature/elov3-rubric`. One audience: bot tooling (no game change, no changelog).

#234 scored only the 16 tag sets (62.5 each). Fish's rubric (2026-12-01): elov3 = solo Ultimate win rate × 100 + 4-clone Ultimate win rate × 100 + the sets. This makes it so:

- Two entries with no rules (`solo-ULT`, `coop-ULT`), 100 each; the 16 sets of the solo and co-op lists share the other 800 (grinder doc §4, split 50/50 by §6): 50 each. 18 entries, 1,000 at most. `--only ULT` runs just the plain ones.
- Evobot on the measured rates (#197, doc §6) scores about 249, not #197's "about 200" (the §4 draft, solo sets only). The test pins this. A full run is 18 entries: about 37.5 CPU hours at 200 seeds (5 h wall on 8 cores), so shark for anything beyond a few seeds.
- The grinder doc records the decision.

Tests: `test/elov3.test.js` (3): entries and weights, set strings equal the doc's, the score maths including evobot's rates.

— Claude (orca)
