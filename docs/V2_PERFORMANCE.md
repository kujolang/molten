# Timing and memory

macOS x86-64, i7-9750H, 6 cores and 12 hardware threads, 16 GiB. The machine was also compiling other projects. No affinity or cache purge. The numbers describe this run only. See [inventory](host.txt), [raw logs](../benchmarks/v2) and [earlier steel measurements](PERFORMANCE.md). The stages below have different workloads.

## Matched traversal experiment

At 300 square, the original eight-direction gather visited even pixels beyond the maximum reach of any emitter. In f977ed0 each scanline records the first and last possible target within the search radius, expanded over the vertical extent. Empty spans skip the search. On the tested development image all six SHA-256 values match. The change affects candidate selection only.

| Three trials | Before 97d6a73 | After f977ed0 |
|---|---:|---:|
| Wall seconds | 1.06, 0.82, 0.91 | 0.69, 0.69, 0.68 |
| Median wall seconds | 0.91 | 0.69 |
| Median user CPU seconds | 0.63 | 0.52 |
| Peak process RSS bytes | 12,009,472 | 12,034,048 |

Wall median fell 24.2% and CPU median fell 17.5%. Peak RSS rose 24,576 bytes. Three runs do not establish a tail latency or isolate hardware effects. The final appearance then changed in 022eb78. Do not extrapolate the speedup to a different frame size or shading model.

## Execution modes

A single 24-square consistency check on the selected source measured 8.65 s for the default VM, 11.45 s for the interpreter, 11.26 s for requested JIT and 0.03 s for the offline build. The requested JIT fell back on MakeClosure. These are fresh-process smoke timings, not a throughput benchmark. The four hashes in parity.txt agree. No compiler, VM or runtime modification was made during V2.

```sh
kujo run --scheduler-no-timeout src/lava.kujo -- artifacts/small-vm.png 24 24 0 0 0 42 31 1 1
kujo run --scheduler-no-timeout --interpreter src/lava.kujo -- artifacts/small-tree.png 24 24 0 0 0 42 31 1 1
kujo run --scheduler-no-timeout --jit src/lava.kujo -- artifacts/small-jit.png 24 24 0 0 0 42 31 1 1
artifacts/lava artifacts/small-native.png 24 24 0 0 0 42 31 1 1
kujo run --scheduler-no-timeout molten.kujo -- benchmark --quality reference --repetitions 3 --json
```

To repeat the historical gather study, extract each revision into a separate directory beside kujo-numeric. Compile src/lava.kujo with ../kujo-numeric/tools/numeric/build and run three fresh processes with distinct PNG paths. For example, run `/usr/bin/time -l artifacts/lava trial1.png 300 300 0 0 0 42 31 1 1`. A new build of f977ed0 with those arguments matched the retained optimized PNG. For the current stage profile run

```sh
mkdir -p artifacts/v2
kujo run benchmarks/lava-profile.kujo
../kujo-numeric/tools/numeric/build artifacts/v2/profile.kujo artifacts/v2/profile
/usr/bin/time -l artifacts/v2/profile artifacts/v2/profile.png 1200 1200 0 0 0 42 31 2 1
cmp artifacts/v2/profile.png artifacts/v2/frames/animate-0.png
```

The instrumented frame matched the separately generated still. Of 21.816 elapsed seconds inside the kernel, allocation took 0.338, section traversal 6.610, emission and bounds 0.255, shading and RGB formation 14.097, PNG construction 0.498 and the write 0.019. These are wall intervals under contention. The next experiment should cache the geometry-dependent light offsets and compare every pixel on the same source. Encoding is a smaller opportunity.

## Storage

Seven f64 fields occupy 80,640,000 logical bytes at 1200 square. Geometric allocation growth, byte buffers and the runtime raise RSS above that number. The profile process peaked at 155,574,272 bytes. The 1920 and 2400 three-sample stills took 74.19 and 116.66 wall seconds with peak RSS of 274,812,928 and 534,528,000 bytes. The latter should be rendered serially. The selected kernel was 389,024 bytes plus platform libraries. The controller used a separate 44,885,296-byte Kujo executable. Neither is a freestanding 16 KiB package.

## Final production run

Four low-priority workers completed the 300-image batch in 1,238.75 seconds, or 4.129 seconds per delivered frame including scheduling. Within the batch individual frame jobs had 9.788 s minimum, 15.473 s median, 16.368 s mean, 26.681 s nearest-rank p95 and 33.380 s maximum. Jobs overlap. Total user CPU was 4,356.74 s and system CPU 136.60 s. The production time command reported 159,633,408 bytes peak RSS (152.24 MiB). Sampling the controller and its four workers starting during the run yielded a maximum summed RSS of 612,172 KiB (597.82 MiB) over 502 observations. Sampling can miss peaks and counts shared pages more than once. The figures include runtime costs. See production.jsonl, production.log and rss-kib.txt under benchmarks/v2. RSS columns are Unix time, observed process count, summed KiB and largest KiB.
