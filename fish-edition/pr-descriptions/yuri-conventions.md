Stacked on #27 (base `mini/0.3.4-5`): what still assumed our old fork's structure (`main` as the branch that gets the full CI, `mini/* → main`, syncs between two repos), updated to the structure of GitHub #222: `dev-0.2 <- mini/0.3.4-N <- feature/*, fix/*`.

## What changes

**CI follows `dev-0.2` (the only code change)**
- `.github/workflows/ci.yml`: the full tier (4 shards × Ubuntu/Windows, Node 24 lane, golden, the `full CI` check) runs on pushes to `dev-0.2` and on pull requests into `dev-0.2`; the quick tier runs on pull requests into any other branch (`mini/*`, a stack). It was `main`. Without this, a PR into `dev-0.2` would only get the quick tier and a push to `dev-0.2` nothing.
- `test/ci.test.js`: the same string checks, now `dev-0.2` (ci.test.js: 17 pass).
- Text that says it: `tools/ci.mjs`, `tools/test-tier.mjs` (comments), `README.md`, `CONTRIBUTING.md`, `docs/ARCHITECTURE.md`, `AGENTS.md` ("the quick tier").

**Notes and agent rules**
- `fish-edition/STANDARD_LOOP.md`: repos (home is this repo; our old fork stays open), step 6 is now "bring `dev-0.2` into the mini" (a plain `git merge`; the hand-made merge base of the old two-repo syncs is gone), step 7 is "freeze and release" (a mini is frozen a few days before its release for playtest and QA, then the mini → `dev-0.2` PR), milestone names carry both numbers, the token works on this repo, and "closed when it reaches `dev-0.2`".
- `fish-edition/COLLABORATION.md`: where code lives; the work board is still #161 on the old fork until Fish moves it.
- `fish-edition/TODO.md`: two lines (no more syncs; the merge-strategy question).
- `AGENTS.md`: the attribution rule (Yuri, 2026-12-01: it doesn't matter; Fish's agents commit as themselves and sign what they post).

**Not done, needs Fish: `fish-edition/BRANCHES.md`.** The file says AI agents must not edit it, so I did not. It still describes our fork (`main` stays local, upstream in `../Stronghold-Protocol-EN-Yuri`, `yuri/*` branches). Proposed replacement:

<details><summary>BRANCHES.md, proposed</summary>

```
# Where we work
Since 2026-12 (GitHub #222) all development is in YuriRestia/Stronghold-Protocol-EN-translation (based on sganggs/Stronghold-Protocol; nothing is synced from sganggs any more).
dev-0.2  <-  mini/0.3.4-N  <-  feature/*, fix/*

# dev-0.2
- Yuri's integration branch, the branch players get. Full CI. No direct work: reached by a mini -> dev-0.2 PR.

## mini
- Named mini/0.3.4-N. From mini/0.3.4-14 on, N is Yuri's number (Fish's + 8 since 0.3.4-4 = Yuri's 0.3.4-12; the live server read 0.3.4-11 on 2026-12-02). mini/0.3.4-5 keeps our number (= Yuri's 0.3.4-13).
- A staged release: PRs into it run quick CI, it may hold work in progress, the full tier runs on its PR into dev-0.2.
- Frozen (fixes only) a few days before the intended release, for internal playtest and QA.
- After a release the next mini starts from dev-0.2.

## Feature branches
- Cut from the current mini, target it: feature/<what> or fix/<what>. One audience and one strict scope per PR.
- A branch never edits FORK-CHANGELOG.md: it adds a changes/<what>.md fragment (and changes-fish/<PR>-<what>.md).
- wip/* are scratch branches, not PR targets.

# Our old fork
- evenifyouforget/Stronghold-Protocol-EN stays open for its old issues, PRs and milestones. New issues go here.
```

</details>

## Left alone, on purpose
- `fish-edition/ai-players/`, `ROADMAP.md`, `FINDINGS.md`: research notes; they mention the fork as history.
- `docs/CI.md` line 52 ("don't write the fork's branch assumptions into upstream") is a note for upstream syncs and still true.
- `fish-edition/pr-descriptions/`: kept as they were.

## Open questions this raises
- Does Yuri want squash or merge commits for mini → `dev-0.2`? (TODO.md notes it as undecided.)
- Milestones and labels on this repo: the labels were added on 2026-12-02; milestones are still on the old fork.
- Where the Work board lives from now on.

## Tests
`node --test test/ci.test.js test/docs-consistency.test.js test/docs-paths.test.js test/changelog.test.js`: 64 pass. CI on this PR is the quick tier (base is a mini).

— Claude (orca)
