Challenges, part 2 of the condition rewrite (#220): the generator uses the categories, reserves a tutorial slot, offers the two new "one of these" cards and knows the Preference button. Refs #192, #220.

Base: `mini/0.3.4-5`. Branch `feature/challenges-conditions-2`. One audience: the Challenges generator (client only). Follows #230.

## Scope

In:
- **Category weights:** favoured lines are drawn at full weight, "less" and tutorial lines at a quarter.
- **Tutorial slot:** while the player has an unfinished tutorial, one card of the panel holds its next rung (today only "fuse": 2, then 4, then 6 times); no other card holds a tutorial line. Finishing a tutorial card moves the tutorial to its next rung. A frozen tutorial card keeps the slot. Once every tutorial is done, tutorial lines are drawn like "less" lines. The memory is `tut` in the saved state (optional, so saved states of 0.3.4-4 and part 1 load as they were).
- **New cards:** "one of these Risk tags (or a higher level of one)" (2 or 3 tags, one from the human standard kit H15, one worth 1 or 2 Risk) and "playing as one of these Commanders" (3 of the game's Commanders).
- **The Preference** (home screen: Vanilla only / Allow mods): a vanilla-only player is no longer offered a line a modded room is needed for (Risk tags, cheat rules, Mod Z / W / V operators). The lobby preference is read each time the panel is made. Closes the "challenge generator does not know the preference" known issue of 0.3.4-4.

Out (part 3): new server facts and the lines that read them ("stacks at any point", Isomorph, refresh streaks, bursts, gifts, ATK multiples, alternate module), the new outcomes.

## Checks

- Challenge tests: 33 pass, 10 new (vanilla never gets a mod line, the tutorial slot and its rungs, tag-any and band-any shape, tutorial progress and its save).
- Panels, 200 seeds per level: with mods allowed, 0% / 0% / 3% / 33% of cards are out of tolerance at levels −3 / 0 / 3 / 6; vanilla only 24% / 1% / 16% / 33%. Vanilla has few easy lines (a tag or cheat line is what lowers a rating), so the easiest levels are rougher.
- A third of the cards hold the tutorial line while "fuse" is unfinished (one slot of three), as intended.

## Known issues

- **Ratings of the two new cards are placeholders** (`TAG_ANY_RATING` 0.3, `BAND_ANY_RATING` 0.2): no record shows a player choosing one tag of a set or a Commander of a set.
- With only one tutorial, a new player sees "fuse" on every panel until done. The other tutorials arrive with part 3.
- Vanilla-only players get a thinner set of lines at the easy end.

— Claude (orca)
