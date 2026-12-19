# Measurements

Intel i7-9750H, macOS x86-64, 16 GiB, Kujo 1.10.0. See [inventory](host.txt) and [raw measurements](../benchmarks/summary.json). Shared, thermally variable host. Samples are fresh processes with normal file caches. No cache purge, pinned CPU, or claim of cold-storage timing. Three runs per table row. OS time resolution is 0.01 s. RSS is maximum process RSS with runtime included.

| Workload | Minimum s | Median s | Mean s | Peak MiB |
|---|---:|---:|---:|---:|
| Empty Kujo VM | 0.02 | 0.02 | 0.020 | 4.41 |
| 32 square VM | 3.35 | 3.97 | 3.820 | 10.35 |
| 32 JIT requested | 3.70 | 4.10 | 4.043 | 35.81 |
| 32 interpreter | 3.46 | 3.47 | 3.560 | 8.75 |
| 32 numeric AOT | 0.01 | 0.01 | 0.010 | 0.74 |
| MICRO 128 × 1 sample | 0.04 | 0.05 | 0.047 | 1.73 |
| PREVIEW 300 × 1 | 0.23 | 0.24 | 0.237 | 7.51 |
| DEVELOPMENT 600 × 1 | 0.85 | 0.85 | 0.860 | 27.55 |
| REFERENCE 1200 × 2 | 4.80 | 5.47 | 5.253 | 93.77 |
| HIGH 1920 × 3 | 15.37 | 15.87 | 15.767 | 198.73 |
| ULTRA 2400 × 3 | 25.79 | 26.51 | 26.607 | 315.22 |

The six presets use the same procedural scene, flags 31, HERO frame zero and seed 42. Runs overlapped other rendering. No percentile from three trials. The 32-square AOT result is near timer resolution. The first prototype's stock.log contains two create-only output failures due to filename reuse. Discard those runs. Final [harness](../benchmarks/run) uses fresh paths and byte comparisons. JIT warned about MakeClosure fallback. Native JIT coverage is unknown. An additional instrumented 128-square VM pass took 27.50 s and matched AOT. Its 5,716,920 call opcodes, 6.16 ms parse and 7.36 ms compile times point to execution cost. Allocation totals are unsupported. See [measurements](../benchmarks/vm.json).

## Equal-work comparisons

| Change | Before | After | Observation |
|---|---:|---:|---|
| Million-step scalar probe | 4.56 s VM | 0.01 s AOT | Same printed sum, one screening run |
| Cache jet geometry, 1200 × 1 | 2.51 s | 2.14 s | 14.7% lower median |
| Cache trial peak RSS | 93.73 MiB | 97.43 MiB | 3.9% higher maximum, variable |
| Eight 300-square frames | 1.59 s, one worker | 0.81 s, two | 1.96× throughput |
| Same batch | 1.59 s, one worker | 0.45 s, four | 3.53× throughput |

The cache comparison uses 0f93d0c and 721138c before the final crown, halo and two-sample treatment. [Checksums](../benchmarks/equivalence.txt) cover six outputs. Cache state is four arrays of one f64 per sample. It cannot explain a sustained multi-MiB increase by itself. Peak variation warrants repeated allocator profiling. The final reference max was 93.77 MiB. No default Kujo runtime was changed. VM incremental RSS at 32 square relative to the empty maximum is approximately 5.94 MiB. Do not subtract it from reported peaks.

Instrumented final 1200-square trials insert time_us timestamps into otherwise identical Kujo. Median pass intervals in milliseconds were 0.239 setup, 3554.290 combined simulation, intersection, atmosphere and shading, 43.024 particles, 559.237 transfer and bloom, 243.989 PNG and 9.190 write. All three PNGs matched frame zero. Pixel stages are fused. Separating every operation with timers would distort this workload. The next useful trial is tile rejection for background noise and flame scattering. Measure against these exact outputs. For memory, move beyond full-plane storage by binning streaks into scanline bands with halo rows.

## Production

The four-worker render resumed two previously measured frames. The 298 remaining frames plus resume validation took 352.83 s wall, 1323.61 s user and 43.71 s system. No uninterrupted 300-frame wall time is claimed. All 300 [receipts](../benchmarks/production.jsonl) give per-job min 2.746, median 4.489, mean 4.598, nearest-rank p95 5.538 and max 6.451 seconds including child launch and I/O. Timings overlap. A separate four-frame reference run sampled controller plus children every 100 ms and peaked at 373,456 KiB summed RSS. Sampling can miss peaks and count shared pages twice. No per-allocation, cache-miss or per-subsystem RSS claims.

## Compiler and footprint

The production compiler is e9b8b2dd on a separate Kujo worktree rooted at e3dff513. It adds a standalone package under tools/numeric. It uses the existing parser, explicit scalar types, checked arrays and byte buffers, an offline LLVM object and stripped host executable. Follow-up commits add bounded reads, monotonic timing and finite-result checks for math functions. The final standalone backend is 2d1ae2a1. No filename, hash, function name or dimension triggers optimization. The production kernel is 21,743 bytes of Kujo. Its x86-64 Mach-O executable is 384,936 bytes and dynamically requires libSystem. The controller needs the 44,885,296-byte installed Kujo runtime plus source. Standalone kernel and CLI have different dependencies. The bytecode isn't shipped. No freestanding, static, libc-free or 16 KiB claim.

A freestanding backend would need a target-specific entry and syscall layer, bounded allocator and checked failure exits, direct argument decoding, independent transcendental math with parity tests, object layout and relocation control, and feature-pruned runtime linking. Preserve guard behavior and compare diagnostics and numerical outputs before considering integration. The current compiler only supports trusted finite numeric programs. It lacks portable exception handling and general dynamic semantics. No changes were made to production VM/JIT dispatch, CI or default language behavior. Only the standalone compiler's differential and rejection tests were run, not full runtime release qualification.

See [Ocean context](ENVIRONMENT.md) for the separately published Linux measurements. Both demonstrations output 300 1200-square frames and report exact endpoint pixels. Ocean uses FFT ocean cascades and a 16 KiB static ELF. MOLTEN uses analytic hot-flow fields and particles, two spatial samples, dynamic system libraries and four concurrent jobs. Throughput, footprint and RSS are not a controlled language comparison.
