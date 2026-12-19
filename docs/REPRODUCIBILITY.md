# Reproduction

The local distribution includes the application archive, a separate compiler source archive and media. Extract both source archives in a new parent directory. The compiler folder must be named kujo-numeric. Source package revision 2d1ae2a1 adds bounded reads, timing and numeric domain guards beyond the production compiler. Its reference frame was byte-compared to production. For the exact earlier backend use the supplied Git bundle with prerequisite e3dff513d93c3beaaf2d8d89e6aa82e5c09463b7 and check out e9b8b2dd for the frame kernel. Build the sheet encoder using the later compiler.

From molten run the README build and 300-frame command. Do not mix revisions in one output directory. To regenerate stills and verify the sequence use:

```sh
mkdir -p artifacts/stills artifacts/diagnostics artifacts/videos artifacts/reports
artifacts/frame artifacts/stills/endpoint.png 1200 1200 300 0 0 42 31 2 1
artifacts/frame artifacts/stills/molten-hero.png 1200 1200 0 0 0 42 31 2 1
artifacts/frame artifacts/stills/molten-macro.png 1200 1200 91 1 0 42 31 2 1
artifacts/frame artifacts/stills/molten-wide.png 1200 1200 91 2 0 42 31 2 1
artifacts/frame artifacts/stills/molten-detail.png 1200 1200 214 1 0 42 31 3 1
artifacts/frame artifacts/stills/molten-1920x1920.png 1920 1920 45 0 0 42 31 3 1
artifacts/frame artifacts/stills/molten-2400x2400.png 2400 2400 45 0 0 42 31 3 1
kujo run --scheduler-no-timeout tests/sequence.kujo
kujo run molten.kujo -- diagnostics --quality preview --output artifacts/diagnostics
kujo run --scheduler-no-timeout src/review.kujo -- diagnostics loop-verification contact-sheet
```

For the measured build, independent validation used Pillow verify and full RGB decoding, NumPy absolute differences, FFprobe and FFmpeg framemd5. External inspection tools do not produce scene content. The local evidence manifest records this batch specifically. Never reuse its revision or timing claims for a new run.

## Packaging

Only after validating the complete sequence, encode each frame once with FFmpeg. The scale operation selects the RGB-to-YUV matrix without resizing. No grading, interpolation or content filters. Use CRF 23 and a different filename for the preview.

```sh
ffmpeg -n -framerate 30 -start_number 0 -i artifacts/frames/animate-%d.png \
  -frames:v 300 -an -c:v libx264 -threads 4 -preset medium -crf 14 \
  -vf scale=out_color_matrix=bt709 -pix_fmt yuv420p -colorspace bt709 \
  -color_primaries bt709 -color_trc iec61966-2-1 -movflags +faststart artifacts/master.mp4
ffmpeg -n -i artifacts/master.mp4 -c copy \
  -bsf:v h264_metadata=colour_primaries=1:transfer_characteristics=13:matrix_coefficients=1 \
  -color_primaries bt709 -color_trc iec61966-2-1 -colorspace bt709 -movflags +faststart \
  artifacts/videos/molten-1200x1200-30fps.mp4
ffprobe -v error -show_streams -count_frames -show_format -of json artifacts/videos/molten-1200x1200-30fps.mp4
```

## Benchmarks

Run benchmarks/run on macOS for the table. It uses /usr/bin/time -l and a fresh output directory. For the earlier cache comparison build each revision in a separate checkout with the same compiler, then run the following three times with distinct paths. For the profiler use the current compiler.

```sh
/usr/bin/time -l artifacts/frame artifacts/cache-trial.png 1200 1200 0 0 0 42 31 1 1
kujo run benchmarks/profile.kujo
../kujo-numeric/tools/numeric/build artifacts/profile.kujo artifacts/profile
artifacts/profile artifacts/timed.png 1200 1200 0 0 0 42 31 2 1
cmp artifacts/timed.png artifacts/frames/animate-0.png
kujo run --scheduler-no-timeout --measurements artifacts/vm.json src/frame.kujo -- artifacts/vm.png 128 128 0 0 0 42 31 1 1
kujo run molten.kujo -- animate --quality preview --frames 8 --workers 4 --output artifacts/scale4
```

The seven timestamps bound setup, combined pixel pass, particles, transfer, encoding and write. Repeat the scale run with 1, 2 and 4 workers, three trials each and compare identical frame numbers. Keep unrelated jobs and system load in the record.
