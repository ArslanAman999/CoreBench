# CoreBench

**Parallel matrix multiplication and merge sort in C on Linux**  
University of Central Punjab · CSCS3551 Operating Systems Lab · Project 5

How much faster can four workers multiply two matrices or sort five million integers? CoreBench runs the same input in three modes: a single serial worker, forked processes and POSIX threads. It reports elapsed time and checks every parallel output element against the serial result.

## Build and run

Use a Linux terminal with GCC, Make and Python 3. GitHub Codespaces works from a Windows laptop. From the directory containing the `Makefile`, run:

```bash
make
./bench cpus
./bench matrix --example --mode all --trace --dump
```

The built-in 2 × 2 example produces `values 19 22 43 50`. With `--trace`, process workers show distinct process IDs. Thread workers share a process ID and have distinct thread IDs. Each trace also shows the CPU that ran the worker.

<details>
<summary>Running a checkout that only contains the shared and process modules?</summary>

The commands above use the complete project. While the modules are being merged, run these checks from the repository root:

```bash
gcc -D_GNU_SOURCE -std=c11 -Wall -Wextra -Werror -O2 -pthread -Isrc \
  tests/test_serial.c src/kernels.c src/common.c -o /tmp/corebench-serial
/tmp/corebench-serial
python3 tests/test_process.py
```

</details>

## How the three modes work

| Mode | Matrix multiplication | Merge sort |
| --- | --- | --- |
| `serial` | One worker computes all output rows using a transposed second matrix. | One worker sorts the array and supplies the reference result. |
| `process` | Each child computes a block of rows and sends the values back to the parent through its pipe. | Children return sorted chunks through pipes. The parent merges neighboring chunks in rounds. |
| `thread` | Each thread writes to its own output rows. A mutex protects the shared progress counter. | Threads sort disjoint chunks in shared memory. The coordinator synchronizes the workers and merges the completed chunks. |

Workers are pinned to CPUs from the affinity mask available to the program. Use `./bench cpus` to see that list. Omit `--workers` to let CoreBench choose a count that fits the workload and the available CPUs.

## Watch the workers

**Matrix multiplication.** Run both commands to compare an 8 × 8 output grid. Each color identifies a worker’s rows. When a block finishes, a diagonal sweep reveals its values. The order can change between runs.

```bash
./bench matrix --size 8 --workers 4 --mode process --animate
./bench matrix --size 8 --workers 4 --mode thread --animate
```

**Merge sort.** In the 12-number example, four workers each sort three numbers. Watch the first merge round turn four sorted chunks into two, then follow the final merge into one sorted array.

```bash
./bench sort --example --workers 4 --mode thread --animate
```

```text
sorted 2 3 7 7 14 16 19 24 29 31 38 42
result mode=thread workers=4 verification=pass
```

The animations replay completed work at a readable pace. Run without `--animate` to measure performance.

## Benchmark results

Four-worker results from the included Linux run, using GCC 14.2, nine available CPUs and seed 42. Times are medians of three runs. Each speedup uses the serial median for the same workload.

| Workload | Serial | Processes | Threads | Process speedup | Thread speedup |
| --- | ---: | ---: | ---: | ---: | ---: |
| 200 × 200 matrix | 2.99 ms | 2.09 ms | 2.42 ms | 1.43× | 1.24× |
| 400 × 400 matrix | 21.56 ms | 13.00 ms | 9.93 ms | 1.66× | 2.17× |
| 800 × 800 matrix | 178.70 ms | 89.82 ms | 80.23 ms | 1.99× | 2.23× |
| Sort 5,000,000 integers | 582.98 ms | 193.13 ms | 177.74 ms | 3.02× | 3.28× |

To repeat the benchmark on your machine and keep the original measurements:

```bash
python3 tests/benchmark.py --out my-results --repeats 3
```

The benchmark covers the distinct supported worker counts among 1, 2, 4 and the available CPU count. The complete project includes individual timings in `results/raw.csv`, medians in `results/summary.csv` and the lab report in `report/Project_5_Report.pdf`.

## Tests

```bash
make test
```

The complete suite has 10 integration tests and 6 animation tests. They cover numerical correctness, uneven work splits, CPU affinity, child cleanup, synchronization and the final values shown by the animations. To see why the progress counter needs a mutex, run `make sync_demo && ./sync_demo`. The demo forces two workers to read the same counter value and shows how one increment is lost when locking is disabled.

## Team

| Member | Module | Responsibility |
| --- | --- | --- |
| Arslan | A · Processes and IPC | Child workers, pipe transfers, matrix row assembly, process sorting and cleanup |
| Aliyan | B · Threads and synchronization | POSIX-thread workers, shared buffers, mutex-protected progress and semaphore coordination |
| Umer Iqbal | C · Benchmarking and integration | Serial reference, CPU affinity, command-line interface, tests, benchmark analysis and optional terminal animations |
