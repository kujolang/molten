# V2 evidence log

* A. First three clay inspections led to lower joint relief, gentler bank contact and compressed fold profiles. Development images remain in artifacts/v2/review/clay1.png through clay3.png.
* B–D. Inspected dielectric-only basalt, thermal-only hot and complete light passes. Bound the projected light gather to rows near emitters. Three 300-square baseline and optimized files have matching hashes in benchmarks/v2/hash.txt.
* E. Selected HERO over MACRO and WIDE. See artifacts/v2/stills/molten-v2-camera-comparison.png.
* F. Development revision 69d0cef. Two low-priority workers, 294.82 s total at 480 square. The Kujo comparison measured zero endpoint changes and seam MAE 1.6835 on a two-pixel stride, sequence mean 1.6852. A 29-square red-channel patch at (204,244) on frame 270 tracked to (189,274) on frame 120 across the wrap. Each ten-frame search looked up to six pixels in any direction, without a directional prior. Individual errors are in track.jsonl. The measured displacements are quantized.
* G. Inspected the ten 1200-square study images. Membrane spacing, bank contrast and lip contact needed work.
* H. Rendered two more ten-image sets. The first iteration left a vertical shelf at both sides of the vent. The second tapers the shoulder. Select frame 189. The zero and ten-second PNGs compared byte for byte.
* I. Started the 300-frame production run from 022eb78 with four low-priority workers. A separate serial queue renders the diagnostic and camera views. Execution mode parity and geometry checks are recorded in benchmarks/v2.
* I completed. All 300 receipts, nine independent still checks, endpoint, temporal comparisons and two independent PNG decoders passed. The master and phone encode passed video order checks. Three real-time master loops decoded to 900 frames without drops or duplicates. The user requested Cloudflare delivery of video. The phone and early preview files were downloaded back and compared byte for byte.
