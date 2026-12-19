# MOLTEN V2 baseline

Start at 57846d55716cb3f4457bdaa7a9ac3b6f5077ef44 on clean main, Kujo 1.10.0 and sibling kujo-numeric 2d1ae2a1. Preserve src/frame.kujo, the old controller, golden suite, docs/media/hero.png and artifacts/frames. The original 480-square one-sample check took 0.68 s and 16,322,560 bytes peak RSS under load. Historical production figures are in PERFORMANCE.md.

The 1200-square middle frame, original contact sheet, master decode and close views show several distinct causes of artificiality.

* The hot stream is a stack of circular strips (drift, jet, ribbon). Parallel bright bands run through its length. The impact crown is a projected angular mask and visibly ends in sharp triangular spikes. Remove both systems.
* The wave function models oscillatory ripples. Three fixed-point iterations produce abrupt folds where the surface is steep. Slag comes from changing noise coordinates without transported mass. Replace this with perspective section traversal of advected material and undercut profiles.
* Broad flat yellow areas dominate the center. A high-gain exponential and analytic glow wash out near-contact contrast. Preserve the red channel shoulder and reserve yellow for newly exposed interiors.
* The nearest-cylinder test gives sharp silhouettes but no general shadow test. Repeated bolt and rib masks, line-grid background and a single specular streak make surfaces read as machined props. Use world-space fracture relief, depth-tested layers, occlusion and local radiance gathering.
* Large numbers of free ballistic streaks conflict with the quiet motion of a viscous breakout. Remove those in the new scene.

## Observations and provenance

No MOLTEN-Target.png was present. [Christoph Strässler's Kīlauea clip](https://commons.wikimedia.org/wiki/File:Flowing_Lava_at_Kilauea,_Hawaii.webm) shows thin gray islands extending into an orange tongue, narrow hot edge seams and irregular transverse folds crowding at the slow end. The front advances more slowly than the central skin. Local real-time decoding with timestamped still inspection was used, without incorporating images in the renderer. The [HVO 61g entry](https://www.usgs.gov/media/videos/pahoehoe-breakout) describes real-speed footage, but direct access to that clip and the requested X post failed. Ocean observations are from the [source and README](https://github.com/vercel-labs/zerolang/tree/76dd636aca9b0675f4dec64482f0ae404f23a678/examples/ocean), especially displaced intersection, quantized time, multiscale normals and bounded traversal. No Ocean code was translated.
