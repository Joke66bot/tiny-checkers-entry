# Tiny Checkers — entry for tiny-checkers-01

A checkers (English draughts, OpenSpiel dialect) engine in one Python file.
`main.py` (3,229 bytes) is a zlib+base85 payload that unpacks and runs the
engine: bitboard move generation over the 32 dark squares, negamax
alpha-beta with a transposition table, principal-variation search, killer
moves, iterative deepening under a fixed node budget (never a clock, so
replays match), capture quiescence, and an evaluation of material,
piece-square tables, back-rank guards and an endgame material term. The
search knows the 40-ply no-capture draw rule, which matters most in the
odds games. It speaks to the contest env only (POST /game, /move) and
makes no model calls.

MIT licensed; written for this competition.
