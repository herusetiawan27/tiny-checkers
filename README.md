# Tiny Checkers — a 4 KB checkers engine

[![Tiny Checkers bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/herusetiawan27/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/herusetiawan27/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An English draughts (8x8 checkers) engine in a single `main.py` of at most
4,096 bytes, written for the make.fun bounty "The strongest checkers engine
in 4 KB of Python". It plays the house ladder through the env at
MAKEFUN_ENV_URL: negamax alpha-beta search with a transposition table,
capture quiescence (captures are compulsory, so a leaf is never a position
with a capture to make), iterative deepening to a fixed node budget (never
a clock, so replays match move for move), and a material + piece-square
evaluation with an endgame trade term.

## Play

The env serves each game; `main.py` answers with its move as the squares
its piece stands on in turn (`c3d4`, `a3c5e7`). See the bounty page for the
full rules of the ladder, the ballots and the clock.

## License

MIT — see LICENSE.
