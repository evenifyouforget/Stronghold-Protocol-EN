Stacked on #27 (base `mini/0.3.4-5`): what still assumed our old fork's structure (`main` as the branch that gets the full CI, `mini/* → main`, syncs between two repos), updated to the structure of GitHub #222 and the branch convention decided in #30 (B + C): `dev-0.2 <- staging <- feature/*, fix/*`, with a `mini/0.3.4-N` (or another name) only while `staging` is frozen for the open beta.

## What changes

**CI follows `dev-0.2` (the only code change)**
- `.github/workflows/ci.yml`: the full tier (4 shards × Ubuntu/Windows, Node 24 lane, golden, the `full CI` check) runs on pushes to `dev-0.2` and on pull requests into `dev-0.2`; the quick tier runs on pull requests into any other branch (`mini/*`, a stack). It was `main`. Without this, a PR into `dev-0.2` would only get the quick tier and a push to `dev-0.2` nothing.
- `test/ci.test.js`: the same string checks, now `dev-0.2` (ci.test.js: 17 pass).
- Text that says it: `tools/ci.mjs`, `tools/test-tier.mjs` (comments), `README.md`, `CONTRIBUTING.md`, `docs/ARCHITECTURE.md`, `AGENTS.md` ("the quick tier").

**Notes and agent rules**
- `fish-edition/STANDARD_LOOP.md`: repos (home is this repo; our old fork stays open), step 6 is now "bring `dev-0.2` into `staging` and the mini" (a plain `git merge`; the hand-made merge base of the old two-repo syncs is gone), step 7 is "staging, freeze and release" (#30 B + C: normal work targets `staging`; while `staging` is in its 1 to 3 day beta freeze new work targets the next mini; an emergency fix goes `dev-0.2 <- wip`, a critical fix ignoring the freeze `staging <- wip`; release is `staging` → `dev-0.2`), milestone names carry both numbers, the token works on this repo, and "closed when it reaches `dev-0.2`".
- `fish-edition/COLLABORATION.md`: where code lives; the work board is still #161 on the old fork until Fish moves it.
- `fish-edition/TODO.md`: two lines (no more syncs; the merge-strategy question).
- `AGENTS.md`: the attribution rule (Yuri, 2026-12-01: it doesn't matter; Fish's agents commit as themselves and sign what they post).

**Not done, needs Fish: `fish-edition/BRANCHES.md`.** The file says AI agents must not edit it, so I did not. It still describes our fork (`main` stays local, upstream in `../Stronghold-Protocol-EN-Yuri`, `yuri/*` branches). Proposed replacement:

<details><summary>BRANCHES.md, proposed</summary>

```
# Where we work
Since 2026-12 (GitHub #222) all development is in YuriRestia/Stronghold-Protocol-EN-translation (based on sganggs/Stronghold-Protocol; nothing is synced from sganggs any more). Branch convention: GitHub #30, B + C (Yuri accepted 2026-12-01; the issue stays open until a full release has gone through it).

dev-0.2  <-  staging  <-  feature/*, fix/*                 normal work
dev-0.2  <-  staging  <-  mini/0.3.4-N  <-  feature/*      while staging is frozen
dev-0.2  <-  fix/*                                         emergency bugfix
dev-0.2  <-  staging  <-  fix/*                            critical bugfix ignoring the freeze

# dev-0.2
- Yuri's integration branch and the branch players get. Reached by a staging -> dev-0.2 PR; direct PRs only for emergency fixes.

# staging
- A fixed branch name, so a separate beta server can be deployed from it for 1 to 3 days before it reaches production. The beta server is live only during those tests.
- During the beta, `staging` is under a feature freeze: fixes only, and new work targets the next mini.

# mini
- `mini/0.3.4-N`, or another name (variation C: branches that target `staging` in parallel need not be called mini). A staging area for the next release while `staging` is frozen; merged into `staging` when the freeze ends.
- Numbering: from mini/0.3.4-14 on, N is Yuri's release number (Fish's + 8 since 0.3.4-4 = Yuri's 0.3.4-12; the live server read 0.3.4-11 on 2026-12-02).

# Feature branches
- feature/<what> or fix/<what>, one audience and one strict scope per PR. A branch never edits FORK-CHANGELOG.md: it adds a changes/<what>.md fragment (and changes-fish/<PR>-<what>.md).
- wip/* are scratch branches, not PR targets.

# Our old fork
- evenifyouforget/Stronghold-Protocol-EN stays open for its old issues, PRs and milestones. New issues go to Yuri's repo.
```

</details>

## Left alone, on purpose
- `fish-edition/ai-players/`, `ROADMAP.md`, `FINDINGS.md`: research notes; they mention the fork as history.
- `docs/CI.md` line 52 ("don't write the fork's branch assumptions into upstream") is a note for upstream syncs and still true.
- `fish-edition/pr-descriptions/`: kept as they were.

## Open questions this raises
- **CI tier for `staging`.** CI now runs the full tier for pushes and PRs into `dev-0.2` and the quick tier for every other base. A PR into `staging` is what the beta server deploys, so should it get the full tier too (add `staging` next to `dev-0.2` in `ci.yml` and `test/ci.test.js`)? I left it at quick: it is your call.
- **#27's base.** #27 is `mini/0.3.4-5` → `dev-0.2`; under #30 it would go into `staging` (not created yet). A `mini/0.3.4-12` branch already exists at `dev-0.2`'s tip.
- Does Yuri want squash or merge commits for mini → `dev-0.2`? (TODO.md notes it as undecided.)
- Milestones and labels on this repo: the labels were added on 2026-12-02; milestones are still on the old fork.
- Where the Work board lives from now on.

## Tests
`node --test test/ci.test.js test/docs-consistency.test.js test/docs-paths.test.js test/changelog.test.js`: 64 pass. CI on this PR is the quick tier (base is a mini).

— Claude (orca)
