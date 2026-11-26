## Speed up patch

- Speed up assess about 200x without changing its output
    - [github.com/terrillmoore/NIST-Statistical-Test-Suite/pull/18](https://github.com/terrillmoore/NIST-Statistical-Test-Suite/pull/18)
    - [github.com/AndreiBalan-dev/NIST-Statistical-Test-Suite](https://github.com/AndreiBalan-dev/NIST-Statistical-Test-Suite/tree/speed-up-assess)

This makes `assess` a lot faster without changing a single byte of what it writes under `experiments/AlgorithmTesting/` for valid input.

CPU time (user + sys), median of 3 runs, i7-13700K, gcc 14.2, Debian trixie:

| run | current build | this branch | speedup |
|---|---|---|---|
| all 15 tests, defaults, binary input, n=1M, 3 streams | 7.30 s | 33 ms | 220x |
| all 15 tests, block sizes M=1K, m=10, m=10, m=8, m=14, M=1K, binary, n=1MiB, 2 streams | 6.77 s | 29 ms | 234x |
| tests 1-6, 9, 10, 12, 13, binary, n=1M, 70 streams | 6.33 s | 36 ms | 177x |
| all 15 tests, defaults, ASCII input, n=1MB, 3 streams | 7.35 s | 36 ms | 203x |

The current makefile passes no optimization flag. Against the same sources built with `-O2` the gain is about 90x on these runs.

### What changed

- Each stream is kept as packed 64-bit words. The binary reader loads a whole stream with one `fread`; the ASCII reader parses a buffer instead of calling `fscanf` once per bit.
- Frequency, BlockFrequency and Runs count with popcounts, and LongestRunOfOnes scans 64 bits at a time. CumulativeSums and both RandomExcursions tests share one pass over the random walk.
- Rank computes GF(2) ranks on packed rows. The old elimination always returns the true rank (the argument is in a comment in `matrix.c`), so the counts are the same.
- NonOverlappingTemplate, Serial and ApproximateEntropy build one histogram of m-bit windows per stream. The template file is read once per run, with the same `fseek` skipping as before.
- LinearComplexity runs Berlekamp-Massey bit-sliced over 64 blocks at a time.
- The FFT keeps smallft's arithmetic for every element but does each radix-5 stage in one sweep and handles two groups per pass, so the spectrum is bit-identical. Setup (factors, twiddles, buffers) happens once per run.
- The post-processing reads each `results.txt` once instead of once per sub-test.
- The makefile builds with `-O3` and lists the headers each object depends on.

Every floating-point value that ends up in an output file is computed with the original expressions in the original order, so the p-values print the same. No `-ffast-math`, no `-march`, no threads.

### Testing

I compared every output file of this branch with the current build on more than 1,500 runs: each test alone, in groups and all 15 together, binary and ASCII input (NIST-style lines, one long line, tabs, CRLF), n from 100 to 2.1 million bits, 1 to 20 streams, and every parameter value in the usual ranges, on input from `/dev/urandom`, weak generators (LCGs, a 16-bit LFSR, MT19937, a biased source), compressed files, executables and the NIST sample data. All identical. valgrind reports no errors; the old FFT code read one double past its buffer for even n, and that read is gone. Built-in generators 1-5 give the same files as before (the SHA-1 generator's output already differs between two runs of the current build).

### Behaviour that does change

Only on input the current code cannot handle:

- An ASCII file shorter than n x N no longer aborts with a double free; it prints the same "insufficient data" message and stops.
- RandomExcursions no longer writes past its cycle array when a stream has too many cycles.
- When a test writes fewer p-values than expected (for example Universal with n < 387,840), the final report no longer reads an uninitialised value.
- Characters other than 0 and 1 in ASCII input are skipped. The old reader repeated the previous bit for letters and counted 2-9 as ones.
- Serial and ApproximateEntropy print "Insufficient memory" at slightly different block sizes above 26.

`setup.sh` says you would like to keep the NIST sources pristine for now. If you prefer, I can move this into a separate directory (for example `sts-fast/`) and leave `sts/` untouched.

