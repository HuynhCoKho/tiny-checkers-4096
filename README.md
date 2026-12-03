# tiny-checkers-4096

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/HuynhCoKho/tiny-checkers-4096/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/HuynhCoKho/tiny-checkers-4096/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A self-contained Python English-draughts engine. Bitboard move generation,
iterative deepening, principal-variation alpha-beta search, transposition
bounds, capture quiescence, history ordering and conservative late-move
reductions. Evaluation balances material, promotion, back-row guards,
central control and king pursuit in sparse endings.

Search uses a deterministic node reserve per game, never a wall clock or
the environment's remaining time. Compulsory captures, complete multi-jumps,
promotion stopping a jump, the forty-ply capture clock and the 400-ply cap
follow this bounty's rules. No model calls, dependencies or external data.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

Python 3.13 standard library. `main.py` contains the complete engine and
its tables. Its readable development source is packed with the official
Make.fun compressor; the source accompanies the private build transcript.
It never loads another repository file at runtime.

Move generation was compared with 4,000 positions using the official kit's
rules. Integration tests used the unchanged official HTTP environment and
scorer. These local checks do not assert a leaderboard score or reward.

Licensed under 0BSD.

---

<sub>Entered on [make.fun](https://make.fun/?ref=9qbbt228&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
