# MOLTEN

A ten-second volcanic lava flow rendered entirely on the CPU in Kujo.

[![A glowing tongue of lava emerges beneath a basalt shelf and folds into dark, fractured crust](docs/media/molten.webp)](https://molten-downloads-76f1fa60.pages.dev/76f1fa60232a7436183b9f12/molten-lava-phone.mp4)

**[Download the full-resolution MP4 · 15.2 MB](https://molten-downloads-76f1fa60.pages.dev/76f1fa60232a7436183b9f12/molten-lava-phone.mp4)** · [Full-size still](docs/media/lava.png) · [Technical report](docs/V2_FINAL_REPORT.md)

The animation runs at **1200 × 1200 and 30 FPS**. All 300 frames are distinct. Independently rendered loop endpoints matched pixel for pixel.

Kujo computes the flow, folding crust, thermal illumination and PNG bytes. The inline preview uses all 300 final frames at 480 × 480.

## Run

Use Kujo 1.10.0 from the repository root. The headless renderer needs no external textures or image library. For a tiny VM smoke test in a fresh checkout run

```sh
mkdir -p artifacts
kujo run --scheduler-no-timeout src/lava.kujo -- artifacts/smoke.png 24 24 0 0 0 42 31 1 1
```

For full-size images extract the compiler source archive from the local distribution next to this repository as ../kujo-numeric. Use a recent Rust toolchain, Cargo and clang with opaque pointers. Cargo may need network access for locked dependencies on first build. The experimental compiler consumes Kujo source offline. The stock VM then schedules independent compiled Kujo workers.

```sh
kujo run --scheduler-no-timeout build.kujo
kujo run molten.kujo -- preview
kujo run molten.kujo -- render --frame 189 --name molten-lava-hero
kujo run molten.kujo -- render --time 6.3 --camera breakout --format ppm
kujo run molten.kujo -- legacy preview
kujo run --scheduler-no-timeout molten.kujo -- animate --start 100 --end 149 --quality motion --output artifacts/range
kujo run --scheduler-no-timeout molten.kujo -- animate --frames 300 --workers 4 --resume --json --output artifacts/v2/frames
```

Use a separate directory per batch. A full run needs 1,296,477,900 bytes for PNGs plus receipts and verification files. A file named CANCEL in the output directory cancels jobs. Remove it before resuming. Each successful frame replaces its staged file atomically. Resume checks the kernel, controller, quality, time, arguments and digest. Use trusted local directories.

| Quality | Side | Depth samples per scan step |
|---|---:|---:|
| micro | 128 | 1 |
| preview | 300 | 1 |
| motion | 480 | 1 |
| development | 600 | 1 |
| reference | 1200 | 2 |
| high | 1920 | 3 |
| ultra | 2400 | 3 |

Cameras include hero, macro, wide, crust, breakout and terrain. Override with `--width`, `--height`, `--samples`, `--duration`, `--fps`, `--seed`, `--exposure` or `--memory` (estimated MiB, default 768). Select `--mode 1` for clay. Use `--no-bloom`, `--no-dither`, `--no-bounce`, `--no-shadows` or `--no-aa` to isolate effects.

## Verify and measure

Four workers completed 300 reference frames in 1,238.75 seconds on an Intel Mac. Peak reported process RSS was 152.24 MiB. All 1,440,000 pixels matched at the independent loop endpoint.


```sh
kujo run --scheduler-no-timeout molten.kujo -- test
kujo run --scheduler-no-timeout molten.kujo -- benchmark --quality reference --repetitions 3 --json
kujo run --scheduler-no-timeout molten.kujo -- diagnostics --quality preview --output artifacts/v2/diagnostics
kujo run --scheduler-no-timeout molten.kujo -- verify-loop --output artifacts/v2/endpoints
kujo run --scheduler-no-timeout tests/continuity.kujo -- artifacts/v2/frames 1200 artifacts/v2/endpoints/verify-loop-1.png 1 artifacts/v2/check.json
```

[Architecture](docs/V2_ARCHITECTURE.md) explains the closed-form travel map, displaced 3D cross sections, cooling model, occlusion and local illumination. A marker retains its emission time modulo ten seconds. That gives the moving field a periodic boundary without reversing playback. This visual model prescribes flow and approximates thermal response. It has no pressure solver. See [limits](docs/V2_LIMITATIONS.md), [review](docs/V2_VISUAL_REVIEW.md), [verification](docs/V2_VERIFICATION.md) and [measurements](docs/V2_PERFORMANCE.md). The existing experimental Kujo numeric compiler is unchanged for V2. FFmpeg handles packaging and independent validation.

[Legacy steel pour](LEGACY.md) · [MIT license](LICENSE)
