# Deterministic Rubik's Cube Solver

This entry uses the MIT-licensed cubie coordinates and pruning tables in the included two-phase core. For each input cube it gets a valid fallback solution, then spends a fixed budget of 5,000,000 search nodes on each of six deterministic views (three proper axis relabellings, both the input and its inverse). It keeps the shortest solution found and verifies transformed candidates before writing them. Search limits use node counts, never elapsed time.

Local practice grade: **715,552 / 1,000,000**, with all 10 instances answered (mean 18.5 moves), versus **564,967** for make.fun's house baseline. Results and run command are recorded from the kit's process driver; runtime is measured separately on this machine.

Run with Node 22.23 or later:

```sh
node main.ts
```

The program reads `/input/<id>/cube.txt`, or `MAKEFUN_INPUT_DIR` when set for local grading, and writes `/output/<id>/solution.txt`, or `MAKEFUN_OUTPUT_DIR` for local grading. It has no dependencies or network access.
