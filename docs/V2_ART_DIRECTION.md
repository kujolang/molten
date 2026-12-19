# Breakout study

The shot is a locked, close geological observation. The tilted ground plane fills the frame. The brightest seam starts under the upper right shelf. As a parcel advances diagonally, its cooling skin pulls into dark strands, bunches and occasionally tears. Cooler light catches the glassy edges of older ropes. Only reflected heat changes on the old rock. No sky, lettering, particles, flames or cutaways.

[HVO's temperature observations](https://www.usgs.gov/observatories/hvo/news/volcano-watch-taking-kilaueas-temperature) inform the outlet temperature. [USGS observations of Hawaiian basaltic glass](https://pubs.usgs.gov/unnumbered/70232744/report.pdf#page=135) support using an approximate refractive index near 1.6. The dielectric normal-incidence reflection fraction is about 0.053. Neither the thermal response nor the lighting is calibrated to camera measurements.

In [Christoph Strässler’s Kīlauea footage](https://commons.wikimedia.org/wiki/File:Flowing_Lava_at_Kilauea,_Hawaii.webm), the 2.5, 17.5 and 37.5 second samples show older rock remaining fixed, narrowing luminous channels through gray skin, and new folds emerging in front of the smoother hot material. The clip stayed in a research directory. The renderer has no image input.

## Development decisions

The first raking-light pass exposed tall extruded cliffs, sharp shoulder discontinuities and noisy ropes. I reduced joint relief, smoothed the bank contact, slowed travel, changed the number of transported ridges and varied pressure and spacing across the channel. The third clay pass distinguished raised curved folds from the recessed outlet without relying on orange. A dark basalt-only pass exposed excessively black shadows. I increased diffuse fill and introduced a toe in the display curve before enabling the Kelvin-based source and the eight-direction light gather.

The camera comparison at 1.5 seconds shows HERO, MACRO and WIDE from left to right. HERO keeps both shoulders, the outlet and a substantial section of cooling toes. MACRO cuts close to the vent, exaggerating height discontinuities on the right. WIDE makes the top-to-bottom channel too straight. The primary shot uses HERO.

## Observations and provenance

No MOLTEN-Target.png was present. [Christoph Strässler's Kīlauea clip](https://commons.wikimedia.org/wiki/File:Flowing_Lava_at_Kilauea,_Hawaii.webm) shows thin gray islands extending into an orange tongue, narrow hot edge seams and irregular transverse folds crowding at the slow end. The front advances more slowly than the central skin. Local real-time decoding with timestamped still inspection was used, without incorporating images in the renderer. The [HVO 61g entry](https://www.usgs.gov/media/videos/pahoehoe-breakout) describes real-speed footage, but direct access to that clip and the requested X post failed. Ocean observations are from the [source and README](https://github.com/vercel-labs/zerolang/tree/76dd636aca9b0675f4dec64482f0ae404f23a678/examples/ocean), especially displaced intersection, quantized time, multiscale normals and bounded traversal. No Ocean code was translated.
