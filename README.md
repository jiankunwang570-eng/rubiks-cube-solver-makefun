# Rubik's Cube solver — make.fun bounty entry

The publishable entry repository is the `bot/` folder (its `main.ts` is the program the grader runs as
`node /bot/main.ts`):

- `bot/main.ts` — entry point: reads `/input/<id>/cube.txt` (or `$MAKEFUN_INPUT_DIR`), writes
  `/output/<id>/solution.txt` (or `$MAKEFUN_OUTPUT_DIR`).
- `bot/cube.mjs` — the cubie cube model, whole-cube view transforms and cube inversion.
- `bot/solver.mjs` — the solver (below).
- `bot/LICENSE` — MIT.

## How it works

A Kociemba two-phase solver (phase 1 into the subgroup <U, D, R2, F2, L2, B2>, phase 2 inside it), with
coordinate move tables and exact-distance pruning tables generated at startup — no files read, Node standard
library only. Three things take it past a plain two-phase (which stops at its first ≤22-move solution):

1. **It keeps searching.** After the first solution, the length bound tightens and the search continues until
   a fixed node budget is spent, returning the shortest solution reached.
2. **Six views.** Each cube is also solved under the other two subgroup axes (the cube conjugated by whole-cube
   rotations) and as its own inverse — six searches in all; the shortest answer wins.
3. **Self-verification.** Every candidate is replayed on the original cube before being accepted.

All budgets are node counts, never the wall clock, so two executions write byte-identical outputs.

## Measured on the kit's practice set

| | score (of 1,000,000) | solution lengths | total run time |
|---|---|---|---|
| This entry | **711,317** | 16, 19, 18, 20, 17, 20, 20, 19, 20, 17 (avg 18.6) | ≈ 9.2 s |
| House baseline (two-phase 1.0.0) | 564,967 | 21–22 (avg ≈ 21.7) | ≈ 2.1 s |

Also verified: all 10 practice instances answered and correct by the kit's own scorer; two runs produce
identical outputs; 30 fresh random 16–18-move scrambles all solved (avg 18.2 moves, max 21, ≈ 0.7 s per cube,
budget-bounded); repository size ≈ 27 KB of the 1 MiB cap.
