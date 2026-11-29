Challenges, part 1 of the condition rewrite (#220): the catalog becomes Fish's list of 2026-11-27, as far as the facts we already record can check it. Refs #192, #220.

Base: `mini/0.3.4-5`. Branch `feature/challenges-conditions-1-b`. One audience: the Challenges catalog (client only, no server change).

## Scope of this PR (so we know when it is done)

In:
- Every line in `catalog.js` carries a category: **favoured**, **less** (offered but rarely) or **tutorial**, and what it needs from the rest of the card (`provides` / `excludes`).
- New lines the records can already check: difficulty ≥ 1 (the "Standard or higher" no-op), "no cheats other than Mod V/W/Z", "no cheats other than Transmitter+ / Damazti Isomorph+ / ++", "fuse N times" (tutorial, 2 / 4 / 6), "with N humans" (2 to 4), and the resolvable ids for "one of these Risk tags (or higher)" and "playing as one of these Commanders".
- `cheatKeys` in the facts (which cheat rules were on), so the two cheat lines can be true or false; before they would always have been "unknown".
- Texts for the new lines in the four language packs.
- The ratings prior regenerated with `tools/challenge-prior.mjs` on the same 2026-11-18 human records as before (the ratings shared with the old file come out identical).
- Cards saved by 0.3.4-4 with a line that no longer exists drop (and are replaced); completion no longer throws on such a card; the history of finished cards is kept as it is.

Out (later parts): the generator weighting by category, the tutorial slot and the "tutorial done" memory, the "at any point" Alliance stacks and the other lines that need new server facts (Isomorph counts, free-refresh streaks, bursts, Transmitter gifts, ATK multiples, "alternate Alliance module"), new outcomes ("survive to round X", "defeat the final boss"), and the generator offering tag-any / band-any cards.

## What changes for players

- Fewer kinds of line, aimed at what the lobby is for: the lines on kills, funds spent, shop refreshes, total damage, boss damage, leaks, perfect rounds and Risk total are gone (Fish's "explicitly excluded" list); a card of 0.3.4-4 that held one is replaced at the next load. Points already earned are kept.
- Cards can say "No cheat rules other than the Operators' Mod V / W / Z", "…other than Transmitter+ and Damazti Isomorph+ / ++", "Fuse operators at least N times" (worded as 0.3.4-4's "promote"), "At least N human players".
- The Alliance lines of 0.3.4-4 (layers at the **end** of the match, active Alliances) stay for now: without them the harder levels have nothing hard to ask. They go when the "at any point" lines arrive.

## Checks

- The challenge tests (29) and the i18n, docs and changelog tests (199 in all) pass; the new tests cover the cheat lines, compatibility of the new lines, merges, and a panel and history saved with removed ids.
- Panels, 200 seeds per level against the old catalog: at levels −3 and 0 every card is within tolerance in both; at level 3, 16% (old 17%) are out of tolerance; at level 6, 33% (old 33%). Without keeping the Alliance lines the new catalog was at 31% and 67%, which is why they stay.
- Ability fitting has fewer performance lines to learn from (kills, funds and so on are gone), so a strong history moves it less; the test histories now use what the catalog still measures.

## Known issues

- **The ratings of the two cheat lines are not data.** No human record in the set has a cheat on, so they come out equal to "no cheats" (0.76). Placeholder until cheat-using matches exist; they are rare cards anyway.
- Alliance stack lines still count the end of the match (#220), and the favoured / less / tutorial categories are stored but not used by the generator yet (part 2).
- "Fuse" reads the same counter as the old "promote" line; the in-game word is unchanged.
- The Japanese and Korean texts are machine-written; no review is asked.

— Claude (orca)
