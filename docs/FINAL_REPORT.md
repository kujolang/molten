# MOLTEN | Local acceptance report

The local package contains a CPU-rendered steel pour, the Kujo source, a separate experimental compiler, stills, diagnostic passes and two H.264 encodes. Production ran on an Intel Mac without a window or GPU. The camera and cooling model are procedural. This is a visual simulation, not validated fluid dynamics.

## Delivered

- 300 distinct lossless 1200-square PNGs in artifacts/frames, with per-frame settings, time, size and SHA-256.
- Ten seconds at 30 fps, no audio. Master and preview are in artifacts/videos. The master is 12,306,859 bytes and the preview 4,075,749 bytes.
- HERO, MACRO, WIDE, detail, 1920 and 2400 square stills, diagnostic grid, contact sheet and seam strip in artifacts/stills. Frame 300 is a separate endpoint only.
- Local artifacts/manifest.json inventories 300 frames and 24 media files. Renderer 0b2def0, production controller cf47325, compiler e9b8b2dd. The later compiler at 2d1ae2a1 also passes the reference pixel comparison.

## Acceptance evidence

| Check | Outcome |
|---|---|
| Independent endpoint, regenerated zero and PPM | 0 differing RGB pixels each |
| Wrapped wave and age checks | Maximum residuals 5.21e-16 and 0 |
| Last-to-first motion | 2.2394 mean absolute RGB steps within the observed 1.5241–2.2857 range |
| VM, interpreter, JIT-requested and AOT | 32-square outputs identical over three trials, JIT fallback reported |
| Stock 128-square VM | 27.50 s with measurements, byte-identical to compiled output |
| Scanline cache | Median 2.51 → 2.14 s at 1200, one sample, six identical hashes |
| Final reference | 5.47 s median of three, peak 93.77 MiB including runtime |
| Production | Four workers, 352.83 s resumed wall time with two images already present |
| Defect probes | 1 parser, 6 runtime, 12 assertions, 0 missed cases, 0 control failures |
| Video validation | 300 frames and 300 distinct hashes per file, all sampled frames closest to correct input |
| Visual inspection | 15 review times, adjacent seam frames, material passes, alternate views and decoded master inspected |

## Open limits

The installed host is macOS x86-64. Linux, ARM64 and Windows execution remain unverified. Docker and Colima were not running. No existing service was started. No full Kujo release gate was run. The compiler is a separate opt-in tool, tested with a numerical differential fixture, negative compile and runtime cases, and matched application output. The original checkout and its unrelated edits were left alone. Runtime diagnostics on the installed VM reported 0:0 for the 18 failing runtime probes.

The model approximates viscous damping and reflection. It lacks a coupled thermal diffusion solve, general mesh traversal, a complete reference intersector, true volumetric transport, depth of field and persistent collision history. No full alternative-aspect animations were generated. Cache counters, allocation counts and individual timings inside the fused shading pass are unavailable. Fresh production wall time and cross-platform numerical identity are unmeasured. The independently validated output demonstrates a working Kujo graphics workload within these limits.

## Where to go next

1. Reproduce the 32- and 128-square differential cases on Linux x86-64, then compare the reference endpoint before claiming portability.
2. The combined pixel stage costs about 3.55 s of a 4.43 s instrumented frame. Test conservative rejection and reuse of far-field noise first.
3. Ultra reached 315 MiB. Bin particles by scanline and replace full planes with halo bands, verifying streaks, tile seams and output equality.

[Architecture](ARCHITECTURE.md) · [Measurements and comparison](PERFORMANCE.md) · [Audit](KUJO_CAPABILITY_AUDIT.md) · [Verification](VERIFICATION.md) · [Commands](REPRODUCIBILITY.md)

## Draft post

MOLTEN is a ten-second steel pour rendered on the CPU in Kujo. All 300 frames are procedural, from the travelling stream and cooling surface to the sparks and PNG bytes. At 1200 × 1200, independently rendered frames at zero and ten seconds matched in every RGB pixel.
