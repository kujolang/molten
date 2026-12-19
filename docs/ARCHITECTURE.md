# From time to pixels

The canonical renderer is a single Kujo translation unit. Functions above the argument block are also used by the numerical tests. The stock VM parses and executes the entire program. For production, the separate numeric compiler lowers the same source with the Kujo lexer and parser to typed LLVM IR ahead of time. Clang compiles IR offline. A small Rust host supplies checked numeric storage, bytes, arguments and file I/O. It has no concept of image dimensions, simulation or materials. Neither the controller nor the renderer generates another language at runtime. Review tooling reuses the Kujo PNG section in another Kujo entry point.

## Camera and geometry

Projection is orthographic, with screen coordinates x and y cos(θ) − z sin(θ), sin(θ) = 0.42. Higher z wins at a fixed screen position. HERO uses a two-unit square, MACRO moves down and narrows the field, WIDE expands it. The shorter axis fixes pitch. Horizontal bounds exclude rays outside cylinder radii. A front root, annular plane and back root distinguish casing, lip and refractory wall. Three damped elevation evaluations approximate the fluid intersection. This can miss a steep fold. The tap is a stack of circular sections and side supports. Groove, fastener and KUJO engraving masks are shaded in object coordinates. No separate logo artwork is embedded. Far structures are projected procedural planes.

## Dynamics

The drop coordinate d gives speed sqrt(1.4² + 2gd) with g = 9.81 and flight time (speed − 1.4)/g. Mean jet area is inversely proportional to speed. Corrugations and drift perturb the mean, so instantaneous flow is approximate. The stream uses projected circular slices with radius variation and a rotating noise pattern. Each scanline caches the common flight geometry.

Wave height superposes a negative pressure well, raised ring, radial travelling modes, an inward wall term, short waves attenuated near the cooler wall and an edge meniscus. A phase derivative proxy represents wave momentum. A steady reservoir assumes equal mean inflow and unseen outflow. There is no cumulative mass state. No PDE integration, CFL limit, conserved volume proof, no-flux wall solve or convergence iteration is claimed. Heights are evaluated directly, independently of frame order. The temperature proxy in kelvin combines distance loss, impact reheating, wave elevation, circulation and a slope-broken slag mask. An exponential radiant response drives linear RGB. This is an art-directed thermal model, unsuitable for plant engineering.

The 5,200 slots use hashed birth times, launch directions, size and velocity. Wrapped elapsed age is in [0,10). With linear drag k, travel factor is (1−exp(−k age))/k. Vertical motion adds g/k to launch speed then subtracts g age/k. Surface and low wall hits suppress visibility, without persistent collision history or bounce. Cooling and lifetime fade modulate capsule-shaped shutter trails. Droplets, small sparks, primary sparks, embers and dust share scalar temporaries. Depth testing uses the projected head depth throughout a streak.

## Light and film

The casing responds to a pulsing positional source, inverse squared distance with finite core, normal alignment, edge highlights, cool reflection streaks, scratches and grain. Liquid normals come from forward differences. The specular lobe approximates the environment. Smoke is layered advected value noise with a local veil, haze and analytic scatter. No volumetric path tracing or exact GGX. Refraction deflects horizontal sample positions near the plume. A four-neighbour HDR threshold halo and analytic source glow precede the fitted ACES curve, piecewise sRGB conversion and RGB8 quantization. Spatial sample offsets are fixed across frames.

The 12 diagnostic modes in order show normals, depth, material, temperature, speed proxy, particle energy, thermal emission, direct light, reflection, smoke, traversal class and samples. They are visual aids. Traversal class and particle energy are not hardware counters or literal population counts.

## Closure and encoding

All oscillators use integer harmonics of 2π frame/300. Flight delay and fixed spatial phase do not change period. The absolute frame argument reaches 300 without reduction. Only particle age wraps and maximum life is below ten seconds. Neither camera nor exposure, static hash field or spatial sampling changes across the seam. Float roundoff can remain even when quantization hides it. The executable rejects non-finite integer conversion, but does not instrument every intermediate.

PPM uses P6. PNG rows have filter zero. One IDAT wraps stored blocks of at most 65,535 bytes with little-endian LEN and NLEN. A rolling Adler-32 finishes zlib. CRC32 covers each chunk type and payload, with fixed IEND. The encoder retains one frame and its output, never a sequence. At 1200 square the four f64 planes alone require 46,080,000 bytes. Stored RGB data and encoded output add about 8.64 MB before allocator capacity. Compression could reduce disk use, at a CPU cost. The review sheet reader only understands this exact stored layout.
