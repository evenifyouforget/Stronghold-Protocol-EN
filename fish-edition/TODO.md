# TODO

Open work only. Read "Now" first; everything below it is detail, ordered by how soon it matters. Each fact has one home, and this file only points to it:

| What                                       | Where it lives                                                                              |
| ------------------------------------------ | ------------------------------------------------------------------------------------------- |
| Done work                                  | git history, merged PRs, CHANGELOG (not this file)                                          |
| An issue's discussion and findings         | the GitHub issue                                                                            |
| Bot research and answers about the bots    | `ai-players/` (index: `ai-players/README.md`)                                               |
| SPA-CC tags, numbers and status            | `spacc/working-spec.md`; design decisions in ROADMAP.md "SPA-CC"                            |
| The 2026-11 balance draft and its evidence | `untracked/spacc-balance-update.md` (Fish's draft), `untracked/balance-2026-11/findings.md` |
| End of service                             | `untracked/eos-notes.md` (the decision, the freeze table, the banner text)                  |
| Mod Z designs                              | `operator-mod-z/` (`v2-status.md` is the one-page status)                                   |
| Challenges (#192)                          | `untracked/challenge-system-draft.md`                                                       |
| Ideas and designs not built                | ROADMAP.md                                                                                  |
| Branch rules / session order               | BRANCHES.md / STANDARD_LOOP.md                                                              |
| Fish's scenarios                           | MISC_USER_QUESTIONS.md                                                                      |

## Now (2026-12-01)

Release 0.3.4-3 is on `main` (#191). **Release 0.3.4-4** (`mini/0.3.4-4`, milestone due **2026-12-14**) is being built; 0.3.4-5 is due 12-31 (nothing planned).
**Feature freeze** (`untracked/eos-notes.md`): only syncs, bug fixes and minor PRs, plus the final SPA-CC balance update, the DYYBot line, and the Challenges exception (Fish, 2026-11-26).
No more sganggs syncs; Yuri → main only. Scope is the GitHub milestone, re-cut each loop (STANDARD_LOOP step 2). What has merged into the mini: `git log origin/mini/0.3.4-4`.

**Fish's playtest of the mini (2026-11-27): issue #220**, items A to E (lobby and in-match challenges button, completion pop-up with a mock editor, texts, first panel). One decision waits on Fish there (Alliance stacks: peak or at the end). Build these before the mini → main PR.

**Challenge conditions rewritten by Fish (2026-11-27, `untracked/challenge-conditions-draft.md` "Rewritten list"):** build plan in four PRs on #220 (generator and texts; server facts; Muelsyse teaching quests; lobby / in-match / end-details screens and the pop-up: Fish's chosen pop-up look is in `untracked/challenge-popup-settings.md`). Excluded lines are removed from the catalog.

**#242 (advanced item descriptions toggle) is merged into Yuri's `mini/0.3.4-5` (https://github.com/YuriRestia/Stronghold-Protocol-EN-translation/pull/38, 2026-12-02), so rlbot (#197) is next again (Fish, 2026-12-03).** Still open: Fish's read in the game (final check of the wording) and a native read of ja/ko/zh-TW (written by Claude). The texts for the read are in `untracked/242-texts.md`.

**Open PRs (into `mini/0.3.4-4`)**

- **#223** Matchmaking: vanilla or modded lobbies; Grand Alliances open private (issue #222). Quick CI failed on 2 tests that assumed a public Grand Alliance at creation (fixed and pushed 2026-11-28; re-run pending). Needs Fish's review: it is the answer to Yuri's matchmaking concern. Notes: friends joining a Grand Alliance by code now need its password until it is public; no modded-into-vanilla merging; the challenge generator doesn't know the preference.
- **#219** rlbot I2: per-operator Final Assault damage. Quick CI failed on the anonymous-records test (the new units carried the operator's `name`, DIY names are player text); fixed 2026-11-28 in c6af3ea33 (name dropped, `defId` kept), CI re-running. #215, #216 and #217 are merged.
- **#224** Sync Yuri's `dev-0.2` (2026-11-27, `5f36430d3`) into the mini: 10 commits after the last sync (two new CN outfits, cross-region match keeps your settings, push-slide fix). Text files merged cleanly; the two one-line data JSONs merged by key with hash and stats recomputed. Full `npm test` here: the same 15 environment-bound files fail as on the mini. Merges cleanly with #223 either way round.

**Waiting on Fish**
0. **Mini 0.3.4-4 is on `main` (#227, 2026-11-28); the current mini is `mini/0.3.4-5` (milestones: Release 0.3.4-5, due 12-13, for fixes and QA; Release 0.3.4-6, due 12-31, for rlbot and the challenge system; one mini branch until a release is cut, Fish 2026-12-01).** In it: challenge conditions parts 1 and 2 (#230, #233), rlbot I1 (#232), I6 `tools/elov3.mjs` (#234); open: shark's I5 fix #235 and the Yuri sync #236 (Yuri's `b2e9ac8df`, 2026-11-29). **Yuri's repo:** Fish opened #24 (Improv View Fields) and #25 (everything on Fish's main, from `yuri/fish-edition`); both open, no comments; #25 still merges cleanly with Yuri's two newer commits. Next: challenge conditions part 3 (new server facts: stacks at any point, Isomorph counts, refresh streaks, bursts, gifts, ATK multiples, alternate module; the retire of the end-of-match Alliance lines), rlbot I8 (compute schedule on #197 by Dec 5), I7 and I10 once a bot exists, then the ML literature notes. Fish still closes #125 by hand and cuts the `v0.3.4-4` tag.

1. **#220's decision** (Alliance stacks: peak or at the end), then the mini → main PR (changelog, `Closes` lines, known issues incl. "Corrosion on bosses" until `main` gets Yuri's fix).
2. **The `v0.3.4-3` tag** (R2 below). `SP_RECORDS=on` is handled (a friend runs it). Replay divergence between versions is issue #218, with Fish's band-aid (save more state per round); shark may already have flagged it.
3. **Closing**: #125 (nothing left to build; FISH closes), #204 (fixed by #205; closes with the mini → main PR). #128 stays open: no PR gives bots custom operators yet; it is §11 I1 (commented 2026-11-27).
4. **The next bot direction:** decided (Fish, 2026-11-27): whatever rlbot (#197) needs, so §11 comes first and the other bot boxes wait.
5. **Housekeeping** (no hurry): delete the old `mini-…` scope labels; prune stale `wip/*`, `yuri/*`, `wip/loop-notes-*` branches (`wip/sync-yuri-0.2.6` is the one known stale one); drop `stash@{0}` ("wip/3: remove-before-merge/ edits …") after a look; worktrees in `/workspaces/…/worktrees/` older than 2 weeks.
6. **Asks that need no hurry**: reshare human match records (the human-game studies wait on them); whether `untracked/bot-findings-post.md` is posted elsewhere or dropped; whether the lobby-rules / SPA-CC dormant-code question to Yuri (2026-10-16) is still wanted with EoS coming; merge commits allowed for release PRs (squash-only means a release branch can't be kept current with `main`; until then a release gets its own branch, as #191).

**ORCA can do next (no decision needed)**

- **Match records on Yuri's server (Fish, 2026-12-02; GitHub #222): `SP_RECORDS=off` until the disk cap exists, then on.** Two issues, both not started, no milestone yet:
  - **#248 disk usage hard cap** on the records folder (server owner setting, default about 100 MB; oldest records deleted when new ones or a lowered limit exceed it; only while the server runs, no background cleanup; `du` of the logs folder never above the limit, bar a tiny epsilon). Touches `server/records` writing (`SP_RECORDS`) and a setting in `.github/README.md`; needs `Server cost:` numbers in its fragment. **Merged: https://github.com/YuriRestia/Stronghold-Protocol-EN-translation/pull/37.**
  - **#249 admin dashboard in the UI** to download records without ssh: hidden from normal users, real auth for several admins (Fish and Yuri both), download options (all time / this week with sizes), a safe "delete the copies I just downloaded" button, every privileged request checks auth. Security first; needs a design (Fish: "exact design will probably need tweaking"). Depends on #248 for what is stored, not the other way round. **Draft: https://github.com/YuriRestia/Stronghold-Protocol-EN-translation/pull/39 (base moved to `mini/0.3.4-5`, mergeable); milestone Release 0.3.4-5.**
- **#242 (Fish, 2026-12-01): a Settings toggle for advanced item descriptions: done, https://github.com/YuriRestia/Stronghold-Protocol-EN-translation/pull/38 (merged into Yuri's `mini/0.3.4-5`).** Milestone Release 0.3.4-6 on the issue; the fix is on the -5 mini, so move the milestone when the release is cut. Open until it ships.

- Refresh #121 from the records (§6 step 2); the Weedy W Water Cannon cooldown test (§10); apply labels to 0.3.4-3 items (§10).
- Player-text fixes (§8), then re-reads; ahead of the mini → main PR.
- Boss-board placement, step 3 (more rows) (§4).
- rlbot infrastructure by **Dec 5** (§11): done I1 (#232), I2 (#219), I5 (#225, #226, fix #235; shark), I6 (#234); left I7 (register `rlbot`: waits for a bot), I8 (compute schedule), I10 (determinism and time check: waits for a bot).
- Farming at lowest priority: `untracked/rlbot-2026-11/farm.sh` (stop with `touch farm/stop`).

**SHARK / Fish's PC (compute; work board #161, "Good to hand over" 2)**: the other bots' SPA-CC grinder numbers, three pairs: (legacy, evobot), (fish-tier6, ioleta), (adaptive, ioleta-adaptive). Details: §6 step 5c.

**Dates:** Dec 1 evobot frozen; Dec 5 rlbot infrastructure on `main`; about Dec 7 mid-cycle re-scope; Dec 14 Release 0.3.4-4; Dec 19 last new technique; Dec 26 end of training; Dec 31 rlbot release (0.3.4-5).

**rlbot (2026-12-03):** H1 and K3 are done and written up (Yuri PR 42, doc 13): no hold-funds tactic is needed (the budget floor), and the allocation space around evobot is flat. Next: which operators to buy (K1/K2 line), I7 (register `rlbot`), I10 (determinism and timing), the elov3 reference run (#239, shark), the Dec 12 gate.

**Bug reports waiting (2026-12-03):** #247 (Fear stays on defeated enemies): fix open, https://github.com/YuriRestia/Stronghold-Protocol-EN-translation/pull/41, not reproduced in a fight. #246 (rule texts in Chinese): not reproducible on `main` or the mini (the screenshot's wording is an older build); asked which server.

## Release 0.3.4-4: open items

Milestone today: #124, #125, #192, #193, #139, #204 (the last three are fixed and close with the mini → main PR). Not in 0.3.4-4: #135 / #137 (DYYBot drafts), #128, #29, #115, the ML lines (work board #161).
Section numbers are kept from the plan (§1 Kal'tsit Z, §2 Typhon W and §3 Viviana Z are done or decided and gone; their records are `operator-mod-z/`). The steps in each section are listed from the last to the first.

### Challenges (#192): what is left

P1 to P6 are merged (#202, #206, #208, #209, #211, #212, #217; any-custom #213 / #214; #215 open). The design: `untracked/challenge-system-draft.md`. Left:

- [ ] Fish's browser check (see "Waiting on Fish").
- [ ] The boss-time conditions stay unoffered until there are matches with a boss fight to rate them (needs new records).
- [ ] Blind reads of the info page and the texts of P5 / P6, if anything changed since the 2026-11-26 read (`PLAYER_TEXT.md`).

### Shared prerequisites

- **R1. Bench tools on `main`.** `botbench --scenario` and `tools/scenario.mjs` (gifts of operators, items or funds at a round's prep)
  and the `diy-picks` tactic (bots equip custom operators and Mod Z / W picks) exist only on the unmerged drafts #135 / #137
  (`feature/bot-plan-tactics`). Typhon W's bench, Kal'tsit's bench and the placement win-rate check all need them.
  - [ ] ORCA: merge `main` into `feature/bot-plan-tactics`, check it still runs on 0.3.4-3 (Mod Z v2 changed `modZ.js`).
- **R2. Records only replay on the version that made them.** Measured 2026-11-24: of the 32 human records whose Kjerag reached its top tier
  (59 of 271 had Kjerag active), **0 replay on 0.3.4-3**: they diverge between round 0 and round 6 (25 are from 0.3.3, 7 from 0.3.1;
  `tools/replay-record.mjs` says so itself: "a record replays exactly only on the app version that made it"). So "resume a human game
  with a change" works only on records made by the same version.
  - [ ] Records come only from our own servers (Fish, 2026-11-24: that is enough). FISH confirms the server runs with `SP_RECORDS=on` (files go to `logs/records/`);
        records of games on 0.3.4-3 replay exactly while its tag exists, and are the only way to resume _human_ games with a new module.
  - [ ] FISH or ORCA: tag `v0.3.4-3` on `main` (none exists yet: the tags are v0.3.3, v0.4.0 …; the packager's docs links also expect `v<version>`).
  - [ ] ORCA: add `tools/replay-at.mjs FILE`, which finds the record's `app` version, checks out its tag `v<version>` in a scratch worktree and runs `replay-record`
        there (needs the tag above). Without the tag, old records are dead for replays.
  - [ ] For old human games a **state import** is the alternative: build a match at round N from the record's per-round snapshot (units, items,
        layers, funds, level, band) through the gifts mechanism of R1. Approximate (shop and pool differ) but board-faithful. ORCA, medium.
- **R3. Compute.** ORCA has 10 cores (about 20 s per Ultimate match; a 3 h CPU job is about 20 min wall). Jobs over 3 h wall go to SHARK / Fish's PC
  (`compute` label, one command and one zip back).
- **R4. Seeds.** Every study starts at a random seed and records it (`ai-players/README.md` "Seeds"); 5001–5300 are the evolution race's holdout.

### 4. Boss-board placement rule (planned; DYYBot line, allowed under the freeze)

**Goal:** the bots' Final Assault layout reaches at least 90 % of the human layout's damage at the median (today 63 %), with no board where a human layout kills
the boss pool in 120 s and the bot's doesn't (today 5 of 51); and then, in paired bot matches that reach the Final Assault, a better win rate, or the finding that it
doesn't matter. Browser-safe, deterministic and cheap (bots are moving to the browser).

**Requirements (last to first):**

- [ ] 9. Written up in `ai-players/04` and `09`; the candidate generator documented.
- [ ] 8. The win-rate check: about 400 paired seeds (to see +5 points), solo Ultimate, legacy vs legacy with the placement candidate, 800 matches, about 4.5 CPU h
     (ORCA, about 30 min wall; R3). Needs R1 only if it rides on a tactic profile.
- [ ] 7. Shipped as a Final Assault candidate that the rehearsal can still reject (`bossCandidateOpts`, `faDamageLineups` in `server/match/bot.js`): a few extra
     rehearsals, a budget set and tested; behind a profile flag first.
- [ ] 6. The rule passes held-out evaluation: fit on bot boards (452 boss boards without tokens in shark's records, `shark-return-2026-11-19/bot-records/`),
     test on the 53 human boards and on held-out bot boards, by whole board; success = damage vs the search's best (1.33x human) and the kill count above.
- [ ] 5. A layout generator with a few parameters (cluster centre, spread, tile order for the dealers, facing rule), or a cheap score from the facts in 4,
     searched with the real fight as the final judge.
- [ ] 4. Per-unit effects mined from the logged rows (`untracked/boss-board-2026-11/out-1/rows/*.jsonl`, 63,398 fights with parent and move): the gain of a
     move by the unit's range shape, its tile's route coverage, its column and facing. (The facing shares in the best layouts are noise from accepted ties.)
- [ ] 3. More rows: search from the bot's own layouts on the 452 bot boards (452 x 400 fights, about 10 CPU h, about 1 h wall). Every fight logged (the rule of 2026-11-19).
- [x] 2. Reproduce the ceiling test on 0.3.4-3 code (the rows came from sp-170 at 81dda9e7f): same boards, same seeds, one rerun. Run finished 2026-11-25 (`out-2/DONE`); the comparison with run 1 is not read yet.
- [ ] 1. Nothing to wait for; ORCA starts at 2.

**Risks:** the placement gain may not move wins (winning human boards kill the pool in 7–45 s); step 8 is how we find out before building 7.

### 5. #125 auto-award

Phases 1 to 3 and Low Efficiency are merged (#170, #173, #179, #195); the cards look was called ok by Fish. Nothing is left to build.

- [ ] FISH closes #125.

### 6. #124 level 3: the grinder in the AI profile score

**Goal:** the AI profiles popup shows how each profile does on the SPA-CC grinder sets, so two bots with the same Ultimate win rate can be told apart.
**Decided (Fish, 2026-11-18 / 19, `spacc/grinder-definition.md`):** 100 weight per set; separate solo and co-op lists, split 50/50. Solo: H5, H10, F9, C3 (scored) and H15, H18, S5, S6 (headroom). Co-op: H5, H10, C3, S6 (shared) and CB2, H10B, CO10, CO15.

- [ ] 6. The new results are posted on #124 and filed in `grinder-definition.md`.
- [ ] 5. **The runs** (compute; SHARK / Fish's PC; one command, one zip back; claimed on work board #161): the five profiles without numbers (level curve shares legacy's, so: fish-tier6, ioleta, adaptive, ioleta-adaptive), plus legacy and evobot on the co-op list and the headroom sets. Three pairs: (legacy, evobot), (fish-tier6, ioleta), (adaptive, ioleta-adaptive).
     Command: `node tools/bench-share.mjs run --a <bot> --b <bot> --config <solo:ABYSS | coop4:ABYSS> --seeds 200 --rules "<the set>"` (strings in `grinder-definition.md` "Running a set").
     Cost (measured 2026-11-27): a solo match is about 20 CPU-seconds, a co-op one about 55; one pair on all 16 sets at 200 seeds is about 18 CPU h (solo) + 49 CPU h (co-op). Done so far: legacy and evobot on H5, H10, F9, C3, 1,000 seeds each (#124, 2026-11-18).
- [x] 7. The display: **#216** (merged). Each later block of numbers is data in `shared/botProfiles.js` `BOT_INFO.spacc`.
- [ ] 2. Refresh #121 from the records (ORCA, small).

### 8. Player-text leftovers (label `en-text-readability`)

**Goal:** the blind-read confidence on the rules dialog, the AI profiles popup, the Mod Z list and the Cheats tab reaches 75 % (now 55 to 70 %). Process: `PLAYER_TEXT.md`.

- [ ] Fixes still open: **Transmitter+** (10 to 20 % read: split into short steps, name "the original"); **Damazti Isomorph + / ++** (about 10 %: the base item is never explained, nor what + and ++ add); the α mark and how tag levels stack; the Risk digit glued to tile names (a ui-only layout fix); the "why not" panel ("Objective:" next to "Risk tags", "a Doctor's" in solo, the brackets around "[Swift]", what the panel means for the score); Mod Z: Phantom's Raid line, Typhon Z's split, Siege's DP limit against its drain, Viviana's diamond, Hellagur's Tenacity / Sanctuary; the AI popup's "Stacks", "leader damage", "Default Current" (2026-11-27 reads).
- [ ] Rerun with an expanded glossary that includes the tooltip texts real players see (Transmitter, Isomorph), so we don't rewrite what the tooltips already explain.
- [ ] Check each fix against Fish's design text first (`operator-mod-z/<op>.md`) before asking Fish (rule of 2026-11-19); fresh reads after each fix, logged in `PLAYER_TEXT.md`; the PR descriptions carry before / after.

### 9. Evobot as the default room bot (later)

Fish said go (2026-11-24, "sure"); the condition is a fresh paired run on 0.3.4-3 or later showing evobot at least as good as legacy.

- [ ] 6. Ship: `ROOM_BOTS` order (`DEFAULT_ROOM_BOT` is the first), `test/lobby-bot-profiles.test.js` (asserts `'legacy'` today), the popup's "Default" tag, changelog, goldens regenerated if any golden uses the default bot (`test/golden/`); old records and replays: seats without a `bot` field mean legacy, so records must store the bot id or the default must be fixed at record time (`server/match/records.js`, `replay-record`).
- [ ] 5. A fresh paired run (evobot vs legacy, solo and team of 4, 380+ seeds each): ORCA. The 500-match farm (2026-11-26) is solo only; its paired check against 0.3.4-3 matched, so the game did not get harder.

### 10. Small items

- [ ] Weedy W's Water Cannon cooldown has no test: build a battle with her cannon token, make it leave (`death`), cast, check `fishCannonWait.at` is pulled to 1 s (ORCA, small).
- [ ] #180 playtests of Mod Z v2: FISH and testers; what to look at, per module, is in `operator-mod-z/v2-status.md`; label `needs-playtest` sparingly (R2: ask for records).
- [ ] The labels of 0.3.4-3 items (`alliance-effects`, `balance`, `mod-z`, `records-replay`, `needs-playtest`, `bumps-version`, `changelog`) are not applied yet: apply to open items and to everything since Nov 1 (ORCA, one pass; borderline cases listed for Fish).

### 11. rlbot: what its goals need that does not exist yet (planned; issue #197; audited 2026-11-25)

**Goal:** no goal of #197 is blocked by missing infrastructure. The only unknown left is whether the bot plays well enough to hit the numbers. Training runs Dec 1 to Dec 26, so the
infrastructure below has to be on `main` (or on the branch the experiments run from) by about **Dec 5**, the rest of the milestone's techniques by Dec 19.

**The audit** (every goal: what it needs, what exists, where the missing part is planned). Checked in the code on 0.3.4-4 (`mini/0.3.4-4`), not from memory.

| Goal of #197                                                                                                                 | What it needs                                                                                                                                                       | Today                                                                                                                                                                                                                         | Item                           |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| Ultimate solo 52 %, 4-clone 88 %                                                                                             | paired benches with ±SD; compute                                                                                                                                    | `botbench`, `--compare`, `bench-share`: exist                                                                                                                                                                                 | I8 (compute), techniques T1–T6 |
| elov3 300 of 1,000                                                                                                           | a runner for the 16 sets and the total; a bot that plays Risk-tag rules                                                                                             | `bench-share --rules` per set exists; the total and the popup are #124 level 3; bots already play the sets (evobot: 0 on every harder one)                                                                                    | I6, §6                         |
| Isomorph 3, Yan 9 members, 999 Stacks, Funds 60 / 400, Transmitter 10, +18, H15, 4-clone no loss, Alliance Stacks (17 goals) | the bot able to do each (morph items, 信标 and Alliance picks: all exist in `bot.js`); a tracker that reads each number from a run; gifted starts for the rare ones | the pieces exist; the tracker is untracked scripts; `--scenario` (#194) gifts                                                                                                                                                 | I4, I5, T1, T2                 |
| **Custom-operator damage**                                                                                                   | bots fielding custom operators in real matches; the damage of each operator recorded; a definition of the goal                                                      | **none of the three exists**: `PlayerState.setDiy` refuses bots, the lobby gives bot seats no picks (`server/match/player/diy.js`, `server/lobby.js`), battle results hold damage per player only (`server/match/results.js`) | I1, I2, I3                     |
| "Log every game" (rule)                                                                                                      | `botbench` saving every game as a replayable record                                                                                                                 | not in `botbench`; shark's `make-bot-records.mjs` (untracked) does it                                                                                                                                                         | I4                             |
| Shipped as a profile in the AI popup                                                                                         | a registered profile with its info and score                                                                                                                        | `shared/botProfiles.js` `BOT_INFO`; the level-3 line is §6                                                                                                                                                                    | I7                             |
| Decision-point model (technique)                                                                                             | a model the browser can run, deterministic                                                                                                                          | nothing                                                                                                                                                                                                                       | I9 (only if chosen by Dec 19)  |
| Browser-safe, deterministic, cheap (rule)                                                                                    | a determinism test and a time budget                                                                                                                                | `tools/test-repro.mjs`, `botbench --jobs 1` timings exist; the budget is not set                                                                                                                                              | I10                            |

**Requirements (last to first; ORCA unless said):**

- [ ] I10. A test that the rlbot profile plays the same moves for the same seed (the way the others are tested), and a time check against the budget. **Budget (Fish, 2026-11-25): about 3x the current one**, kept floating so there is
      some pressure to stay fast. "Current" = evobot's measured prep time, `botbench --jobs 1`, solo Ultimate, 6 matches on 2026-11-25: **prep CPU 5.35 s a match, p50 308 ms, p95 1.76 s a prep** (wall: p50 223 ms,
      p95 1.37 s). So the rlbot budget is about **16 s of prep CPU a match, p50 about 0.9 s, p95 about 5.3 s**. Re-measure evobot on 40 matches at the Dec 1 freeze and write the numbers into
      `ai-players/README.md`; the check is a `botbench --jobs 1` run that reports above them (a script, not CI). Yuri may still move the number for the browser. Dec 3 (Fish): the budget stays; no re-derivation. Test and script are Yuri PR 45.
- [ ] I9. Only if the decision-point model is chosen (Dec 19): the model's weights as a data file and a small deterministic evaluator (integer or fixed-point maths, or `detmath`; no `Math.exp` drift between
      node and browsers), tested by running it in node and in the browser suite (`tools/browser-suite.mjs`).
- [ ] I8. The compute plan: highscores are maxima over many games (farming runs of 1,000 to 5,000 matches), and elov3 is 16 sets x 200 seeds (about 18 CPU h solo, 30 to 50 co-op, §6 step 5): ORCA's 10 cores
      take everything under 3 h wall; the rest goes to SHARK in one command each (R3). Write the schedule into the issue by Dec 5.
- [ ] I7. Register the profile: id `rlbot` (Fish, 2026-11-25: go with `rlbot`; it can be renamed safely later, e.g. `planbot` if it ends up search and goals rather than learning) in `botStrategies` / `botProfiles` (`BOT_INFO`: the score fields, the one-line description, the techniques it uses), selectable in the AI popup like
      evobot; `test/lobby-bot-profiles.test.js`; the SPA-CC line is §6 step 7. Same bot line as evobot (a new profile, evobot stays frozen).
- [ ] I6. `tools/elov3.mjs --bot ID --seeds N`: runs the 16 entries of `spacc/grinder-definition.md` through `bench-share` and prints each set's win rate, the weighted total of 1,000 and ±SD. It is the
      evaluator the training loop calls; §6's popup line uses its formula. (The runs of §6 step 5 are its first use.)
- [ ] I5. `tools/rlbot-goals.mjs RUN.json...`: reads `botbench --json --layers` runs (and records) and prints every number of #197 for the run: the ten highscores, the 17 Alliance Stacks, the two
      win rates, the Funds per round and per game, the Transmitter uses, the Isomorph count, "no loss" in 4-clone. Made from `untracked/rlbot-2026-11/analyse.mjs` and `analyse-human.mjs`, which measured
      the table in the issue. Unit-tested on a small fixture.
- [x] I3. FISH decided (2026-11-25): the custom operator is the **top damage dealer in that player's chart** (the player's operators ranked by damage dealt), in a won game, measured from I2's per-operator damage.
      Fish confirmed (2026-11-25): it is the **final boss** (Final Assault) chart that counts, nothing else.
- [ ] I2. Damage per operator in the battle result: `Battle` adds each damage event to its source unit's `dealt` (credit to the owner for summons), the result lists per player `units: [{ uid, charId, diy, dealt }]`,
      `results.js` keeps it per battle, records and `botbench --json` carry it (a few hundred bytes a battle). Needed to measure the custom-operator goal; also the data a carry-rank check wants.
- [ ] I1. **Bots fielding custom operators in a real match.** Today `setDiy` returns false for a bot and the lobby never gives a bot seat picks, so the goal cannot be reached at all:
  - [ ] 6. Tests: a bot seat with picks owns them, gets their stock (`initDiyStock`), buys and fields them; a room without picks plays as before (legacy and evobot untouched, goldens unchanged);
       the record's seat `setup` carries the picks and `replay-record` reproduces the match.
  - [ ] 5. The lobby gives a bot seat its picks from the bot profile (a profile field `diy`: slot to `{ charId, skillIndex, uniEquipId }`), only for profiles that declare picks (rlbot); legal under
       `checkDiyPicks` and the room's kitted list.
  - [ ] 4. `PlayerState.setDiy` accepts a bot seat when the seat's profile declares picks (the `isBot` guard becomes that test); the bot's shop path sees the DIY stock like a human's (check `bot.js`'s buy and merge
       paths on pieces whose `diyFor` is set).
  - [ ] 3. Port the two tactics `diy-picks` and `field-picks` from `research/modz-bots` (`b286f3de4`) without the rest of #137. They are known to **lose** wins (`ai-players/12`: -8 points for picks, -19 for fielding them in
       place of the weakest Operator); the infrastructure is what rlbot needs, the policy is technique T6 below.
  - [ ] 2. Bench path first: `tools/scenario.mjs` already lifts the guard for the bench (#194), so T6 can start before steps 4 to 6 land.
  - [ ] 1. Nothing blocks it.

**Techniques of #197 and the goals each one has a plan for** (a technique here means: what has to be built, so every goal has a route; the research of each is the ML lines, work board #161):

- [ ] T1. **Goal-conditioned play ("comps as goals")**: extend `plan-commit` / `bondPlan` so the bot can be told a target (an Alliance and a Stack count; Yan with 9 members; Isomorph memberships; a Stack pile
      of 999) and builds toward it; a goal is measured by I5, scenarios (#194 gifts) make the rare ones testable. Serves: Isomorph, Yan 9, 999 Stacks, the 17 Alliance goals, H15, +18. First step: one goal (Yan 9) end to end.
- [ ] T2. **Economy planner**: a power curve against the requirement curve, spending just enough to survive and investing the rest (`ai-players/11` §3.2). Serves: both Funds goals, the Investor, Foresight and Marvel
      Stacks, Transmitter (items), the winrates. First step: a measure of "power needed per round" from `layerTrace`.
- [ ] T3. **Layout**: the boss-board placement chain (item 4 above) and a layout search against the real simulator (`ai-players/04`, `09`), with lookahead by rehearsal (`rehearsal.js`, already in Match). Serves: Final
      Assault damage, the winrates, elov3. First step: item 4's step 3 (more rows); its step 2, the ceiling rerun on 0.3.4-3 code, is done (`untracked/boss-board-2026-11/out-2/`, results not read yet).
- [ ] T4. **Evolution and surrogate**: `tools/evolve.mjs` races (`ai-players/10`, `11` §5), the surrogate's step 3. Tunes T1 to T3's parameters and T6's policy. Serves: all winrates.
- [ ] T5. **Decision-point model**: more decision kinds than shop buy / skip, with richer features (humans were not predictable from round / screen / last level); only worth it if it beats T1 to T4 on the
      surrogate; needs I9. Decided Dec 19.
- [ ] T6. **Custom-operator pick policy**: which operators, skills and modules to pick, and when to field them (needs I1 steps 2 to 4, I2). Serves: the custom-operator damage goal, and every goal where a custom
      pick or a Mod Z / W helps. The first measurement is the 600-seed run of `ai-players/12` redone with the profile's own board planning.

**Second pass (2026-11-25, after writing the items above):** with I1 to I10 on `main` by Dec 5, every goal in the table has a route: the winrates (T1 to T4, I6 and I8), the ten highscores (T1, T2, I5; the custom-operator one needs I1,
I2, I3), the 17 Alliance goals (T1, I5), "log every game" (I4), the profile and its score (I7, §6), the rules (I9, I10). The decisions of I3, I10 and I7 are made (the battle is the final boss). What is left unknown is only whether the bot plays well enough.

### Cycle admin

- [ ] First: cut `mini/0.3.4-4` from `main` (0.3.4-3 is there); note: `mini/*` is protected and squash-only, and a release branch can't be kept up to date with `main` (what happened to #188): either
      merge-commit PRs get allowed for releases, or the release gets its own branch from `main` as #191 did.
- [ ] Every PR: milestone Release 0.3.4-4, topic labels from the new set, `drafted-by-ai`, a changelog fragment (`changes-fish/<PR>-<what>[.en].md`), a blind read for any player text.
- [ ] Mid-cycle (about 12-07): re-scope against what is done (STANDARD_LOOP step 2); move the rest to 0.3.4-5.
- [ ] Last: version bump to 0.3.4-4 as #191 did (package.json, package-lock.json x2, `APP_VERSION`, README badge, both changelog headings, `npm run changelog:fish -- --write` after the
      last fragment; `x.y.z-N` is a release for the tests and the packager since #191); description `pr-descriptions/mini-0.3.4-4.md` from `mini-0.3.4-3.md`; tag `v0.3.4-4` so its records stay replayable (R2).

## End of service

Everything is in `untracked/eos-notes.md`. All wait on Fish (closer to the time, or the final EN text). Open:

- the banner switch and the static EoS page, both with the default message preloaded (Fish: commit them closer to the
  time);
- the translations once Fish's EN text is final;
- the repos' README notice.

## Bugs (allowed under the freeze)

- `docs/PLAYING.md` (upstream's, Chinese) still links sganggs's issues.
- The title screen's Discord button still points to stronghold-en.dev's community.
- Corrosion on bosses: `main` still has the old immunity; Yuri removed it (b4a608c85), in the mini via the 11-25 sync. A known issue for the mini → main PR.

## Mod Z / W

v2 is merged (#187, #196, #198, #199); Typhon W stays as built and Viviana Z as is (Fish, 2026-11-24). A different, physical-team Viviana W is Fish's future idea (ORCA reviews it when the draft exists: `operator-mod-z/viviana.md`). Open:

- [ ] Texts still unclear after the second blind read: see §8.
- [ ] Weedy W's Water Cannon cooldown has no test (§10).
- [ ] #180 (player reviews) waits for playtests of v2 (label `needs-playtest`); what to look at: `operator-mod-z/v2-status.md`.
- [ ] Improve the module UI. Right now it is a tooltip hover (which prevents inspecting keywords) and one big paragraph without line spacing; unreadable for some modules, worse with Viviana Mod V. Fish's suggestion: a vertical scroll list of operators, each with a horizontal choice (no override / Mod V / Mod W / Mod Z) and the full formatted text underneath, so keywords can be inspected and each operator has a clear boundary.

## SPA-CC

The final balance update is merged (#138, #136, #131); notes: `untracked/spacc-balance-update.md`, `untracked/balance-2026-11/findings.md`. #47 and #48 are closed. Open:

- #121 (clears tracking; `untracked/spacc-clears.mjs` regenerates it) and #93 (balance reporting) stay open as tracking issues.
- The bots' tag sweeps are stale (the bots got much stronger): a fresh sweep if SPA-CC balance changes again.
- The grinder: §6 above. The cards look: answered in `spacc/cards-overhaul.md`, UI called ok by Fish.
- [ ] (Fish's idea, optional) a combinatorial rubric for the grinder: a very large space of game configurations sampled by probability, instead of fixed sets. Not planned.

## Bot research backlog (Fish's list; every box waits on Fish's pick of the next bot direction)

Where it stands: evobot (#159) is in the selector and proven (43.8 % vs legacy's 40.8 %, p = 0.008; `ai-players/10`). The ML surrogate's first measurements are in doc 11. The rlbot goal (#197, decided 2026-11-25) is §11; its targets: Ultimate solo 52 %, team of 4 88 %, elov3 300 of 1,000; techniques allowed: new classical tactics, evolution auto-tuning, battle surrogate, decision-point model, layout search, simulation lookahead, goal-conditioned play, model-based economy planning, starting from recorded or gifted states, custom-operator pick policy. Bots field custom operators (Fish: ok). Every ML line must say which goal it serves.
Evolution bench: built (`tools/evolve.mjs`, `ai-players/07`, `10`). DYYBot (#135, draft): steps in `ai-players/05-dyybot.md` "Process"; step 3 `dyy-muelsyse` + the `dyybot` profile queued (queue21); step 5 evolution is a Fish's PC job.
Boss-board placement: §4. Keep bot code browser-safe, deterministic and cheap (Yuri is moving bots to the browser).

Fish's ML idea (2026-11-16): learn from decision points, not whole games: (visible state, actions available, action taken) with the game's result as reward; a model maps (state, actions) to a choice; running games and training are decoupled; sources can mix (legacy, other bots, humans' records, random actions, the new bot's games, gifted starts); buy / sell and placement can be separate models. Seed re-randomisation for takeovers: keep what is visible at round N, change the seed, play on (`tools/replay-record.mjs --until N --bot ID --reseed S`).
ML lines (work board #161): shark returned line 1 (shop decision points); orca has line 3 (race cache); 2 and 4 are open; line 4 (imitation) needs richer features than round / shop screen / last level.

- **#129 `legacy-layered`:** the tuning run of its 35 parameters (botbench `--profile`, small saved chunks, held-back seeds) has not been started.
- **Research tactics bench:** branch `feature/bot-tactics-research` (in #135). Next: bigger tactics, a 4-player run (`ai-players/06`), `--pool legacy`. Whether to PR the bench into main waits on Fish.

Fish's bot research list (2026-11-11):

Bot issues still open: research #29, #115, #128 and #124 (level 3); #135 and #137 are drafts (see "Next release cycle").

- [ ] Break up legacy tactics to be less monolithic, so there are more opportunities to build on it.
      Started (2026-11-12, `feature/bot-plan-tactics`): `legacy-rules` switches 12 of legacy's named rules off one by
      one (trade, layer refresh, pager seat, custom-operator level step, focus steps, full-board gate, shop items only
      for merges, the Isomorph rules, Final Assault item hunt); all on is legacy. A new decision point `finishLayout`
      runs after the rehearsed layout. Next: more rules, and race legacy with each one off.

To make sure we are making use of the shared data:

- [ ] For each variable in the internal state, add at least one tactic that writes it
- [ ] For each variable in the internal state, add at least one tactic that reads it and does something with that information

We should also look at any other resources that human players have access to but bots currently are not using.

- [ ] Add tactics that equip alternate operator skills
- [ ] See if there are other actions/information that humans could use, and try writing tactics that use them
      Found (`ai-players/08` "The economy gap", clean games): humans buy and sell 25.6 operators a game in the same prep
      (bots 3.1), as fuel for per-gain / per-spend stackers (Dusk, Grain Buds, Astgenne); 2× the merges; 13 shop items
      (bots 0.6); the Isomorph worn with an Alliance item in 60 % of seats (bots 14 %). `cycle-econ`: no gain (23–26 wins
      vs 27, queue14): bots seldom have a stacker deployed for the cycle to feed.

Long-term goals:

- [ ] Be able to generate high stack counts. Why do the bots suck so much at generating 200+ stacks???
      Answer so far (`ai-players/08`): the gap opens from round 7. Most of it is prep-time stack operators the bots rarely
      deploy (空弦, 断崖: 7× and 19× less often) and consumables they never buy, not cycling. `plan-engines` measured: the bots
      deploy them 2–8× as often, but stacks rise ≤ 3 % and wins drop (27 → 22 of 40). `plan-items` (buying
      consumables) is the first that moves stacks: +7–10 % at round 13 (records' median 156 → 216), leader damage +15 %, same
      wins, a little less defence. The leak allowance is queued.
- - [ ] Study some selected high-stack human games in more depth. What are they doing that the bot is not doing?
        Answer (2026-11-13, `ai-players/05` "the humans' sale engine"): the top 5 by layers (2,900–4,600) were all Paganini
        solo with Foresight active from round 7: 14–75 refreshes and up to 100 buy-and-resells a round, paid by Foresight
        (+2 funds per 10 layers; every operator 1 cheaper from 150 layers). It makes stacks, not wins (35 % vs 58 %).
- [ ] Be able to play Investor. Just my intuition, but this seems like the strategy the bots are least capable of doing. Studying human games may be enlightening.
      Confirmed (`ai-players/08`): Investor is active in 30 of 62 human seats and 1 of 111 bot seats; 67 bot seats
      never hold an Investor operator. First tactic `plan-bond` (branch `feature/bot-plan-tactics`): the 40-seed grid shows it does not help (27 → 26 / 22 wins, more leaks, same stacks). Next: the Bench-timing tactic.
- - [ ] Foresight is a lot more straightforward to play as an economy Alliance, so it may be good to study in its own way.
        Started: it is the engine of every human seat with 60+ buys / refreshes a round (above). The Foresight scenario
        (Ines + Swire at round 5) runs in queue27.

Small tweaks may be possible:

- [ ] Kjerag: take Ascalon as custom operator with skill 2, give her Kjerag Nevermeltice to trigger a lot of Frozen
      `diy-picks` `t6a: ascalon` (1db55e37): Ascalon S2 on tier 6; while she is owned, Kjeragi Nevermeltice goes into
      legacy's item buy / keep list (its freeze chance is a global buff, so the carrier doesn't matter). queue17: 29 vs 27, n.s.
- - [ ] You know you can also get Nevermeltice from Kjera, right? on obtained?
        `diy-picks` buys Kjera for Ascalon's Nevermeltice (bde7a8dc); in the weekend race's `late` pool.
- - [ ] Also Ascalon is typically equipped on tier 5 to avoid diluting the tier 6 pool and so she can be obtained earlier
- [ ] Activate 2 Marvel if we have space, to make refreshes much more efficient (especially for Siracusa)
      (`plan-bond` with `bond: miraShip` covers it without a new tactic; queue17: 23 vs 27, n.s.) (nice)
- [ ] Put Archetto behind an operator with desirable alliances (this is a lowroll method compared to more efficient stack generators)
      (legacy's layout already scores this trait, `positionTraitsOf` `pos`; to check in the records how often it lands) (nice)
      Records (`ai-players/09`): a piece in front of her in 86 % of human battles, 56 % of bot battles. Her stacks come at
      prep start, so the rehearsal never sees them; with a stack tie-break the filled front leaked more (8 vs 6 in round 9),
      so on the bots' boards it costs defence. Not "desirable Alliances" yet: only whether the front is filled.
- [ ] Other tactics that make better use of specific Operators
- [ ] From the economy gap (`ai-players/08`): `cycle-econ` buys and sells in the same prep to feed stackers
      (queue14); still to draft: shop items beyond `plan-items` (Alliance Coin, Mimic Matter, Originium Solvent),
      and an Isomorph + Alliance item on the main carry (`carry-iso`, queue16)

Also, I don't know how the current board layout works, but I suspect there may be better placement strategies:
How it works, and each idea against legacy and the records: `ai-players/09`.

- - [ ] and also Civilight next to Mostima if both are available
        `place-civilight` (bde7a8dc): behind Mostima, else behind the best battle-time stacker; in the weekend race's `late` pool.
- [ ] Kjerag specific: maximize overlap between freeze area and "on freeze, + stack" range
- [ ] Kjerag specific: do not have a tile in front (earlier in path) that can be frozen but doesn't generate stacks
- [ ] Put Civilight behind a stack generating Operator
      Copiers in general (Ptilopsis, Saria, Civilight…): `place-copiers` (6fe043c0) puts a copier on the tile behind
      a partner, facing it. Humans do this about half the time, legacy 5–15 %; with it 38 % (Ptilopsis) and 71 % (Saria).
      Wins unchanged (24 vs `plan-combos` alone 24, legacy 27; queue15).
- [ ] Kazimierz specific: Fartooth + Blemishine combo (or Fartooth + Degenbrecher is even better)
      `place-fartooth` (bde7a8dc): Degenbrecher, else Blemishine, rightmost in Fartooth's row; in the `late` pool and
      the Kazimierz scenario (queue27).
- [ ] Aegir specific: build a snake with the dps operator at the back
- [ ] Aegir specific: can use a non-Aegir dps operator if they are given damazti isomorph + aegir equipment
      (Fish 2026-11-12: the point is a huge buff for the carry at the start of the snake. Humans' Ægir carriers:
      Pramanix the Prerita, Exusiai the alter, Archetto, Sakiko. `carry-iso` (fc1bc1d2) puts a held Isomorph + the focus
      Alliance item on the main damage dealer. queue16: never fired, because legacy equips a new Isomorph
      at once, before the item arrives. Now the carry is planned and kept across rounds, and either
      item may go on first (Fish: "humans may equip either item first to reduce inventory pressure"; 176fb58c,
      `order: either`, default), or both together (`order: hold`). queue18 measures hold, queue19 either. Placing that carry at the snake's start is still to do.)
- [ ] General boss board strategy focusing on a carry dps and making sure they get the maximum buffs/healing and are not on a pathable tile if possible (so put them on a ranged/fence tile) (you may actually be able to identify a favourite tile for each carry dps. if you place the dps first, the favourite tile is always available)

Possibly useful for testing:

- [ ] Set up a scenario where the game already starts with 1 Muelsyse (or gifts it on round 7), to see if the bots know how to scale from there (like how human games clone Muelsyse to make many Damazti Isomorph)
      `botbench --scenario FILE` (d083044b, `tools/scenario.mjs`): gifts of operators, items or funds at a round's prep
      start, through the game's own gain path (Muelsyse's on-gain Isomorph arrives too). The Muelsyse run is next.
- [ ] Scenario: Gift Ines and Swire (2 Foresight) (sorry if I got the wrong Swire. I get the two mixed up often)
- [ ] Scenario: Gift Mountain and Tin Man (2 Investor)
- [ ] Scenario: Gift Silverash alter, Pramanix, Gnosis, and Ascalon (3 Kjerag)
- [ ] Scenario: Gift Gladiia
- [ ] Scenario: Gift Fartooth, Blemishine, Wild Mane (3 Kazimierz)
- [ ] Scenario: Gift Mostima, Exusiai alter, Insider (3 Laterano)
      These six run in queue27 (2026-11-13; `untracked/scenario-2026-11/gifts/`): every gift at round 5's prep, solo
      Ultimate, seeds 1–80, legacy with and without the gift and with a tactic profile per scenario (plan-bond for
      Foresight / Investor / Kazimierz, plan-commit, place-fartooth, place-ammo, diy-picks Ascalon). Swire = the Foresight
      one (3_03); Pramanix = the plain one; Ascalon is a custom operator only, so she comes from diy-picks.
      Results (`ai-players/08` "Fish's gift scenarios"): legacy alone scales from five (no gift 27 of 80; Kjerag 62,
      Kazimierz 46, Laterano 45, Foresight 43, Gladiia 40) but not Investor (28). No tactic profile beat legacy with the
      same gift; committing to Ægir on Gladiia lost (27 vs 40, p 0.02).
- [ ] Other scenario tests, which make it possible to test if a tactic is useful even if it would only be relevant to 5% of games happening by chance
      Fish (2026-11-13): many more scenarios, like puzzles / unit tests (e.g. 6 Ægir operators: does the bot build the
      snake? Fartooth + Blemishine: does it combo them?); and, like integration tests, start from a human game's state
      (round 7, 10 or the final boss) and see if the bot can take over and win. Only the original seed compares with
      the human game; other seeds compare with each other. The first scenario for DYYBot is in queue21 (`mu-scroll`).

Composite score:

- [ ] (waits on Fish's pick of the next bot direction) May be useful as additional signal for auto-tuning, not just win/loss. Maybe something like, up to +20% bonus for killing the final boss fast, up to +10% awarded for having many total stacks (regardless of overall win/loss), +10% awarded for losing less LP before the final boss round. If research already says this is useless, we don't need to use it as a fitness metric. Maybe only or diagnostics.

## Cards display overhaul (Fish's brainstorm; answered)

All four items were answered in `spacc/cards-overhaul.md` (colour = kind, frame = selected vs awarded; checked against Fish's recording of 2026-11-17) and Fish called the UI ok (2026-11-27). The effect brainstorm (tilt toward the cursor, creeping scanline, glitch blocks, a foil lattice) stays open only if Fish wants it.

## Parked

Each item here waits on something named in it; none is being worked on.

- Stale browser data / "3D unavailable" (2026-10-10): parked by Fish; **waits on a player's report** with the console
  line below (nobody can reproduce it without one):
  - parked by Fish on 2026-10-16;
  - lead: version-stamp the 1-day-cached URLs per build;
  - ask for the console line `[field] render engine unavailable` next time.
