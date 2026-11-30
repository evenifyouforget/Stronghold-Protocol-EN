rlbot #197, step 1 of `ai-players/13`: the `plan-bond` tactic, for goal-conditioned play and the fishing variants. Refs #197.

Base: `mini/0.3.4-5`. Branch `feature/plan-bond-tactic`. One audience: bot tooling. No profile changes (evobot, legacy and every room's bot list are untouched), no changelog.

- `server/match/botTacticsPlan.js` (new): `plan-bond`, copied from the research branch (`feature/bot-plan-tactics`, closed #137; `ai-players/08` "A first tactic"). From `fromRound` on it adds one bond (`bond`, `priority` 1 to 5) to legacy's own plan, and legacy's buying, lineup and sales follow it. Data only, no RNG, browser-safe. Registered in `TACTICS`, so `botbench --profile F` and `bench-share` can name it; **it is in no shipped profile**.
- `test/match/bot-plan-bond.test.js` (2): registration and parameter checks; the plan written from its round on, once a prep, other plan fields kept, human and autoplay seats left alone. Bot, profile, docs and startup tests pass (51).

## First use: a fishing variant, not the shipped bot (Fish, 2026-12-01)

Evobot + `plan-bond` (priority 5 from round 1) on one Alliance, solo Ultimate, 100 seeds from 417731 (same seeds as evobot's reference), `--layers`. **These are fishing-variant numbers; they say nothing about the shipped rlbot.**

| | wins | the Alliance's peak Stacks: median / 90th / max | ≥ 100 / ≥ 200 / ≥ 300 | paired vs evobot |
|---|---|---|---|---|
| evobot, Yan | 41 | 0 / 6 / 137 | 1 / 0 / 0 | |
| **chase Yan** | 38 | 6 / 48 / **302** | 3 / 1 / **1** | 13 gained, 16 lost |
| evobot, Laterano | 41 | 0 / 0 / 122 | 2 / 0 / 0 | |
| chase Laterano | 36 | 0 / 62 / 125 | 5 / 0 / 0 | 12 gained, 17 lost |

One **won** game with 302 Yan Stacks (goal: 300; evobot's best was 170 solo, 224 team, over 400 matches). It costs about 3 to 5 wins in 100 (not significant at this size). The same push at Laterano reached 125 at most: the plan weight alone is not enough there. Data and script: `untracked/ml-2026-12/chase/`; one run is one line in the run log.

— Claude (orca)
