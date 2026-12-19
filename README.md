# MOLTEN

A ten-second steel pour rendered on the CPU in Kujo. The camera looks down past a tapping assembly into a ribbed casting vessel. A travelling jet drives a displaced, cooling surface and a field of 5,200 potential sparks, droplets and embers.

![MOLTEN HERO frame, rendered in Kujo](docs/media/hero.png)

[Preview](artifacts/videos/molten-preview.mp4) · [Master](artifacts/videos/molten-1200x1200-30fps.mp4) · [Contact sheet](artifacts/stills/molten-contact-sheet.png) · [Technical report](docs/FINAL_REPORT.md)

Media links refer to the local distribution. Large files are excluded from Git. The renderer contains no imported textures, native scene extensions, GPU code or calls to external image generators.

## Quick start

Install Kujo 1.10.0 and run from this directory. No display is required. A stock VM smoke frame needs no compiler package.

```sh
mkdir -p artifacts
kujo check src/frame.kujo
kujo run --scheduler-no-timeout src/frame.kujo -- artifacts/smoke.png 32 32 0 0 0 42 31 1 1
```

The kernel uses create-only output. Choose a fresh path when repeating it. Arguments after the path are width, height, frame on the 300-frame clock, camera, diagnostic mode, seed, flags, spatial samples and exposure. Camera IDs are 0 HERO, 1 MACRO and 2 WIDE.

For production, unpack the companion Kujo numeric compiler source alongside this repository in a fresh directory. The local worktree already has that layout. Use a recent Rust toolchain, Cargo and clang with opaque pointer support. The compiler uses locked Cargo dependencies and may need an initial download. Build outside the production evidence directory if retaining historical binary hashes.

```sh
kujo run --scheduler-no-timeout build.kujo
kujo run molten.kujo -- preview
kujo run molten.kujo -- render --frame 120 --name hero
kujo run molten.kujo -- render --time 4.0 --camera macro --format ppm
kujo run molten.kujo -- render --camera wide --quality high
kujo run molten.kujo -- animate --start 100 --end 149 --quality preview --output artifacts/range
kujo run --scheduler-no-timeout molten.kujo -- animate --frames 300 --fps 30 --workers 4 --resume --json
```

The controller runs the VM when no compiled kernel exists. Large VM renders are expensive and individual jobs have a 600-second deadline. Use the compiled build for the full sequence. Default output is artifacts/frames. The production set occupies 1,296,477,900 bytes before receipts. Use a dedicated directory per concurrent run. Create a file named CANCEL there to stop at a job boundary or cancel an active process. Remove it before resuming. A staged file replaces the target after successful rendering. Resume compares source, engine, parameters and file digest. Only use trusted output directories.

| Quality | Side | Samples |
|---|---:|---:|
| micro | 128 | 1 |
| preview | 300 | 1 |
| development | 600 | 1 |
| reference | 1200 | 2 |
| high | 1920 | 3 |
| ultra | 2400 | 3 |

Override with `--width`, `--height`, `--samples`, `--duration`, `--seed`, `--exposure` and `--memory` (estimated MiB budget, default 768). The short axis determines the crop. For ablations use `--no-smoke`, `--no-heat`, `--no-haze`, `--no-scattering` or `--no-dust`.

## Check and measure

```sh
kujo run molten.kujo -- test
kujo run tests/mutations.kujo
kujo run tests/ablation.kujo
kujo run molten.kujo -- benchmark --quality preview --repetitions 5 --json
kujo run molten.kujo -- verify-loop
kujo run molten.kujo -- diagnostics --quality preview --output artifacts/diagnostics
benchmarks/run
```

On the measured Intel Mac the two-sample 1200-square compiled kernel took a median 5.47 s over three shared-host trials with peak RSS of 93.77 MiB. The production frames were all unique and the independent 10-second endpoint matched frame zero exactly. Bitwise equality is tested locally. Different math libraries can affect transcendental hashes and noise.

Read [architecture](docs/ARCHITECTURE.md), [performance](docs/PERFORMANCE.md), [verification](docs/VERIFICATION.md) and [reproduction](docs/REPRODUCIBILITY.md). This is a visual model, unsuitable for metallurgical engineering. MIT license.
