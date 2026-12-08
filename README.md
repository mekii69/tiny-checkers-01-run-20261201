# Tiny checkers engine

Alpha-beta checkers engine (English draughts) in 4 KB of Python: bitboard move generation with compulsory multi-jumps, transposition table, killer/history ordering, capture extension, and the house piece-square evaluation. Talks to the env at MAKEFUN_ENV_URL. Deterministic: fixed 9,000-node budget, no clock, no randomness.

`main.py` is the kit-compressed form of the readable source `engine.py` (kept beside the build, not committed); compress with the kit CLI, never by hand.
