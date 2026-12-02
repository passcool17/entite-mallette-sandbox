# The Entity's case — v0.8 sandbox

Play one puzzle (épreuve) of v0.8 at a time, about a minute each. Phone-first.

- Index: `index.html`
- One puzzle: `sandbox.html?ep=<id>&seed=N` (`&debug=1` shows the answer)
- Batch 1: `codebreaker`, `liar`, `nextinline`
- Batch 2: `jacklogic`, `wordlock` (replaced Tuning Fork), `barflip` (replaced Blackout Maze) — see docs/v08-round2.md
- Batch 3: `safecracker`, `simon`, `gaze` (round 3: Safecracker 7 ↔ Simon 8, so no two jack puzzles touch)
- Batch 4: `clocklock`, `lastcut`, `handshake`

Each puzzle has an exhaustive solver: every possible player input is tried and the seed is rerolled unless exactly one is valid.
Check: `node tests/v08-solvers.mjs 10000`. Notes: `docs/v08-batch1.md` … `docs/v08-batch4.md`.

Side cues use the whole left or whole right speaker only (headphones best in the browser).
Fonts: Chakra Petch and JetBrains Mono, SIL OFL (`fonts/OFL.txt`).
