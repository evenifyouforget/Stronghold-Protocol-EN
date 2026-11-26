# Saileach (she/her)

## Mod Z Description

Attributes increased: HP +200, RES +30

Always 0 block and Invisible. Generates twice as much DP. While Saileach is alive, all redeployment timers tick +50% faster, increased to +300% while skill is active.

### Commentary

I don't think anyone has DP problems normally, but I guess it helps there.

Invisible gives synergy with Siracusa.

Redeployment can mitigate the corresponding SPA-CC tag, and helps with Kazimierz.

## Claude's notes

### Team bench (2026-11-13)

Team bench: a team I picked, real enemies on one lane (flat map), 90 s, seeds 1–3 averaged. Wave: 8 each of Demon /
Shield / Hammer / Avenger with **HP ×4** (so the team can't kill everything and team damage isn't capped), plus a
Mech. Monster at 30 s. Script: scratchpad `modz-bench/team-bench.mjs`. Enemy ATK ×2.5, so operators fall and redeploy. Team: Nearl the Radiant Knight, Surtr, Qiubai, Exusiai the New
Covenant, Lemuen. "absent" = the same team without her.

| Module | Team damage | Team redeploys | Average DP | Her deployments | Kills / leaks |
| ------ | ----------- | -------------- | ---------- | --------------- | ------------- |
| absent | 455k        | 5.3            | 55         | –               | 14 / 19       |
| none   | 508k        | 5.0            | 54         | 2               | 14 / 19       |
| BEA-X  | 492k        | 5.0            | 54         | 2               | 14 / 19       |
| BEA-Y  | 508k        | 5.0            | 54         | 2               | 14 / 19       |
| Z      | 506k        | 10.0           | 67         | 1               | 14 / 19       |

- **Every effect works:** twice the team redeploys (faster timers), more DP, and she never falls (block 0, Invisible).
- **But it didn't turn into damage here:** Z ≈ no module ≈ Y, all about +11 % over no Saileach. Redeploying faster
  only helps if the redeployed operators matter, and in a sim battle the extra DP has nothing to buy.
- In a real match, DP and redeploys feed decisions this bench doesn't make (which operator to put back, where). This needs a
  full-board test to judge.

Operators are re-placed at their current location, according to how normal gameplay works.

The effect should be bigger in a team that dies a lot. Skill 3's fragile should also show a benefit vs no Saileach at all.

### Hypothesis and verdict (2026-11-17)

- **What should make it worth picking:** A support: faster team redeploys and doubled DP, never blocked or targeted.
- **Verdict (compared with the operator's own official modules, from the benches above):** **Still weak for damage.** Every effect works (twice the redeploys, more DP), but it didn't turn into team damage (≈ no module). Niche.
- **Behaviour test:** `test/modz.test.js` (PR #142) checks this module's effects against the text.

## Claude's notes: text questions from a blind read (2026-11-19)

A fresh reader with only the game's basics read the module text in the loadout (`PLAYER_TEXT.md`). Its questions, what the simulation does now (`server/sim/content/modZ.js`), and what needs Fish. Once Fish confirms, the text gets reworded to say it.

| Reader's question                                                | What the simulation does                      | For Fish                               |
| ---------------------------------------------------------------- | --------------------------------------------- | -------------------------------------- |
| "50% faster (300% during her skill)": 300% faster or 300% speed? | +300% faster (4× speed); +50% outside (1.5×). | Text: "+50% (+300% during her skill)". |

It affects the clock speed. So a 90s timer at +50% speed (therefore ticking at 150% speed overall) finishes in 60s. A 120s timer at +300% speed (therefore ticking at 400% speed overall) finishes in 30s.

## Playtest comments (GitHub #180, copied 2026-11-20)

Verbatim, from the Mod Z / W review thread. Not yet acted on: see `updated-texts-draft.md` for how they would read.

**Halley-Lu**, 2026-11-19 ([comment](https://github.com/evenifyouforget/Stronghold-Protocol-EN/issues/180#issuecomment-7002887454)):

> Saileach: Unplayable. Even in SPA-CC DP is just not an issue if your units don't die. Neither is redeployment time. Think a better idea is to give her Aid and something along the lines of "After Saileach casts a skill, all active Alliances gain +2 stacks if Aid is active, +4 if 3 Aid". This does lead to some funny shenanigans if you're also stacking Swift.

## Mod W Description

(Halley's suggestion is too different than mod Z, so I think it's better for it to be a separate module)

Attributes increased: HP +400

Gains membership in Aid.

After Saileach casts a skill, all active Alliances gain +2 stacks if Aid is active, +4 instead if Aid has 3+ current members.

## Claude's review of v2 (2026-11-20)

**Evidence labels:** [tested] = run in the simulator; [data] = read from the game data or the records; [code] = read from the engine; [reasoned] = my judgement, not measured.

Context for stack numbers [data]: in the 60 won solo human games (records of 2026-11-18) a board's total stacks across all its Alliances grew by a median of about +110 to +150 per round (median total 2,430 by round 15). The official in-battle stack traits that have a per-battle cap have a median cap of 20 and a largest of 200 (35 capped traits; 25 have none). Stacks gained in a battle stay for the rest of the match, and the cap per Alliance is 999 (boards at 999 kill a leader in 2 to 4 game seconds). The server also checks every battle result: reported stack gains may not exceed 60 + 4 x round plus what the official traits can add (`layerAllowanceOf` in `server/match/fields.js`), so any module that adds stacks needs a matching allowance there, or its matches fail verification [code].

### Saileach Z: unchanged

No v2 for Z (the original stays; Halley-Lu's idea became W). Nothing new to review.

### Saileach W: [Aid]; +2 stacks to all active Alliances after each skill cast (+4 with 3 or more Aid Operators)

- **Feasible:** yes [code]. A skill-cast hook, and the Aid member count is already known (the official effect is "3 different [Aid] Operators on the field"). It needs the result-check allowance, and since her casts have no fixed number the allowance would be uncapped for her Alliances.
- **Overpowered: probably** [data + reasoned]. This is the official Aid effect (+2 per round at the end of the rest phase, +4 with 3 Aid) moved to every skill cast. At 4 to 8 casts per battle that is 4 to 8 times the Aid effect, on every active Alliance at once. A whole board's natural growth is +110 to +150 per round across all Alliances.
- **Suggestion:** a per-battle cap (for example 3 triggers), or once per round like the original.
- **Question:** do the added stacks count toward Alliance tiers like normal stacks (I assumed yes)?

That's +150 per battle in optimal conditions, which I assume is after already giving her membership in Swift, therefore meaning you already also obtained Muelsyse and the Swift item? It would have to be pretty late in the game already to achieve that, or an extreme highroll. It's not that insane.

### Update 2 (2026-11-20)

Your reading is right: +4 per cast needs 3 or more different [Aid] Operators on the field, and the high cast counts need Swift stacks (Swift is the item or Alliance you would only have late), so about +150 per battle is the optimal case, not the usual one. **I agree it is not that insane. I withdraw "probably overpowered" for Saileach W.**

One optional safety line, not a balance change: give it a trigger limit per battle (for example 10), like the other drafts have. Without one, the server's check on reported stacks has to allow unlimited gains for her Alliances.
