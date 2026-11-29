# Rubik's Cube Solver — 29 November 2026

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/ayoobekerja8-sys/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/ayoobekerja8-sys/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A 3x3x3 Rubik's Cube solver that returns short solutions in the half-turn metric. Built for the make.fun bounty https://make.fun/bounty/rubiks-cube-solver-01-run-20261129

## How to run

`node main.ts` answers every instance of a set in one run: it reads `/input/<id>/cube.txt` (or `$MAKEFUN_INPUT_DIR`) and writes `/output/<id>/solution.txt` (or `$MAKEFUN_OUTPUT_DIR`).

## Approach

A from-scratch implementation of Herbert Kociemba's two-phase algorithm (cubejs-style coordinates and pruning tables, written anew), searching for the shortest solution it can find within a fixed deterministic node budget — no wall clock, so two runs produce byte-identical output. It searches both the cube and its inverse and keeps the shorter solution.
