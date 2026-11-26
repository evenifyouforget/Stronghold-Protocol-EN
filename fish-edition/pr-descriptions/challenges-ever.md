Fixes a misunderstanding in #213 (Fish, 2026-11-27): the "use one of A / B / C" Challenge must count an operator fielded **at any point of the match**, not only the final board. Ascalon, for example, farms Kjerag stacks and is taken off before the boss. Branch `feature/challenges-ever`, **stacked on #213** (which already holds #214; retarget to `mini/0.3.4-4` when #213 merges).

## What changed

- **Server (result payload):** `PlayerState.diyEver` collects the charId of every 自选 pick that goes into a battle (`player/round.js` `battleInput`, once per battle, so a pick taken off the board later stays); `buildResult` puts it in the player's row as `customSeen` (sorted), **only when non-empty**, so every other result and all golden matches keep their shape (goldens: 21 / 10 / 145 match).
- **Client:** `ui/stats.js` keeps `customSeen` (charId-shaped strings, at most 24) in the stored row, also in the compact form; `challenges/facts.js` `customIds` = `customSeen` plus the final board.
- **Condition:** true when one of the three is in `customIds`, otherwise **unknown** (not false), because a record from before this change holds only the final board. (It was true/false/unknown on the final board only.)
- **Text:** "Use one of these Custom Squad Operators in the match: A / B / C" (msgid changed, four languages). Changelog wording unchanged in meaning.

## Tests

`diy-shop.test.js`: a pick that went into a battle and was moved to the hand is in `customSeen`, not on the final lineup; a player with none has no key. `challenges-catalog.test.js`: facts from a record with `customSeen` (bad strings dropped), the condition counts Ascalon fielded early, a record with neither is unknown. Goldens, lint, typecheck, i18n and challenge tests pass.

## Notes

- Matches played on a server without this change give only the final board, so such a challenge can stay incomplete there (never a wrong completion).
- A new optional field in the result payload (server owners / Yuri): nothing reads it but the Challenges facts.
