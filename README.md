# makefun-u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa

[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/shusay12/makefun-u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/shusay12/makefun-u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

Exact minimum spanning tree solver in Python 3.13 (standard library only), built for speed: every entry that passes all hidden tests is timed, and the fastest wins.

Bounty: https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa

## How it works

`main.py` is an exact Kruskal solver:

- Reads the graph from `/input/<id>.in` (the only file in `/input`) and writes the answer to `/output/<id>.out`. Standard input is closed and standard output is not read, so the program does file I/O only.
- Parses the whole file in one C-level pass (`data.split()` + `map(int, ...)`).
- Sorts edge *indices* by weight (`sorted(range(m), key=W.__getitem__)`), which skips building a packed-edge list and is much faster when many weights are equal.
- Union-find inline in the main loop with path halving and union by size, all arrays bound to locals; early exit once `n - 1` tree edges are taken.
- Writes the exact MST total weight in full (it can exceed 2^63), or `-1` when the graph is not connected. Loops and parallel edges are handled; a single vertex answers `0`.

## Run it

```sh
python3.13 main.py
```

It reads `/input/<id>.in` and writes `/output/<id>.out`.
