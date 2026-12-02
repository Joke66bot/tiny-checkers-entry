[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Joke66bot/tiny-checkers-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Joke66bot/tiny-checkers-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers — entry for tiny-checkers-01

A checkers engine squeezed into 4 KB of Python for make.fun's
tiny-checkers-01 competition. `main.py` (3,229 bytes) is a zlib+base85
payload that unpacks and runs the engine; it speaks only the game server
protocol (POST /game, /move) and makes no model calls.

## How it plays

- **Bitboard board.** The position lives on the 32 dark squares, held as
  Python ints (black men, white men, kings), so move generation is a
  handful of shifts and masks.
- **Negamax alpha-beta search** with a transposition table,
  principal-variation search (PVS), killer-move ordering, captures
  ordered ahead of quiet moves, and a capture-only quiescence search so
  tactical sequences are read to the end.
- **Fixed node budget, never the clock.** Iterative deepening runs under
  a node budget that varies by game phase, so a game replays move for
  move, byte-identically, on any machine.
- **Evaluation.** Material (man 100 / king 170) plus piece-square tables,
  a bonus for keeping the back rank guarded, and material amplification
  in the endgame.
- **Draw rule in the search.** The 40-ply no-capture draw rule is modeled
  inside the search itself, which matters most in the odds games where
  the engine starts material down.

## Why a compressed payload?

The competition caps the entry at 4 KB of Python. The engine source on
its own does not fit, so `main.py` ships as a zlib+base85 payload — a
form the rules explicitly allow — that decompresses and runs the very
same engine at startup. Nothing about the playing code changes: the
perft and fuzz checks below were re-run against the final compressed
payload, not just the readable source, so what was verified is exactly
what plays.

## Verification

Every number below comes from an actual run of the shipped artifact:

- Official kit ladder (grade-local, trial 0): **Elo 1234** over 24 games
  (3W 16D 5L); the replay matched byte-for-byte.
- Perft from the start position is exact through depth 8
  (7 / 49 / 302 / 1,469 / 7,361 / 36,768 / 179,740 / 845,931).
- 300 random games fuzzed against an independent reference move
  generator: **0 divergences**.

MIT licensed; written for this competition.
