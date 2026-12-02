# Variable-Size Cache Manager — CSC139P2

A C operating systems project implementing allocation and eviction for variable-size objects in one fixed memory pool. The driver replays PUT/GET traces, exposes first-fit/best-fit placement and FIFO/CLOCK eviction, and prints request events plus final statistics. Payload bytes are reserved, not populated with file contents.

## My implementation and provided scaffolding

Daniel Kirby completed the student functions in `pool.c` and `cache.c`. The original assignment explicitly identifies those as the student-work files. Instructor-provided code and course tests are retained to make the system reproducible; they are not claimed as my own implementation.

| Area | My implementation | Provided course scaffold |
| --- | --- | --- |
| Memory pool | `first_fit`, `best_fit`, `split_if_possible`, `pool_try_alloc`, and the free/coalescing body of `pool_free`. | Pool initialization, pointer/alignment helpers, inspection, and teardown. |
| Cache | `evict_fifo_select`, `evict_clock_select`, `handle_get`, and `handle_put`. | `output_event`, the `evict_one` transaction, types, and index/policy-list helpers. |
| Execution and verification | Used the provided observable checkpoints to verify my allocator and policy logic. | Driver, trace parser, worker threads, synchronization, build rules, trace workloads, and public pool/cache checks. |

“Provided” and “Student work” headings remain in the source. Assignment TODO comments describe the required behavior; completed implementations appear beneath those comments. The original prompt is available in `instructions/`.

## Requirements

- Linux, including Ubuntu on WSL2.
- A C11 compiler such as GCC, POSIX threads, Make, and Python 3.
- No third-party Python packages are needed for the supplied checks.

On Ubuntu, install missing tools with `sudo apt install build-essential python3`. On Windows, run the build commands inside WSL rather than native PowerShell.

## Build and run

```sh
git clone https://github.com/danielgkirby/CSC139P2.git
cd CSC139P2
make
./cachelab 1024 test_tr/basic.trace 1 -a first -e fifo
```

Usage:

```text
./cachelab <pool_size> <trace_file> <num_clients> -a first|best -e fifo|clock
```

`pool_size` includes in-pool block headers. Use 1–8 clients and both policy flags. A single client provides deterministic trace-order execution; with multiple clients, interpret complete request groups in observed output order.

## Architecture and tradeoffs

- The embedded, address-ordered block list includes free and allocated blocks. First-fit takes the first sufficient free block; best-fit chooses the smallest sufficient block, keeping the earlier address on equal capacity.
- Splits account for alignment, a new header, and usable remainder. Freeing coalesces adjacent free blocks and recovers removed header bytes.
- The separate cache policy list tracks insertion order and CLOCK reference bits. GET sets the reference bit without changing insertion order.
- Victim selection returns a candidate; the provided eviction transaction removes it from the index/policy list and frees its payload.
- PUT rejects an object larger than the pool’s maximum payload before changing an existing key. A valid replacement frees the old value, then allocates with eviction/retry as necessary.
- The provided worker holds cache and output locks for each complete request. This project demonstrates allocator/policy behavior, not parallel request throughput.

Requested occupancy excludes headers, alignment padding, and absorbed spare capacity. Total free bytes can exceed a request while no contiguous block is large enough.

## Verification and example output

```sh
make pool-check
make check
./cachelab 1024 test_tr/clock_test.trace 1 -a first -e clock
```

Reproduced on WSL Ubuntu on December 2, 2026:

```text
pool checks passed
cache checks passed
```

Selected events from the CLOCK example (offsets depend on the build):

```text
EVICT req=4 client=0 key=A addr=24 size=200
HIT req=5 client=0 key=B
EVICT req=6 client=0 key=C addr=472 size=200
STATS hits=1 misses=0 evictions=2 rejects=0 final_occupancy=800/1024
```

The public checks cover splitting/coalescing, placement, all four basic policy combinations, exact capacity, tiny remainders, an oversized update preserving the old value, and multiclient consistency. The CLOCK/FIFO trace distinguishes the second victim after a hit; the placement trace distinguishes first-fit from best-fit. These are the instructor’s public checkpoints, not an exhaustive proof of correctness or a memory-tool report.

## Files

| Location | Purpose |
| --- | --- |
| `pool.c`, `cache.c` | Student allocator and policy functions mixed with clearly marked provided helpers. |
| `main.c`, `trace.c`, `index.c`, `cachelab.h` | Provided driver, parser, helpers, types, and synchronization. |
| `test_tr/`, `tests/` | Provided traces and observable-behavior checks. |
| `instructions/` | Original course prompt and tutorials. |

Run `make clean` to remove generated binaries and object files. Download-metadata sidecars (`*:Zone.Identifier`) are ignored; they are not project source and can prevent a Windows Git checkout.

## Limitations and next steps

Payloads are simulated, metadata lives outside the pool, and request execution is serialized by the supplied locks. Public checks do not establish all memory-safety properties. A next experiment would compare fragmentation and search work across varied workloads rather than assuming a globally best placement or eviction policy.
