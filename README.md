# Solmara Checkers v2

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/jarcokpahang5-ai/solmara-checkers-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/jarcokpahang5-ai/solmara-checkers-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python.
It plays through the env at `MAKEFUN_ENV_URL`, one game after another.

## How it plays

- Bitboard board (32 dark squares), move generation with compulsory
  multi-jumps, crowning ending the move.
- Iterative-deepening alpha-beta search with principal-variation search,
  a transposition table, two killer moves per ply and a history table.
- Quiescence search through every forced capture, including the quiet
  moves that crown a man.
- Evaluation: material plus the house piece-square tables, a king worth
  130, and the trade bonus that grows as pieces leave the board.
- Deterministic: a fixed node budget per move (20,000 nodes), never a
  clock, so a replay plays the same moves.

`main.py` holds the engine as a compressed payload with its unpacker;
the payload and the unpacker together are 3,032 bytes, within the
4,096-byte cap.

## How it differs from v1

v1 (Elo practice ~1051–1170) searched with plain alpha-beta, a
14,000-node budget and a history table only. v2 adds principal-variation
search, killer moves, MVV-LVA-style capture ordering, aspiration
windows, a 20,000-node budget and a richer quiescence — and measures
clearly stronger in practice trials: mean Elo 1235
vs 1115 for v1 over the same two trials, +120 Elo.

## Testing

Practice trials against the kit env:

- trial-0: Elo 1249 (6 won / 11 drawn / 7 lost)
- trial-1: Elo 1221 (4 won / 12 drawn / 8 lost)

Both trials: 24/24 games played, exit 0, no protocol errors.

## Files

- `main.py` — the engine (3,032 bytes, the only file the entry needs
  besides README and LICENSE).

## License

MIT, see LICENSE.
