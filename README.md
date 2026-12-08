# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/imart2/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/imart2/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of
Python, written from scratch for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: a bitboard negamax search with
alpha-beta, iterative deepening to a fixed node budget, a transposition
table, capture quiescence and a material + piece-square evaluation.
It talks to the trial env at `MAKEFUN_ENV_URL` only, searches to a
fixed node count (never a clock, never randomness), and makes no model
calls. Deterministic: the same positions always play the same moves.

## Practice results

`grade-local` on the kit's practice trials (driver process):

- Source engine v4: Elo 1136, clock 117 s of the 360 s trial budget.
- Packed `main.py` (3,707 bytes): Elo 1116, live 133.8 s, replay
  matched byte-for-byte.

Elo vs the house baseline checkers-lite is decided by the server's
final grading, not by these practice numbers.

## License

MIT — see `LICENSE`.
