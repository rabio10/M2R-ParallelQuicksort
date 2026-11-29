# Exploration :
+ first local run of the existing test script => parallel is consistently slower up to array size 1M 
+ multiple runs of the same algorithm and the same array size don't always give the same value
+ check memory usage, as part of evaluating which algo is better
+ closer look at the reproducibility of runs

# Hypotheses :
1. does parallel outperform the others at large array sizes ? 
2. how reproducible is the experiment ?
3. can memory usage be correlated with the time taken by the algo on each run ?
4. measurements on my system (WSL) are probably not that accurate, or the distribution can have a large standard deviation due to a large variation of results.

# things done to verify :
+ edit the experimental protocol : run each algorithm on its own in a different order and with a wait time between each run, instead of running them always in the same order
+ edit the test script by adding memory measurement.
	+ measure the extra memory used by the algo by subtracting the size of the array in memory, to only see the extra memory left.
+ make graphs of the distributions of values, inspired by the course
	+ for each algo, choose an array size + a number of repetitions
	+ shuffle all the runs of all algorithms
	+ measure time using another source (to solve consistency issues on WSL)
+ make sequence plots and lag plots to verify the independence of executions (needed to use the CLT)

# findings : 
+ even after editing the protocol, you can't reproduce the exact same result (time), and you can't get rid of aberrant points due to how the system works (WSL)
+ memory : 
	+ sequential is good at keeping memory usage stable whatever the array size
	+ parallel has the same memory stability but allocates more memory since it uses multiple threads 
	+ builtin grows a lot in memory
+ distribution : 
	+ builtin is the one with the smallest std
	+ parallel has the largest std, but the same mean as sequential
	+ at other sizes (100, 1k, 1M, 10M, 150 runs each, all shuffled together) :
        	+ the bigger the array, the closer to normal : at 10M all three are normal
        	+ at 100 and 1k, sequential and builtin have a tight middle but a long tail of slow runs
+ sequence plots :
	+ flat at every size, no drift or warm-up during the sitting
	+ slow runs come in short bursts that hit several algorithms at the same moment => it's the machine, not the algorithm
+ lag plots :
	+ clouds with no shape, the correlation between a run and the next one is close to 0
	+ => runs are independent and identically distributed, so the CLT applies and we can compare algorithms with confidence intervals on the means  


# conclusion : (answers to the hypotheses)
1. yes, but only for big arrays, and not by much : parallel is the fastest at 10M (8% faster than sequential, 13% than builtin), equal to sequential at 5M, and slower below that (20% slower at 1M)
	+ => on my machine parallel overtakes sequential somewhere between 5M and 10M
	+ at small sizes (100, 1k) parallel is ~1000x slower, probably because the cost of creating threads is much bigger than the sort itself

2. a single run is not reproducible : same algo + same size gives different times, but a test of multiple runs has independent and identically distributed values, so the means with confidence intervals are reliable

3. no : memory is almost the same from one run to another while times vary, so memory can't explain the variation of the times

4. measurements on WSL: 
	+ partly true : gettimeofday gave negative times (clock adjusted by WSL), fixed with CLOCK_MONOTONIC
	+ at big sizes the spread is small (std ~1-2% of the mean), so measurements are usable
	+ at small sizes (a few µs) a single run is unreliable, any system interruption can make it up to 20x slower



