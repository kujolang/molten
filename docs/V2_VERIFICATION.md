# Verification protocol

Before production, compare the VM, interpreter, requested JIT and existing AOT kernel on a tiny image. Require byte equality on this machine. The JIT request can report fallback. Compare the independently calculated endpoint at frame 300 to frame 0 without wrapping the clock. Validate PNGs with an independent decoder, then check RGB using the Kujo stored-block comparator. Never pass arbitrary PNGs to that comparator.

The VM test evaluates the actual scalar functions and flow body from the renderer. For bounded double-precision fields, use absolute 1e-9 including temperatures near 1456 K, with 1e-5 allowed when comparing central differences at a 1e-6 second step. Subtracting two temperatures magnifies last-bit noise by approximately six orders of magnitude. Travel-time differentiation uses 5e-8. Test the inverse positive travel root over a 1/30-second step across the seam, rather than testing two wrapped time arguments. The 216 stations exclude the exact joint cusp, where the one-sided profile is continuous but not differentiable.

Image checks exercise serial and parallel regeneration, restored seed, interrupted writes, invalid caches, cancellation, color range and visibility changes. On fixed-seed 128-square passes require no change in a top-left patch for the terrain diagnostics and nonzero change in the central region. Check the instability mask is black. Distinct mode hashes check the five switches against their enabled baseline.

For the whole sequence, require 300 unique hashes, ordered receipts with identical source, engine and settings, and nonzero motion in the middle. Reject frames with over 1% red samples at 254 or above, absolute whole-frame mean signed changes above two 8-bit steps, an adjacent-frame peak above 2.5 times the mean, or a seam differing by more than 35% from its two neighbors. These broad review alarms detect a flash, freeze or reset. They cannot prove realism. The thresholds are fixed before evaluating the production run. Binary image equality has zero tolerance.

## Production checks

The selected 24-square test compares the four execution requests in benchmarks/v2/parity.txt. The JIT reports a closure fallback. Tests extract the production normal and scan loops into a VM fixture. Nine analytic tangent pairs check unit length, sign and orthogonality. The fixed 1e−10 length threshold accommodates the 1e−15 normal regularizer. A foreground ridge followed by an occluded segment and a more distant crest must leave four known depths and IDs. A portrait guard keeps the projected horizon outside the image.

The production job separately regenerates the nine in-range study timestamps, then compares the 300th evaluation against the first frame. In a fresh build use the commands in README.md. The last argument of tests/continuity.kujo is a report path. Stride 1 compares every pixel. Only use the fixed-layout comparator with known MOLTEN files. Validate them independently with a general PNG decoder.

```sh
ffmpeg -v error -xerror -err_detect crccheck+explode -threads 3 -framerate 30 -i artifacts/v2/frames/animate-%d.png -f framemd5 artifacts/v2/decoded.md5
mkdir -p artifacts/v2/videos
ffmpeg -n -framerate 30 -i artifacts/v2/frames/animate-%d.png -frames:v 300 -an -c:v libx264 -threads 4 -preset medium -crf 13 -vf scale=out_color_matrix=bt709 -pix_fmt yuv420p -x264-params colorprim=bt709:transfer=iec61966-2-1:colormatrix=bt709 -color_primaries bt709 -colorspace bt709 -color_trc iec61966-2-1 -movflags +faststart artifacts/v2/videos/molten-lava.mp4
ffprobe -v error -count_frames -show_format -show_streams -of json artifacts/v2/videos/molten-lava.mp4
ffmpeg -v error -re -stream_loop 2 -i artifacts/v2/videos/molten-lava.mp4 -progress artifacts/v2/playback.log -f null -
```

The scale argument selects only the RGB to YUV matrix. It leaves dimensions unchanged. Full-sequence ordering is checked separately by comparing decoded RGB samples every eight pixels against the current, preceding and following PNGs with wraparound. An external decoder must identify the intended frame as the closest of the three. This supplements the exact raw checks. The real-time decoder run covers three loops. Visual inspection is by extracted frames.

## Repository preview

Package the final sequence for the README after validating the lossless frames. A millisecond time base preserves the ten-second duration with alternating 33 and 34 ms frame delays. The earlier motion study has different shading and is excluded from this preview.

```sh
ffmpeg -n -threads 2 -framerate 30 -i artifacts/v2/frames/animate-%d.png -frames:v 300 -an -vf scale=480:480 -fps_mode passthrough -enc_time_base 1:1000 -c:v libwebp_anim -quality 70 -compression_level 4 -loop 0 -threads 2 artifacts/v2/demo.webp
webpmux -info artifacts/v2/demo.webp
```

## Defect fixtures

[19 paired cases](../benchmarks/mutations.jsonl) ran as disposable single-line programs with three-second limits. One syntax error failed check with the correct line and column. Six invalid operations failed at runtime. Twelve explicit assertions rejected bad values. No missed fixtures, visual detections or false positives among the controls. The 18 runtime locations were 0:0. These are detector sanity checks, not a production mutation score. The cleanup and iteration cases simulate wrong postconditions. They do not prove general leak or nondeterminism detection.
