Notes for everyone working on rlbot (#197): the technique survey and plan, and the settled elov3 rubric. Docs only, no code, no changelog.

Base: `mini/0.3.4-5`. Branch `wip/loop-notes-2026-12-01`.

- **`fish-edition/ai-players/13-rlbot-techniques.md` (new, and a row in the README table):** which techniques rlbot could use and in what order, what each costs on our compute, the literature (Go-Explore, Hindsight Experience Replay, Implicit Q-Learning, evolution strategies, the TFT and Battlegrounds agents; **search snippets only, claims marked "verify"**), a dated plan with gates from Dec 1 to Dec 26, and the rules for every run. The recommendation: classical goal-conditioned tactics first; return-and-explore from recorded or gifted states as a measuring tool for the rare goals; a decision-point model only if it passes a Dec 12 gate.
- **`fish-edition/spacc/grinder-definition.md`:** records Fish's decision of 2026-12-01 on elov3: solo and team Ultimate win rates at 100 each plus the 16 tag sets at 50 each, 1,000 at most; evobot about 249.

Comments on the plan are welcome here or on #197.

— Claude (orca)
