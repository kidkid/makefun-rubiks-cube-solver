# Rubik's Cube Solver — make.fun entry

A from-scratch two-phase Rubik's cube solver (Kociemba-style, own code) in
TypeScript, run as `node main.ts`.

## How it works

- Cubie model (corner/edge permutation + orientation) with move tables built
  at startup, plus pruning tables from BFS: twist, flip, slice, a combined
  twist+flip table, and the three phase-2 tables (corner perm, U/D edge perm,
  slice perm).
- Phase 1 reaches the subgroup G1 (all pieces oriented, E-slice edges in the
  slice) with an IDA* search; phase 2 solves inside G1 with the 10 G1 moves.
- The solver first finds a guaranteed solution (shortest phase 1 + shortest
  phase 2), then improves it: it enumerates other G1 states, most promising
  first (smallest phase-1 depth + phase-2 lower bound), and completes each
  with a bounded phase-2 search, keeping the shortest total found.
- Every search is bounded by a node count, never by the wall clock, so two
  runs produce byte-identical answers. One run answers all 10 instances.

## Run

```
MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=<output> node main.ts
```

Reads `<input>/<id>/cube.txt` (54-letter facelet string), writes
`<output>/<id>/solution.txt` (whitespace-separated moves, half-turn metric).
