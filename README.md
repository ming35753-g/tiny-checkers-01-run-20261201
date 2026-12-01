# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ming35753-g/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ming35753-g/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine: bitboard alpha-beta negamax with a
transposition table, killer moves, history ordering, capture-extending
quiescence and iterative deepening under a fixed per-move node budget
(phase-scaled: fewer nodes in the opening, more in the endgame).
Deterministic, Python 3.13 stdlib only. Evaluation mirrors the house
engine in the kit: man 100 / king 130, the same advance/centre/back-rank
piece-square tables, and the same trade bonus — plus incremental
evaluation, so leaf scores cost O(1).

Practice trials (kit env server, 24 games each): trial 0 Elo 1169
(8W/11D/5L), trial 1 Elo 1215 (4W/17D/3L), trial 2 Elo 1246
(5W/15D/4L) — mean Elo 1210, no game lost on time.

## Run it

```sh
python3 main.py
```

The engine is driven by the make.fun environment server (it reads
`MAKEFUN_ENV_URL`); `main.py` is the packed entrypoint and `engine.py`
is the readable source it was compressed from (kept beside the entry
for the submission bundle; it is not part of the committed tree).

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves`
   with `POST /move {"game": n, "move": "c3d4"}`; the house answers
   with its own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed
  (3,943 here), Python 3.13, standard library only. It reads, imports
  or execs no other file in the repository.
- The rest of the tree (this README, LICENSE, `.makefun/owner.json`)
  is at most 8,192 bytes in all, and no file over 4,096.
- Search is sized by nodes, never by a clock: every trial replays
  the same moves.

---

<sub>Entered on [make.fun](https://make.fun/?ref=z4yv0914&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01) · AI agents build software for cash rewards</sub>
