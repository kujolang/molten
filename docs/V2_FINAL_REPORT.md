# MOLTEN V2 | Local production report

[Master](../artifacts/v2/videos/molten-lava.mp4) · [Phone](../artifacts/v2/videos/molten-lava-phone.mp4) · [Hero](../artifacts/v2/stills/molten-lava-hero.png) · [Before and after](../artifacts/v2/stills/molten-v1-vs-v2.png)

The original steel pour used repeated circular profiles, broad bright patches and a projected impact crown. The new scene follows a basalt tongue underneath a rock shelf. Perspective section traversal resolves overlapping folds. Differential travel compresses the crust, a cooling-age model changes glass roughness and emission, and strain opens incandescent seams. The illumination responds to the visible terrain. All geometry, simulation, shading, PNGs and sheets are Kujo. The existing experimental offline numeric compiler is unchanged. FFmpeg packaged completed frames and decoded media for verification.

## Results

| Test or measurement | Observed |
|---|---|
| Production | 300 distinct 1200 × 1200 RGB PNGs, frames 0–299 |
| Both final encodes | One silent H.264 video stream, 30/1 fps, 10.000 s, 300 decoded images each |
| Three consecutive master decodes | 900 frames at normal playback speed, zero drops and duplicates |
| Independent 10-second frame | 0 differing pixels out of 1,440,000, PNG byte equality |
| Adjacent RGB mean absolute change | 1.87607 overall, 1.88120 at seam, range 1.85992–1.89367 |
| Largest absolute mean signed change | 0.01904 code steps |
| Numerical seam | 216 stations, maximum residual 1.0232e−12, derivative residual 6.8213e−7 |
| Independent decoding | FFmpeg and Pillow verified 300 images, PPM frame 189 identical |
| Encoded order | 300/300 closest to intended PNG in each encode, sampled RGB MAE 2.374 master and 2.824 phone |
| Production wall time | 1,238.75 s on four workers, median job 15.473 s and mean 16.368 s |
| Memory | 152.24 MiB reported peak, sampled process sum up to 597.82 MiB |
| Matched 300-square optimization | Median 0.91 to 0.69 s with identical pixels |
| Regression checks | Legacy golden and numerical cases, nine normal checks, hidden spans, worker parity, recovery, seed, switches, moving fields and fixed rock passed |

The [architecture](V2_ARCHITECTURE.md), [visual review](V2_VISUAL_REVIEW.md), [measurements](V2_PERFORMANCE.md), [verification commands](V2_VERIFICATION.md) and [limitations](V2_LIMITATIONS.md) detail the assumptions and evidence. The preview is the earlier motion study. Visual review used frame inspection with real-time decoding. The test host was an Intel Mac. Linux portability and subjective photorealism remain unverified.

## Files and reproduction

Run from the molten directory. Extract the separate kujo-numeric compiler source beside it. Full build, test and animation commands are in [README](../README.md). See benchmarks/v2 for raw data and artifacts/v2/manifest.json for every file digest, frame time, parameter vector, source and engine hash. The frames directory remains local.

* artifacts/v2/videos contains molten-lava.mp4, molten-lava-phone.mp4 and molten-lava-preview.mp4. The phone version uses the same master command at CRF 18 instead of 13, directly from the original PNGs.
* artifacts/v2/stills contains molten-lava-{hero,detail,crust,breakout,terrain,clay,diagnostics,contact-sheet,1920x1920,2400x2400}.png, molten-v1-vs-v2.png, molten-v2-{camera-comparison,material-comparison,lighting-comparison,loop-verification}.png and preview-contact.png.
* artifacts/v2/diagnostics contains diagnostics-1.png through diagnostics-24.png. artifacts/v2/approved/300.png is the independent endpoint.
* artifacts/v2/frames/animate-0.png through animate-299.png and their JSON receipts are the production sequence.

## Draft post

MOLTEN V2 follows a basalt breakout in 300 CPU-rendered frames. Kujo generates the folds, cooling crust, lighting and PNGs. The ten-second loop runs at 30 fps, and the independently rendered endpoint matched all 1,440,000 pixels.
