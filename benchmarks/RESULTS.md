# Z benchmark results

Generated on `2026-12-07T14:57:40Z` from commit `a36a272` (`Merge pull request #221 from the-big-zed/feat/benchmark-suite`) on branch `main`.

Positive `Z vs C` means Z is faster. The headline uses the fastest run of each binary. The target is a geometric mean of at least 1.20x across the suite.

## Summary

| Metric | Value |
| --- | ---: |
| Cases | 10 |
| Geometric mean speedup (best) | 1.141x |
| Median case speedup (best) | 1.001x |
| Geometric mean speedup (median) | 1.143x |
| Z faster | 8 |
| C faster | 2 |
| Ties | 0 |
| Total C best | 1760.434 ms |
| Total Z best | 1701.969 ms |
| Highest C RSD | 29.37% (alloc_churn) |
| Highest Z RSD | 2.77% (primes) |

Run-to-run variance above 5%: `alloc_churn`. Treat those speedups as indicative and rerun on an idle machine.

## Categories

| Category | Cases | Geometric mean (best) | Geometric mean (median) |
| --- | ---: | ---: | ---: |
| alias | 1 | 1.001x | 1.000x |
| allocation | 1 | 2.083x | 2.088x |
| compute | 7 | 1.087x | 1.090x |
| strings | 1 | 1.005x | 1.001x |

## Results

| Benchmark | Category | C best (ms) | Z best (ms) | Z vs C | C median (ms) | Z median (ms) | C RSD | Z RSD |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| fibonacci | compute | 113.983 | 114.024 | -0.0% | 114.157 | 114.166 | 0.06% | 0.05% |
| collatz | compute | 114.026 | 114.014 | +0.0% | 114.109 | 114.159 | 0.04% | 0.05% |
| pi | compute | 113.898 | 63.792 | +44.0% | 114.102 | 64.027 | 0.09% | 0.18% |
| primes | compute | 915.170 | 915.179 | -0.0% | 940.289 | 915.317 | 3.71% | 2.77% |
| ackermann | compute | 114.051 | 114.005 | +0.0% | 114.113 | 114.137 | 0.08% | 0.09% |
| mandelbrot | compute | 114.063 | 113.956 | +0.1% | 114.167 | 114.185 | 0.05% | 0.07% |
| hash | compute | 164.178 | 164.176 | +0.0% | 164.227 | 164.228 | 0.02% | 0.01% |
| alias | alias | 63.799 | 63.756 | +0.1% | 63.904 | 63.928 | 0.14% | 0.16% |
| alloc_churn | allocation | 15.477 | 7.431 | +52.0% | 15.580 | 7.463 | 29.37% | 0.54% |
| string_concat | strings | 31.789 | 31.637 | +0.5% | 31.892 | 31.872 | 0.19% | 0.32% |

`best` is the fastest timed run and is the headline comparison. `median` and RSD show how stable the sample is.

## Method

- C flags: `-O3 -march=native -flto -funroll-loops -mtune=native -std=c17 -fno-builtin`.
- Z pipeline: `opt -O3 -mcpu=native; clang -O3 -flto -march=native -funroll-loops -mtune=native`.
- Warmup runs per binary: 2.
- Timed runs per binary: 10.
- Pinning: CPU 0.
- Statistics: best-of-N and median wall-clock time, plus relative standard deviation; interleaved execution.
- Correctness: both binaries must exit successfully and print the same result before timing.

## Environment

| Field | Value |
| --- | --- |
| OS | Ubuntu 26.04.1 LTS |
| Kernel | 7.0.0-1020-azure |
| CPU | AMD EPYC 9V45 96-Core Processor |
| Cores | 4 |
| Affinity | [0, 1, 2, 3] |
| CPU governor | unavailable |
| Load average | [0.62, 0.22, 0.08] |
| Clang | Ubuntu clang version 22.1.2 (1ubuntu1) |
| opt | Ubuntu LLVM version 22.1.2 |
| Java | openjdk version "21.0.13.1" 2026-11-17 LTS |
| Working tree | clean |

## Reproduce

```sh
python3 benchmarks/bench.py --runs 10 --warmup 2
```
