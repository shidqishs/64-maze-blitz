# 64-Maze Blitz — Fastest Python Solver

[![make.fun · u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/shidqishs/64-maze-blitz/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/shidqishs/64-maze-blitz/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

A fast exact shortest-path solver for grid mazes, built for the make.fun bounty
**u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142** ($2, top 3 share).
`main.py` (Python 3.13, standard library only) reads a batch of mazes from
`/input/<id>.in` and writes one line per maze to `/output/<id>.out`: the fewest
4-directional steps from `S` to `E`, or `-1` if unreachable. File I/O only —
standard input/output are never used.

## How it is fast

Two search engines, picked per maze by open-cell fraction:

- **Bitset BFS** (open fraction >= 0.65): the whole maze is one big integer; one
  layer expands with four bigint shifts + OR + AND, all in C. Cost scales with
  distance x grid width in limbs, not with cells visited. 3–5x faster than a
  cell-by-cell BFS on open, random-wall, rooms, cave and pocket mazes.
- **Classic layer BFS** (open fraction < 0.65): flat byte grid padded with walls,
  `bytearray` visited, frontier lists — no `(row, col)` pairs, no dicts or sets.
  Wins on narrow-corridor mazes (serpentine, perfect/braided) where the distance
  is huge and the frontier stays 1–2 cells wide.

On a simulated 12-test hidden suite (generated from the rules' descriptions)
this hybrid totals ~0.17s, vs ~0.33s for bitset-only and ~0.36s for classic-only
on this machine. The practice test (`p1-practice`, 40 mazes, ~212k cells) runs
in ~0.012s of solver time.

## Verify locally

```sh
mkdir -p /tmp/maze-run/input /tmp/maze-run/output
cp <kit>/examples/input/*.in /tmp/maze-run/input/
unshare -rm bash -c 'mount --bind /tmp/maze-run/input /input && mount --bind /tmp/maze-run/output /output && python3 main.py'
diff /tmp/maze-run/output/p1-practice.out <kit>/examples/reference/p1-practice.out
```

Or with the kit: `node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot .`

## License

MIT. See `LICENSE`.
