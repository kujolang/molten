# Inside the breakout

## Transport and folding

The renderer observes a finite part of an open channel. Fresh basalt enters under a rock shelf and old crust leaves the bottom of the crop. Given horizontal coordinates x,z, project along (−0.585,−0.811) to obtain downstream station s in metres. The transverse coordinate u measures offset from a meandering centerline in local half-widths. At fixed u, the time in seconds for a marker to reach station s is

    T(s,u) = (20s + 13.5s²) (1 + 0.043u² + 0.088u⁴)
    ds/dt  = 1 / [(20 + 27s) (1 + 0.043u² + 0.088u⁴)]

Differential travel causes the margins to lag. The center moves at 5 cm/s initially and about 2.13 cm/s at one metre. The decreasing speed compresses downstream spacing. The prescribed transport does not enforce a constant volume flux. There is no evolving reservoir or numerical time step.

Material detail uses the emission label p = fract((T−t)/10). The carried lattice joins its last row to its first with cubic interpolation. At a fixed marker T−t is constant. Along a streamline, an asymmetric rounded fold profile with a pinched join and a smaller nested wrinkle pulls up the advancing face. Warped phases, cross-stream buckling and differential travel break the regularity. The larger ropes grow where the decelerating skin crowds together. Foreground and shelf profiles move toward the eye in addition to rising in elevation. The bank stays fixed.

## Cooling, skin and tearing

An effective cooling age A starts near zero and increases with distance and lateral drag, modulated by transported streaks and local thinning. It is distinct from travel time. The approximate surface temperature is 640 + 816 exp(−0.305 √A) K. A diffusion-length proxy 0.0024 √A metres controls the transition from glassy young surfaces to rough older crust. The age and mechanical compression share position and material inputs. There is no temperature feedback into the prescribed transport velocity.

Strain proxies combine lateral drag, fold position and transported weak zones. A continuous aperture field selects transverse recesses, branching splits and torn edges. It cuts into the surface and exposes hotter material. Sub-grain variation shifts skin temperature by 134 × (grain − 0.55) K. The exposed interior uses at least the local skin temperature and otherwise 1410 − 65 grain − 24 √A K. Visible intensity grows as exp(0.0126 (K−1290)). A separate hot fraction controls the spectrum. These fitted responses approximate visible contrast. They do not integrate a blackbody spectrum or solve thermal diffusion.

## Geology and visibility

Two nearest warped cell distances define broken joints. Block height, granular pits and buried older folds interrupt the banks. The outlet lip tapers into the shoulders. For each pinhole-camera column the kernel advances from near to far through projected cross sections. Each section expands the visible frontier only when it reaches above the previous silhouette. Depth and material fields are interpolated along the new span. Height and forward displacement allow a raised lip to occlude the flow. Only the nearest layer survives. This projection cannot trace arbitrary views underneath an overhang.

## Materials, lighting and film

The depth field reconstructs neighboring positions for normals, short-range occlusion and a horizon shadow. Cool skylight and a directional highlight use a dielectric Fresnel term, GGX distribution and approximate masking. Surface age, glass fraction, pores and a world-space weathering field vary the response. Eight screen-space searches accumulate attenuated emission where intervening geometry permits it. Conservative row bounds skip unlit regions. The gather cannot see hidden emitters. A separate small energy gather gives optical glow. The film curve compresses linear RGB before sRGB conversion, stable sub-code dithering and native RGB8 PPM or stored-block PNG output.

The sample setting controls depth traversal density. Neighbor filtering reduces aliasing of emission. Neither setting represents independent path-traced samples. Geometry, samples, exposure and dithering are independent of frame number except through the physical fields.

## Periodicity and execution

Advancing t by ten seconds subtracts one turn from p. All carried lattice row counts and profile harmonics are integers. Rock, camera, light direction and dither are fixed. Every subsequent visibility and shading decision depends only on these periodic fields and fixed inputs. Visibility changes and fold cusps need not be differentiable everywhere. The unwrapped endpoint and local derivatives are tested separately. No frame history, playback reversal, video blend or endpoint copy is used.

The ordinary Kujo VM controls bounded batches and validates cache signatures. The scalar kernel can run in that VM or be compiled offline with the existing experimental numeric backend. Build and execution are separate. No V2 compiler or runtime patch is needed. See V2_VERIFICATION.md for the checks.
