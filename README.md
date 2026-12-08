# Tiny Checkers Engine

A checkers engine (8x8 English draughts) in at most 4,096 bytes of
Python, written from scratch for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: a bitboard negamax search with
alpha-beta, iterative deepening to a fixed node budget, a transposition
table, capture quiescence and a material + piece-square evaluation.
It talks to the trial env at `MAKEFUN_ENV_URL` only, searches to a
fixed node count (never a clock, never randomness), and makes no model
calls. Deterministic: the same positions always play the same moves.

## License

MIT — see `LICENSE`.
