# Exploration :
+ first run of the benchmark on my laptop (i7-1185G7, 4 cores / 8 threads) => parallel is very slow for small arrays, faster for big ones
+ the parallel time is almost the same for all small sizes (a few ms) => looks like a fixed cost
+ even at 10M, parallel is only about 1.3x faster than sequential, with 4 cores

# Hypotheses :
1. from which array size is parallel faster than sequential on my machine ?
2. does parallel get much better with very big arrays ?
3. are the runs stable on my laptop ?
4. why is the speed-up so small ?

# things done to verify :
+ new script `run_threshold_benchmark.sh` : 26 sizes from 100 to 10M, 20 runs each, in random order
+ plots : raw times (log scale), time per element, speed-up per run, boxplots around the crossing, % of runs won by parallel
+ new script `run_large_benchmark.sh` : 10M to 200M, 5 runs each, in random order
+ sequence plot at 1M to check if the times drift during the benchmark
+ histograms and normal probability plots at 1k, 1M and 10M, inspired by the course
+ profile of the program with `strace` at 5M to see what the threads are doing

# findings :
+ small arrays : sequential is about 130x faster at 1k, because parallel always creates about 2000 threads
+ time per element :
	+ sequential and builtin go up slowly (log n)
	+ parallel goes down (the thread cost is shared by more elements), then stays flat at about 200 ns
+ speed-up :
	+ below 250k sequential wins every run
	+ at 400k and 630k each one wins about half of the runs
	+ from 1M parallel wins almost every run
+ very big arrays : parallel is the fastest in all runs, but the speed-up stops at about 1.3x to 1.45x
+ one run took 2390 s : the laptop went to sleep and `gettimeofday` counted it => removed
+ sequence plot : flat, no drift during the benchmark
+ distribution : at 1k a few runs are much slower, at 10M the times are close to normal
+ profile : most system calls are `futex` (about 17 800 calls for about 1 900 threads) => threads waiting on a lock, probably `rand()` in `partition`
+ on [Stack Overflow](https://stackoverflow.com/questions/29135158/should-i-use-rand-or-rand-r) : `rand()` has one lock for the whole program, `rand_r()` has one seed per thread and no lock


# conclusion : (answers to the hypotheses)
1. around 400k to 600k elements. From 1M parallel is faster almost every time.

2. no : the speed-up stops at about 1.45x, even at 200M. Bigger arrays don't fix it.

3. yes for big arrays : no drift, and at 10M the times are close to normal. At small sizes a few runs are much slower.
	+ lesson : plug the charger, disable sleep, and use `CLOCK_MONOTONIC` instead of `gettimeofday`

4. probably the code, not the machine :
	+ threads wait on the `rand()` lock
	+ about 2000 threads for 8 hardware threads
