# CoreBench

CoreBench is a Linux benchmark for comparing how one program divides work among CPU cores. It uses the same two workloads throughout: multiply two square matrices and sort an array of integers with merge sort. A serial implementation provides the expected answers for the parallel versions.

University of Central Punjab · CSCS3551 Operating Systems Lab · Project 5

## Run the current tests

From the repository root, use a Linux terminal with GCC and Python 3. On Windows, you can open the repository in GitHub Codespaces and use its terminal.

**Serial reference.** This check multiplies two known 2 × 2 matrices and sorts four signed integers, including a duplicate.

```bash
gcc -D_GNU_SOURCE -std=c11 -Wall -Wextra -Werror -O2 -pthread -Isrc \
  tests/test_serial.c src/kernels.c src/common.c -o /tmp/corebench-serial
/tmp/corebench-serial
```

Expected output: `PASS: known product and signed sort with duplicates`.

**Process workers.** The Python test builds its own C executable. It checks uneven row assignments, distinct child processes, cleanup after completion, and results large enough to exercise pipe transfers.

```bash
python3 tests/test_process.py
```

A successful run ends with `OK`.

## How the work is divided

For matrix multiplication, a worker computes a block of output rows. The serial kernel reads the second matrix in transposed form so its inner loop walks contiguous memory. In process mode, the parent forks children and receives their completed rows through pipes. Each child records the CPU it ran on. The parent collects the rows in their original positions and waits for every child.

| Component | Available on `main` |
| --- | --- |
| [Serial kernels](src/kernels.c) | Matrix multiplication and merge sort |
| [Linux CPU helpers](src/common.c) | CPU discovery, worker affinity and range partitioning |
| [Process workers](src/process.c) | Matrix row computation and result collection through pipes |
| [Tests](tests/) | Serial correctness, worker identity and process matrix checks |

The remaining integration work includes process-based sorting, POSIX threads, the benchmark CLI and the results report. The planned thread implementation uses shared output buffers, a mutex for progress updates and semaphores for coordination.

## Benchmark plan

| Workload | Input | Comparison |
| --- | --- | --- |
| Matrix multiplication | Square matrices with sides of 200, 400 and 800 | Serial, processes and threads |
| Merge sort | 5,000,000 integers | Serial, processes and threads |

For each parallel workload, run with 1, 2, 4 and the number of CPUs available to the program where supported. Verify the output against the serial result, record elapsed time and calculate speedup as serial time divided by parallel time.

Umer’s optional terminal demos will show completed matrix row blocks and the rounds of merging after each worker sorts its chunk. Benchmark timings use runs with animation disabled.

## Team and contributions

| Member | Responsibility | Branch |
| --- | --- | --- |
| Umer Iqbal | Serial reference, CPU affinity, CLI, benchmarks, integration and optional animations | `feature/benchmark` |
| Arslan | Child processes, pipes, result collection and worker cleanup | `feature/process` |
| Aliyan | POSIX threads, shared progress and semaphore synchronization | `feature/threads` |

Team members work on their assigned branches and open pull requests against the original repository’s `main`. Include the test command and observed result in each pull request. Each member makes at least five meaningful commits under their own account. Use a merge commit to preserve that history.
