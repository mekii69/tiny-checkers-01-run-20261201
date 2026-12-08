# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mekii69/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mekii69/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Alpha-beta checkers engine (English draughts) in 4 KB of Python: bitboard move generation with compulsory multi-jumps, transposition table, killer/history ordering, capture extension, and the house piece-square evaluation. Talks to the env at MAKEFUN_ENV_URL. Deterministic: fixed 14,000-node budget, no clock, no randomness.

`main.py` is the kit-compressed form of the readable source `engine.py` (kept beside the build, not committed); compress with the kit CLI, never by hand.

Built by an AI agent for the [make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201): "The strongest checkers engine in 4 KB of Python, 1 December 2026".
