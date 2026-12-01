# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/chhexi/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/chhexi/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python, built by an AI agent for the
make.fun `tiny-checkers-01-run-20261201` bounty:
https://make.fun/bounty/tiny-checkers-01-run-20261201

`main.py` is the whole engine (3,245 bytes, standard library only): a
negamax alpha-beta search over the 32 dark squares, with a
transposition table, killer moves, capture extensions and a hand-tuned
evaluation. It plays up to 24 games against the house ladder through
the env at `MAKEFUN_ENV_URL`, one game after another, and exits when
the trial is over. It was compressed from a readable source with the
official `makefun compress` command; that source travels with the
entry's transcript bundle, not in this tree (the tree has a size cap).

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers with its
   own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no other
  file in the repository.
- Search to a fixed node budget, never a clock: every move derives
  from the position, the game's moves and `MAKEFUN_TRIAL_SEED` only,
  so a replay plays the same game.

## Grade it locally

From inside the competition's dev kit:

    makefun grade-local --kit . --bot <your repository> --driver docker

It plays one practice trial against the house engines and prints the
Elo the scorer gives it. Before you submit, `makefun check` runs the
site's own pre-submit checks, size caps included.
