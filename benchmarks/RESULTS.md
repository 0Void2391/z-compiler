# Z benchmark results

Generated on `2026-12-14T20:38:24Z` from commit `a36a272` (`Merge pull request #221 from the-big-zed/feat/benchmark-suite`) on branch `main`.

Positive `Z vs C` means Z is faster. The headline uses the fastest run of each binary. The target is a geometric mean of at least 1.20x across the suite.

## Summary

| Metric | Value |
| --- | ---: |
| Cases | 10 |
| Geometric mean speedup (best) | 1.154x |
| Median case speedup (best) | 1.000x |
| Geometric mean speedup (median) | 1.153x |
| Z faster | 7 |
| C faster | 3 |
| Ties | 0 |
| Total C best | 2028.586 ms |
| Total Z best | 2004.461 ms |
| Highest C RSD | 28.95% (string_concat) |
| Highest Z RSD | 29.03% (string_concat) |

Run-to-run variance above 5%: `collatz`, `string_concat`. Treat those speedups as indicative and rerun on an idle machine.

## Categories

| Category | Cases | Geometric mean (best) | Geometric mean (median) |
| --- | ---: | ---: | ---: |
| alias | 1 | 1.000x | 1.000x |
| allocation | 1 | 4.202x | 4.155x |
| compute | 7 | 1.000x | 1.000x |
| strings | 1 | 1.001x | 1.000x |

## Results

| Benchmark | Category | C best (ms) | Z best (ms) | Z vs C | C median (ms) | Z median (ms) | C RSD | Z RSD |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| fibonacci | compute | 164.309 | 164.358 | -0.0% | 164.425 | 164.405 | 0.03% | 0.02% |
| collatz | compute | 114.191 | 114.168 | +0.0% | 114.217 | 114.244 | 17.01% | 16.97% |
| pi | compute | 114.123 | 114.175 | -0.0% | 114.206 | 114.212 | 0.03% | 0.02% |
| primes | compute | 1115.899 | 1115.874 | +0.0% | 1115.989 | 1116.019 | 0.02% | 0.02% |
| ackermann | compute | 64.032 | 64.028 | +0.0% | 64.050 | 64.053 | 0.05% | 0.04% |
| mandelbrot | compute | 114.169 | 114.185 | -0.0% | 114.223 | 114.233 | 0.02% | 0.02% |
| hash | compute | 214.371 | 214.364 | +0.0% | 214.424 | 214.419 | 0.01% | 0.01% |
| alias | alias | 64.001 | 63.998 | +0.0% | 64.063 | 64.034 | 0.05% | 0.03% |
| alloc_churn | allocation | 31.705 | 7.545 | +76.2% | 31.758 | 7.643 | 0.19% | 0.97% |
| string_concat | strings | 31.787 | 31.765 | +0.1% | 31.858 | 31.865 | 28.95% | 29.03% |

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
| CPU | AMD EPYC 9V74 80-Core Processor |
| Cores | 4 |
| Affinity | [0, 1, 2, 3] |
| CPU governor | unavailable |
| Load average | [1.15, 0.7, 0.29] |
| Clang | Ubuntu clang version 22.1.2 (1ubuntu1) |
| opt | Ubuntu LLVM version 22.1.2 |
| Java | openjdk version "21.0.13.1" 2026-11-17 LTS |
| Working tree | clean |

## Reproduce

```sh
python3 benchmarks/bench.py --runs 10 --warmup 2
```
