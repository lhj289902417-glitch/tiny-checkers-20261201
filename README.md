# Tiny checkers engine

An 8x8 English draughts (OpenSpiel rules) engine in one file, `main.py`
(4,042 bytes: an LZMA-compressed `source.py` plus its unpacker stub).
It plays the house ladder through the env at `MAKEFUN_ENV_URL`.

## How it plays

- Bitboard move generation: compulsory captures, multi-jumps that must
  continue with the same piece, crowning ends the move.
- Alpha-beta search with a transposition table, killer moves, a history
  heuristic, capture extension at the leaves, and iterative deepening to
  a fixed node budget of 9,000 nodes a move (after the depth-1 pass).
- Evaluation: material (man 100, king 130) plus piece-square tables
  (advance, centre, back rank, king centralisation) and a trade bonus.
- Deterministic: a fixed node budget, no clock, no unseeded randomness,
  so a replay plays the same moves.

## The clock

About 0.16 s a move locally, so a full 24-game trial stays well inside
the 360 s thinking clock.

## Files

- `source.py` — the readable engine (the graded `main.py` is its
  compressed form; rebuild with `makefun compress source.py --out main.py`)
- `main.py` — the entry, 4,042 bytes
- `LICENSE` — MIT
- `VERIFY.md` — local grading results
