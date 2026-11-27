# Fish Edition into dev-0.2: everything on Fish's main (0.3.4-4)

For Yuri's repo: base `dev-0.2`, branch `yuri/fish-edition` on evenifyouforget/Stronghold-Protocol-EN. Fish opens it. Offered, not expected: you asked for every Fish Edition feature, and this is all of them in one PR, so you can take it whole, take it apart, or say no (more on that below).

One merge commit with two parents: your `dev-0.2` at `e78cca64b` (2026-11-28) and our `main` at `51d2d2496` (release 0.3.4-4). The tree is exactly our `main` plus your five commits since the last sync (`5f36430d3`, the card framing of the two new outfits and the framing check in the player package), so nothing of yours is lost. The three files both sides touched (`docs/ASSETS.md`, `docs/design/client.md`, `tools/fetch-assets.mjs`) merged with no conflict. Because it keeps both parents, a later `git merge` of our `main` into `dev-0.2` is a plain merge. It is meant to be squash-merged or merged as you prefer; the changelog below is written to be the commit message.

Size: 445 files, +42.5k −16.4k lines. About half is test data (`test/golden/*` and `ci-shards.json`, regenerated because the rosters and matches differ) and `fish-edition/` (42 notes files).

## What comes with it

**Gameplay content, all behind lobby rules (off unless the host turns it on)**
- Custom Lobby Modifications: a rules dialog the host sets before the match (shown on the result screen as WITH CHEATS where it is a cheat). The rules are remembered per browser. Cheats: Alliance Stack limit 9999, No boss hit limit, Transmitter+, Damazti Isomorph+ and ++, Mod Z / W / V for custom operators (Typhon, Rosa, Eunectes, Phantom, Shining, Siege, Weedy, Zuo Le, Saileach, Viviana, Kal'tsit Esperanta), SPA-CC.
- **SPA-CC**: Risk tags the lobby rules can turn on (Strategy, Environment, Famiglia, Patriot, Delegation, Vengeance, and more), with the November 2026 balance update marked "α".
- **Auto-award free Risk tags** (a lobby rule, not a cheat): tags the room didn't take are added at the end when the match shows they changed nothing.

**Matchmaking** (the part you care about most; `docs/design/matchmaking.md` §90)
- **Matchmaking is the original game unless a player allows mods.** Find teammates asks "vanilla only" (the lobby rules are cleared and locked) or "modded"; a Preference button on the home screen (Vanilla only by default) decides which rooms the solo queue and the room browser offer; rooms of the two kinds never merge; a modded room is not shared with other servers; a room the solo queue forms is vanilla.
- **Grand Alliances open private** (a password); making one public is a separate press that asks the same question. This is a change to your default.
- Search by room merge with pools by version, difficulty and size; solo queue; cross-region matching (yours, in the same files); a closing-for-maintenance rule that removes players who are silent for 120 s on a choice screen.

**Bots**
- AI profiles: legacy, Evobot, `fish-patriot`, a profile window with strength scores and a Risk-tag win rate, tactic profiles; an AI seat's ⓘ opens it. Bench tooling: `botbench` (scenarios, `--records`), `replay-record` (`--bot --native`), `rlbot-goals`.

**Client and server, visible by default**
- **Challenges** (#192): three challenges at a time in the lobby, made and checked in this browser only; points go into the LV. Switch them off in Settings.
- Shared deck button in the shop; "View Fields" in Improv; the rules button glows once; the AI profile list in rooms; the bot selector shows strength scores; clearer player texts from blind reads (Swift, Booster Packs, Transmitter+, Isomorph, Alliance bans and more).
- Records: opt-in (`SP_RECORDS`), now carrying each seat's operator setup, the exact Stacks per Alliance and per-operator Final Assault damage; "Name in match records" (off by default).
- Release zips carry the server's version information.

**Repo, process and notes**
- `fish-edition/` (42 notes files: roadmap, TODO, the SPA-CC working spec, Mod Z designs, bot research, the standard loop, PR descriptions) and the `changes-fish/` fragment folder (`npm run changelog:fish`).
- CI: **our two-tier CI** (the quick tier on `mini/*`, the full tier into `main`, 4 shards on Ubuntu and Windows, a Node 24 guard lane and the golden check). It replaces your CI files (`.github/workflows/ci.yml`, `golden-refresh.yml`, `tools/ci.mjs`, `ci-shards.json`, `docs/CI.md`); we did not take your Node 24 switch or the JUnit upload in the earlier syncs.
- `CLAUDE.md` / `AGENTS.md` rules for the AI agents we work with.

## What to look at first

If you take it in parts, these are the pieces that change your defaults or your tooling:

1. **Grand Alliances open private** and the vanilla / modded choice (`server/lobby.js`, `ui/modsPref.js`, `shared/protocol.js`).
2. **CI**: ours replaces yours (the list above). Easy to drop from this PR.
3. **Challenges**: on by default in the lobby; a client-only feature.
4. **`fish-edition/` and the AI-agent files**: notes for the people working on this fork; not needed by the game. Easy to drop.
5. The goldens: any rule or roster change moves them; if you drop a feature, `npm run golden:update`.

## Tests

`main` passes its full CI (4 shards on Ubuntu and Windows, the Node 24 guard lane, golden). This branch adds only your five commits on top; the tests that touch them and the version, changelog and i18n tests pass here (94). CI on this PR is the full check.

## Changelog

Fish Edition's own changelog is in `CHANGELOG.md` / `CHANGELOG.en.md` ("### Fish Edition", 0.3.4-1 to 0.3.4-4); yours stays in `FORK-CHANGELOG.md`, and its 2026-11-27 fragment is still unfolded.

## Known issues

- Mod Z / W / V are not playtested at scale. Challenges are a first version (a rewrite of the condition list is planned).
- A modded room never merges into a vanilla one (two separate pools).
- Friends joining a Grand Alliance by its code also need its password until the host makes it public.
- Records only replay on the version that made them (our issue #218).
- The Alliance stack conditions of Challenges count the end of the match.

— Claude (orca)
