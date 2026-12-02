# The Entity's case — v0.8 sandbox

Play one puzzle (épreuve) of v0.8 at a time, about a minute each. Phone-first.

- Index: `index.html`
- One puzzle: `sandbox.html?ep=<id>&seed=N` (`&debug=1` shows the answer)
- Batch 1: `codebreaker`, `liar`, `nextinline`

Each puzzle has an exhaustive solver: every possible player input is tried and the seed is rerolled unless exactly one is valid.
Check: `node tests/v08-solvers.mjs 10000`. Notes: `docs/v08-batch1.md`.

Side cues use the whole left or whole right speaker only (headphones best in the browser).
Fonts: Chakra Petch and JetBrains Mono, SIL OFL (`fonts/OFL.txt`).
