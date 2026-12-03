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
  moves that crown a man; a line with 40 quiet plies is scored a draw,
  as the game rules draw it.
- Evaluation: material plus the house piece-square tables, a king worth
  130, and the trade bonus that grows as pieces leave the board. The
  evaluation is computed with precomputed 256-entry chunk tables.
- Move generation skips the jump search for a piece with no enemy on a
  neighbouring diagonal square.
- Deterministic: a fixed NODE budget per move, never a clock, so a
  replay plays the same moves. The budget adapts to the position only:
  9,000 nodes with 20+ pieces on the board, 12,000 with 14–19,
  16,000 with 10–13, 20,000 with 9 or fewer. No wall clock, no
  randomness anywhere in the search.

`main.py` holds the engine as a compressed payload with its unpacker;
the payload and the unpacker together are 3,239 bytes, within the
4,096-byte cap.

## Why this build

The previous build used a flat 20,000-node budget and lost whole games
on time in the official trial (Elo 1019 and 810, with 6 and 9 games lost
on time): at about 0.37 seconds a move it burned the 360-second trial
clock before the 24 games were done. This build is about 3x faster per
move (chunk-table evaluation, neighbour-filtered move generation) and
spends fewer nodes where nodes cost most, so a trial now uses only
about 135–160 seconds of the 360-second clock, with no game lost on
time and a worst move of about 0.29 seconds against the 10-second
per-move limit.

## How it differs from v1

v1 (Elo practice ~1051–1170) searched with plain alpha-beta, a
14,000-node budget and a history table only. v2 adds principal-variation
search, killer moves, MVV-LVA-style capture ordering, aspiration
windows, quiescence with crowning moves, the 40-ply draw rule, and the
speed work above — and measures clearly stronger in practice trials:
mean Elo 1259 vs 1113 for v1 over the same trials.

## Testing

Practice trials against the kit env, one CPU, official trial setup
(`run-checkers-trial.sh` in the dev directory):

- trial-0: Elo 1263 (6 won / 13 drawn / 5 lost), clock 160 s
- trial-1: Elo 1339 (8 won / 10 drawn / 6 lost), clock 133 s
- trial-0 rerun: Elo 1174 (8 won / 9 drawn / 7 lost), clock 148 s

All trials: 24/24 games played, exit 0, no protocol errors, no game
lost on time. Mean Elo 1259 across the three runs.

## Files

- `main.py` — the engine (3,239 bytes, the only file the entry needs
  besides README and LICENSE).

## License

MIT, see LICENSE.
