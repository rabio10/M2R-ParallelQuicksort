## 2026-10-18

**Author:** Rabii Abouaissa

- Ran the benchmark from `journal.org` on WSL2 (Ubuntu 24.04, Intel i5-12450H, 12 CPUs): sizes 100 to 1M, 5 runs each. Results in `data/Rabii_2026-10-18/`.
- Analysed the results in a Jupyter notebook (`analysis.ipynb`) instead of R/gnuplot, because of familiarity with Python. Plotted on log-log axes, so small sizes don't collapse near zero as in the `journal.org` plot.
- Extended the benchmark to 2M, 5M and 10M (`scripts/run_benchmarking.sh`) and ran it twice. Results in `data/Rabii_2026-10-19/`.

Conclusions:

- Parallel is slower than sequential up to 1M, contrary to `journal.org` (faster above ~400k), maybe because of hardware/software differences. It only catches up at 5M.
- Each run had one aberrant measurement, at a different size each time, so the experiment is hard to reproduce.
- and the parallel algorithm doesn't seem to be the best after the 1M threshold. Not sure if there's an issue with the implementation of the experimental setup (WSL). needs more investigation.


## 2026-10-18: Sequential vs parallel threshold
**Author:** Yassine OUAHMANE

Goal: find the array size from which parallel beats sequential on my laptop (i7-1185G7, 4 cores / 8 threads).

- Wrote `scripts/run_threshold_benchmark.sh`: 26 sizes from 100 to 10M, 20 runs each, in random order. Data in `data/yassine-HP-EliteBook-840-G8-Notebook-PC_2026-10-18/`.
- Analysis in `analysis_yassine.ipynb` (part 1).

Conclusions:

- Sequential is much faster for small arrays, because parallel always creates about 2000 threads.
- The threshold is around **400k to 600k elements**. From 1M, parallel wins almost every run.
- But the gain is small: about 1.3x at 10M.
- Next: try bigger arrays, `-O2` and a smaller `THREAD_LEVEL`.

## 2026-10-21: meeting and discussion
**Author:** Rabii Abouaissa

after a meeting with Yassine, we discussed the results of the threshold benchmark. We agreed that the parallel algorithm is not as efficient as expected for small input sizes, but the break-even point is different for each one of us.

so the next step for us is expanding the analysis in two directions : 
1. expand the comparison between the algorithms to larger input sizes, to see if the parallel algorithm starts to outperform the sequential one at even larger input sizes.
2. add another dimension to the analysis, by comparing the performance of the algorithmsin terms of memory usage, to see if the parallel algorithm is more memory efficient than the sequential one.  

## 2026-10-21: one algorithm per process, memory usage
**Author:** Rabii Abouaissa

- Checked if running the three algorithms one after the other in the same process biases the times: made a copy of the program (`src/parallelQuicksort_order_diff.c`) that runs only the algorithm given as 2nd argument, and ran each one in its own process, with 1 s of sleep between runs (`scripts/run_benchmarking_one_at_a_time.sh`).
- Measured the peak memory (max RSS, with `/usr/bin/time`) of each algorithm run alone, same sizes, 5 runs each (`scripts/run_memory_benchmark.sh`).
- Results in `data/Rabii_2026-10-21/`, analysis in `analysis_rabii.ipynb`.

Conclusions:

- Running each algorithm alone gives the same times as before, so we continue with the original program.
- One run printed a negative time: the clock went backwards during the run (the program uses `gettimeofday`, the wall clock, which WSL can adjust). The aberrant points are all too short, so they might come from this.
- Memory is very stable from one run to another, unlike the times.
- Sequential uses nothing more than the two arrays. Parallel adds ~6–8 MB for the threads whatever the size (a lot for small arrays, +4% at 10M). Built-in adds one more copy of the array (~76 MB at 10M).
- So the parallel algorithm is not more memory efficient than the sequential one, but its extra memory doesn't grow with the size.

## 2026-10-22: very big arrays
**Author:** Yassine OUAHMANE

After the meeting: does parallel get much better with very big arrays?

- Wrote `scripts/run_large_benchmark.sh`: 10M, 20M, 50M, 100M, 200M, 5 runs each, random order. I stopped at 200M (about 5 GB of memory). Data in `data/yassine-HP-EliteBook-840-G8-Notebook-PC_2026-10-22/`.
- Analysis in `analysis_yassine.ipynb` (part 2).

Conclusions:

- Parallel is the fastest at every size, but the speed-up stops at about 1.3x to 1.45x against sequential. Bigger arrays don't fix it, so the limit is probably the code.
- One run "took" 2390 s: the laptop went to sleep (on battery) and `gettimeofday` counted the sleep. I removed it.
- Lesson: plug the charger and disable sleep before a long benchmark, and measure with `CLOCK_MONOTONIC`.

## 2026-11-10: distribution of the run times
**Author:** Rabii Abouaissa

- Moved from observation to a designed experiment (course: replication + randomization). Many runs per algorithm at fixed sizes, each run in its own process, all runs in random order.
- `src/parallelQuicksort_order_diff.c` now measures with `clock_gettime(CLOCK_MONOTONIC)` instead of `gettimeofday`, so WSL clock adjustments can't give negative times. It prints 9 decimals, because a sort of 100 elements takes ~6 µs.
- New script `scripts/run_distribution_benchmark.sh` (`SIZES`, `REPS`). It also saves the machine environment.
- Ran it 3 times from the repo root. Data in `data/Rabii_2026-11-10/`.
  - `./scripts/run_distribution_benchmark.sh`: 5M, 30 runs per algorithm (`distribution_1253.csv`).
  - `REPS=100 ./scripts/run_distribution_benchmark.sh`: 5M, 100 runs per algorithm (`distribution_1306.csv`).
  - `SIZES="100 1000 1000000 10000000" REPS=150 ./scripts/run_distribution_benchmark.sh`: 150 runs per algorithm and size, all shuffled together (`distribution_1422.csv`).
- Analysis in `analysis_rabii.ipynb`: histograms, normal probability plots, sequence and lag plots, 95% confidence intervals of the means and of the differences between algorithms.

Conclusions:

- The bigger the array, the closer the times are to normal. At 10M all three are close to normal. At 100 and 1000 a few runs are up to 20 times slower than the others.
- Sequence plots are flat and lag plots have no shape, so the runs are independent and identically distributed and the CLT applies to the means.
- The two 5M sittings differ. The slow start and the slow Built-in runs of the first one were gone in the second.
- Fastest algorithm at 95% confidence: Built-in or Sequential at 100 (no significant difference), Built-in at 1000, Sequential at 1M (Parallel 20% slower), Parallel at 10M (8% faster than Sequential). Parallel and Sequential are equal at 5M, so on this machine Parallel overtakes Sequential between 5M and 10M.


## 2026-11-29: 
Rabii and Yassine

We met to organize the work and we agreed to make a takeaway document of our analyses to compare our results since we are using two different machines with different setups.

## 2026-11-29: distribution of runs and quick profile
**Author:** Yassine OUAHMANE

- Looked at the distribution of the 20 runs at 1000, 1M and 10M (data from 10-18, notebook section 6). At 1000 a few runs are much slower; at 10M the times are close to normal. So the bigger the array, the more stable the times.
- The speed-up stays at about 1.4x, so I profiled the program with `strace` at 5M (`data/yassine-HP-EliteBook-840-G8-Notebook-PC_2026-11-29/strace_5M.txt`). Most of the system calls are `futex` (about 17 800 calls for about 1 900 threads), so the threads wait on a lock, probably `rand()` in `partition`.
- I looked it up on [Stack Overflow](https://stackoverflow.com/questions/29135158/should-i-use-rand-or-rand-r): `rand()` has one hidden state for the whole program, protected by a lock, so only one thread can use it at a time. `rand_r()` takes its own seed, so each thread can have its own and there is no lock.

Conclusions:

- The bigger the array, the more stable the times.
- The small speed-up probably comes from the threads waiting on the `rand()` lock, not from the size of the arrays.
- Next: replace `rand()` with `rand_r()` (one seed per thread) and measure again. If the speed-up goes up, the lock was the problem.
