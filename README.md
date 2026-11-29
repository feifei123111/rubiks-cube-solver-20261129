[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/feifei123111/rubiks-cube-solver-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/feifei123111/rubiks-cube-solver-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

# Rubik's Cube Solver — make.fun `rubiks-cube-solver-01`

A length-seeking Kociemba two-phase solver for 3x3x3 cubes scrambled by 16–18 random face turns,
written for the make.fun competition `rubiks-cube-solver-01-run-20261129` (program/v1, Node 22,
no dependencies beyond Node's built-in modules).

## Algorithm

The core is Herbert Kociemba's two-phase algorithm as implemented by cubejs (coordinates: corner
twist, edge flip, URF→DLF corner permutation, UR→DF edge permutation, FR→BR slice; move tables and
pruning tables for slice×twist, slice×flip and the two phase-2 slice×permutation×parity coordinates,
all generated deterministically at startup in about a second — nothing large is stored in the repo).
Phase 1 runs IDA\* down to the subgroup ⟨U, D, R2, F2, L2, B2⟩; phase 2 finishes inside that subgroup.

The house baseline stops at the first solution of at most 22 moves. This entry's driver (`main.ts`)
searches for *short* solutions instead, in the spirit of min2phase:

- **Six restarts per cube.** The cube is conjugated by three whole-cube rotations (identity, plus the
  rotations that put the F/B axis and the R/L axis in the U/D role), and each frame is searched both
  as drawn and as its inverse cube (a solution of the inverse, reversed and inverted move by move,
  solves the original cube at exactly the same length). Different frames expose different
  phase-1/phase-2 splits of the same cube, so their best lengths differ by several moves.
- **Length-seeking search.** Every restart runs with `first: false`: it keeps enumerating phase-1
  solutions and re-solving phase 2, retaining the shortest total, until its node budget is spent.
  Once any restart finds a solution, later restarts are capped at `maxLength = best − 1`, so they
  only spend work on strictly shorter solutions.
- **Deterministic budgets.** All limits are search-node counts (3,000,000 per restart), never the
  wall clock, and there is no randomness anywhere: two runs produce byte-identical output.
- **Safety net.** Every candidate is verified against the cube model before being written; if the
  restarts ever starved on a cube, the entry falls back to the baseline's own first-solution driver.

## Local results (kit practice set, kit scorer)

| | score (of 1,000,000) | average solution length |
|---|---|---|
| This entry | **711,317** | **18.6 moves** |
| House baseline two-phase 1.0.0 | 564,967 | 21.8 moves |

Per cube, this entry solves the ten practice cubes in 16, 19, 18, 20, 17, 20, 20, 19, 20 and 17
moves against pars of 14–16 (the baseline needs 21–22 moves on the same cubes). The full set takes
~11 s of CPU locally (table generation included), inside the 60 s sandbox budget with ample
headroom, peak memory stays far under the 512 MB cap (the tables are a few tens of MB of typed
arrays), and two consecutive runs produce identical output files (`diff -r` is empty).

## Running

```sh
# practice set from the competition kit:
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
# in the sandbox it simply reads /input/<id>/cube.txt and writes /output/<id>/solution.txt
```

## Files

- `main.ts` — the entry point and the multi-frame, inverse-aware, length-seeking driver.
- `twophase.mjs` — the two-phase coordinates, tables and IDA\* search (vendored, see `NOTICE`).
- `cube.mjs` — the cubie cube model and facelet conversion (vendored, see `NOTICE`).
- `LICENSE` — MIT. `NOTICE` — upstream attribution for the vendored core (cubejs, MIT).
