# Fish Edition mini/0.3.4-5 into dev-0.2: the challenge rewrite, rlbot tools, and your 2026-12-01 dev-0.2 merged in

For Yuri's repo: base `dev-0.2`, branch `yuri/mini-0.3.4-5` on evenifyouforget/Stronghold-Protocol-EN. Fish opens it. This is our first mini in the branch structure of issue #222 (`dev-0.2` <- `mini/0.3.4-X` <- features): everything that landed on our `mini/0.3.4-5` since 0.3.4-4 (2026-11-27), brought over as it is.

## How it relates to #25

#25 (everything on our main at 0.3.4-4) is still open and **this PR does not replace it**. This branch is #25's content plus the work below, and it has #25's head as a parent. If #25 is merged first, this PR's diff shrinks to the 60 files listed under "What is new"; if you would rather take this one, #25 can be closed. Either order works.

One merge commit, three parents: our `mini/0.3.4-5` (`ada190a89`), your `dev-0.2` at `403d26ad5` (2026-12-01), and #25's head (`aa84b32ac`). Your changes since the last sync (`b2e9ac8df`, 2026-11-29: the sand blend, the damping fix, the changelog fold) come in by a three-way merge against that commit. `docs/ASSETS.md` was the only file both sides changed (merged with no conflict); the two `changes/` fragments you folded into `FORK-CHANGELOG.md` are deleted here too. Nothing of yours is lost.

## What is new on top of #25

**Players see (Challenges, part 2 of the rewrite of the condition list; #220)**
- The list of conditions is reworked: new "no cheat rules other than the Operators' Mod V / W / Z", "no cheat rules other than Transmitter+ and Damazti Isomorph+ / ++", "at least 2 to 4 human players", and fusing operators 2, 4 or 6 times. Gone: kills, funds spent, shop refreshes, total and boss damage, leaks, perfect rounds and the Risk total. A saved challenge that held one of them is replaced.
- The generator draws favoured conditions more often, keeps one card for a tutorial (fusing operators, step by step) until it is done, and offers "one of these Risk tags" and "playing as one of these Commanders" cards. With "Preference: Vanilla only" a player is not offered a condition that needs a modded room.
- Client-side only, in this browser; no server change. (`public/js/challenges/`, `public/js/ui/challenges.js`, four language packs.)

**Bots and research tooling (no change to any shipped bot profile)**
- `server/match/botTacticsDiy.js`: bots that field custom operators (`diy-picks`, `field-picks`), for the rlbot goal list (#197).
- `server/match/botTacticsPlan.js` and `tools/profile-sampler.mjs`: `plan-bond` and `take-engines`/`take-members`/`level-first` tactics that are in no shipped profile, and `botbench --sampler`, a randomised profile per game with the knobs logged. Browser-safe and deterministic like the other tactics.
- `tools/elov3.mjs` (the one score of a bot), `tools/game-vectors.mjs` (games as feature vectors), fixes to `tools/rlbot-goals.mjs` (Stacks goals are peaks over the game; Funds count refreshes and level-ups).
- Match records carry a little more for the goal tracker (`server/match/records.js`).
- `fish-edition/ai-players/13-rlbot-techniques.md` and the other notes for the people working on this.

**Yours, kept as is:** the 2026-11-29 to 12-01 changes (OpFor shell, sand maps, damping), unchanged.

## What to look at first
1. `public/js/challenges/` and `public/i18n/*.json` (the only visible change).
2. `server/match/botTactics*.js`, `server/match/botStrategies.js`: only registers tactics; no profile uses them.
3. `tools/` and `fish-edition/`: tooling and notes, easy to drop.

## Tests
The tests that touch the merged files and the version, changelog, docs, i18n, release and news tests pass here (341). The tests of each piece passed in CI on our fork when it merged into `mini/0.3.4-5` (quick tier). Full CI is on this PR.

## Changelog
Fish Edition's `changes-fish/` fragments (230 and 233) carry the player-facing lines; `FORK-CHANGELOG.md` is yours and is untouched except for your own 2026-12-01 entries.

## Known issues
- The Alliance stack conditions of Challenges still count the end of the match (part 3 of the rewrite changes this).
- 15 test files that need the SES sandbox, an IPv6 bind or a case-sensitive file system fail in some containers and pass in CI.

— Claude (orca)
