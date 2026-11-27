The third mini release on 0.3.4, released as **0.3.4-4**. It brings:
- **Challenges** (#192): three challenges at a time in the lobby, made and checked in this browser, paying 100 to 400 points into your LV;
- **Matchmaking is the original game unless a player allows mods**: Find teammates asks "vanilla only" or "modded", a home-screen preference decides which rooms you meet, and Grand Alliances open private (#222);
- Mod Z for Kal'tsit Esperanta, Mod W for Viviana and Rosa, Mod V for Viviana;
- the auto-award lobby rule also covers Low Efficiency; a lobby rules button that says what is in it;
- the AI profiles window shows each AI's Risk-tag win rate;
- the server removes silent players while it is closed for maintenance;
- Yuri's changes of 2026-11-16 to 11-27 (two syncs), and rlbot / bench tooling.

Base: `main`. Branch `mini/0.3.4-4` (26 squash-merged PRs, the last being #228: the version bump to 0.3.4-4 and the folded Fish Edition changelog; listed in `git log --first-parent main..mini/0.3.4-4`). It is squash-merged, and the squash commit's message is this description's changelog, so the changes stay readable in `main`'s history.

## Changelog

### Challenges
- New: **Challenges** (#192). The Challenges plate in the lobby offers three challenges at a time (for example "win a match with at least 300 stacks of an Alliance"); finishing one earns Stronghold Certification. They are made and checked in this browser only, nothing is sent to the server and nothing expires; freeze one, reroll, ask for easier or harder, and switch them off or reset them in Settings (#202, #206, #208, #209, #211, #212).
- A challenge pays 100 to 400 points (about a won match's worth) (#217).
- A condition "field one of these custom operators": any one of three on your final board is enough (#213, #215).

### Lobby rules and matchmaking
- **Matchmaking is the original game unless a player allows mods.** Find teammates asks whether the lobby is *vanilla only* (the lobby rules are cleared and locked) or *modded* (the rules stay editable, and only players who allow mods meet it). The home screen has a *Preference: Vanilla only / Allow mods* button (off by default) that decides which rooms the solo queue and the room browser offer you. A room the solo queue forms is vanilla. **Grand Alliances open private** (a password, 4 random letters unless you type one); making one public asks the same question (#222, #223).
- The lobby rules button reads "Edit lobby rules (SPA-CC tags, cheats, Mod Z, and more)" for the host and "View lobby rules" for everyone else, and shimmers until the dialog has been opened once (#139, #200).
- "Auto-award free Risk tags" also covers Objective: Low Efficiency: awarded when no Operator ever left the field in a match, only in rooms without bots or autoplay (#125, #195).

### Operators (Custom Lobby Modifications)
- New **Mod Z for Kal'tsit Esperanta**: 50% less Physical and Arts damage taken; joins the Foresight Alliance (keeping her Assist Operator identity); when obtained as an Elite, merged or promoted she also joins the 3 active Alliances with the most Stacks that she isn't in; she and the Operators that share an Alliance with her start the battle with +10 SP (#196).
- New **Mod W for Viviana and Rosa** (#198) and **Mod V for Viviana** (#199, stacked on #198): see the PRs for the full effects (Viviana W's Corrosion and Illuminated stacks, Rosa W's extra targets, Viviana V's Glimmering Touch explosion and combos with Mlynar, Nearl and Degenbrecher).

### Bots
- The AI profiles window has a "Risk-tag win rate" line: the average Ultimate win rate of each AI with fixed combinations of Risk tags, and how many combinations it is measured on (#124, #216).

### Server
- While the server is closed for maintenance, a player who does nothing for 120 seconds on a choice screen is removed from the match, and a match where everyone has been silent for 150 seconds is ended, so one forgotten match cannot hold up the restart. Nothing changes while the server is open (#193, #201).
- Match results gain two optional fields (only when it applies): `bossSeconds` (length of the Final Assault fight, #212) and `faUnitStats` (damage per operator in the Final Assault / Hidden Core, #219); records keep each active Alliance's exact Stacks and member count (#225).

### Sync and tools
- Synced Yuri's `dev-0.2` of 2026-11-25 (#203) and 2026-11-27 (#224): official framing on still card art, optional Live2D card art preload, Corrosion working on bosses, prisoner and fortress operator animation fixes, two new CN outfits, a cross-server match keeps your DIY squad and settings, a push/pull always slides the enemy (see `FORK-CHANGELOG.md`).
- `replay-record --bot --native` hands the seat over as a native bot (#204, #205); `botbench --records` saves every bench match as a replayable record (#207); bench scenario tests (#194); `tools/rlbot-goals.mjs` reads #197's goals from a run (#226).

Closes #139
Closes #193
Closes #204

## Known issues
- **Challenges are a first version** (issue #220, Fish's playtest): the condition list is the original one and a rewrite is planned (favoured / less favoured / tutorial conditions, "at any point" Alliance stacks); Alliance stack conditions still count the **end** of the match. There is no challenges button in the lobby's room screen or in a match, and no completion pop-up yet. Challenge texts read about 55% clear in blind reads. Issue #192 stays open.
- **Grand Alliances open private**, so friends joining one by its code also need its password until the host makes it public. A modded room never merges into a vanilla one (two separate matchmaking pools), and the challenge generator does not know the preference, so a vanilla-only player may be offered a condition that needs mods.
- Mod Z / W / V are not playtested at scale. Kal'tsit Esperanta's Mod Z is new.
- Records only replay on the version that made them, and the version label does not change between commits of a cycle (issue #218).
- #124 (AI strength) and #125 (auto-award) stay open for later levels.
- 15 test files that need the SES sandbox, an IPv6 bind or a case-sensitive file system fail in some containers (they pass in CI).

— Claude (orca)
