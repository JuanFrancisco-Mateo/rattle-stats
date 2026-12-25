# rattle-stats

**Numeric statistics from stdin — one 195 KB static Linux binary, written in Rattle.**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

`rattle-stats` reads whitespace-separated integers from standard input and prints
`count`, `sum`, `min`, `max` and `mean`. It is written in
[Rattle](https://github.com/anthropics/rattle) — Anthropic's Rust-like systems
language with machine-checked safety (research preview, Dec 2026) — and built
with Rattle's own `rattle_binary` rule.

## Usage

```
$ echo "3 1 4 1 5 9 2 6" | stats
count	8
sum	31
min	1
max	9
mean	3.8750
```

- Non-integer tokens are reported on stderr and the exit code is 1.
- Empty input prints `count	0`.
- Output is tab-separated (`key<TAB>value`), one line per statistic.

A prebuilt x86-64 Linux binary is attached to each release, or build it
yourself below.

## Performance

Input: `seq 1 2000000` (2 million integers, 14.9 MB). Measured on a Ryzen 7
5700X, WSL2 Ubuntu 24.04, Python 3.12.

| tool | wall time | max RSS |
|---|---:|---:|
| `rattle-stats` | **0.05 s** (~300 MB/s) | 29 MB |
| Python one-liner (`sys.stdin.buffer.read().split()`) | 0.46 s | 213 MB |
| binary size | **195 KB** | — |

## Verified?

This crate is written in Rattle's *Rust dialect* (`#![dialect(Rust)]`):
ownership, borrow checking, and no undefined behaviour by default. No contracts
or proofs are written by hand here, yet the build still runs the compiler's
theorem and verdict steps — a passing `bazel build` means the compiler's
checker accepted it. (Rattle's plain language also lets you write `requires` /
`ensures` contracts and proofs in AnTT; that is where full functional
correctness comes in — not used in this small tool yet.)

Rattle itself is a research preview: unaudited, not maintained upstream and
with no production guarantees. See the
[Rattle threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md).
This project is not affiliated with Anthropic.

## Build

Requirements: x86-64 Linux with AVX2 (WSL2 works), ~16 GB RAM for this crate,
and [Bazelisk](https://github.com/bazelbuild/bazelisk) available as `bazel`.
Rattle itself is **not** installed by this repo: bootstrap it first
(4–6 hours on 12 cores / 32 GiB RAM; see the Rattle README):

```bash
git clone https://github.com/anthropics/rattle
cd rattle/rattle
./bootstrap.sh
```

Then, with this repository checked out **next to** the `rattle` directory
(`../rattle/rattle` is what `MODULE.bazel` overrides; edit it if your layout
differs):

```bash
ulimit -n 1048576
bazel build --jobs=4 //:stats
bazel-bin/stats
```

The build produces `bazel-bin/stats`; copy it anywhere. The build checks the
crate with Rattle's checker (`Checking the theorem of //:stats` and the verdict
step) and links against the freshly bootstrapped compiler.

For a rebuild without checking proofs — much faster, no guarantees — set
`proved = False` in `BUILD.bazel`.

## Layout

```
BUILD.bazel      rattle_binary(name = "stats", deps = ["@rattle//library/std"])
MODULE.bazel     points at the Rattle checkout + rules_rust toolchain
src/main.rt      the program (Rust dialect)
```

## License

MIT © 2026 the rattle-stats contributors. See [LICENSE](LICENSE).
