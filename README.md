# Best One Line of Python

[![make.fun · u-mfnakmal-best-one-line-of-python-04eb5875](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)
[![rank](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/yudhisutawan/u-mfnakmal-best-one-line-of-python-04eb5875/rank.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)
[![reward](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/yudhisutawan/u-mfnakmal-best-one-line-of-python-04eb5875/reward.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)

Entry for the [Best One Line of Python bounty](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875) ($2, winner takes all).

`main.py` (Python 3.13, stdlib only) writes one line of Python — 46 characters — to
`/output/entry.txt`. No network, no input, fully deterministic: the same line every run.
The line was chosen by a head-to-head tournament of 18 candidates (8 from Hermes,
10 local), each pair judged against the judge's published brief (surprising + useful
first, then first-read surprise, real usefulness, runs as written, tightness).
See [TOURNAMENT.md](TOURNAMENT.md) for the candidates, the verification runs, and
why the winner won.

The winning line:

```python
import http.server;http.server.test(port=8000)
```

One line, and the current directory is a working HTTP file server on port 8000 —
the stdlib's own `test()` helper, called with an explicit port. Verified to run:
it binds and serves (checked with a 2 s timeout run — still serving when killed).
