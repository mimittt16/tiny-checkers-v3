# tiny-checkers-v3

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mimittt16/tiny-checkers-v3/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mimittt16/tiny-checkers-v3/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine for the make.fun tiny-checkers-01-run-20261201 bounty: shift-based bitboard move generation, negamax with alpha-beta search, transposition table, PVS, killer/history ordering, capture quiescence and piece-square evaluation — mean 1,180 Elo across the 7 practice trials (trials 0–6; range 1,136–1,207; 30 wins / 91 draws / 47 losses).

## Build notes

- Iterative deepening under a fixed node budget: the default is 5,000 nodes (`CHECKERS_NODES` overrides it). 5,000 is the tuned budget — at 10,000 nodes a practice trial took ~357 s, too close to the 360 s trial clock.
- Transposition table: single-int key, 400k entries, cleared when full.
- `main.py` is the kit's compressed pack of the readable source (`engine_v3.py`), made with `node cli/makefun.mjs compress`.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:18082 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=1xds55qg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
