# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ayvanial-hash/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ayvanial-hash/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A competitive English-draughts (checkers) engine squeezed into under 4096 bytes of Python 3 stdlib, written for the make.fun tiny-checkers bounty. The board logic ships as a base85+zlib compressed payload that unpacks itself at startup; the whole file stays inside the byte budget. It runs an alpha-beta search with iterative deepening under an adaptive node budget that scales down as the game lengthens, returns forced moves instantly, avoids repetition-induced draws with a position-hash penalty, and plays a conversion-oriented endgame (king distance, trade-when-ahead) so leads actually finish.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=QUEENBASE&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
