# webgl2-texture-punning

A WebGL2 test page that checks whether integer bit patterns survive being stored in 32-bit float textures and read back with `floatBitsToUint` / `floatBitsToInt`.

Open `index.html` in a browser (or serve it, e.g. via GitHub Pages) and press **Run tests**. Each test uploads the same 65,536 bit patterns (denormals, ±0, ±inf, quiet and signaling NaNs, boundary values and random values) and compares the bits that come back, reporting mismatches by input class and by what happened (flush to zero, NaN quieted, NaN payload changed, rounded to fp16, …).

## Tests

**Core** (cast straight from the fetch, the pattern you would ship):
- upload paths: `texImage2D`, `texStorage2D` + `texSubImage2D`, pixel unpack buffer, R/RG/RGB/RGBA32F, 2D array textures
- lookups: `texelFetch`, `texture()` with NEAREST, `textureLod`
- sampler precision: no qualifier (lowp by default in fragment shaders) and mediump
- bit tricks after the cast that a compiler may turn back into float ops: sign/abs masks, copysign shapes, field extraction, inf/NaN/zero/denormal tests, selects between casts
- vertex stage: cast in the vertex shader from a texture fetch or a float attribute
- integer controls (RGBA32UI texture, integer attribute)

**Extra** (off by default; the value passes through float operations before the cast): LINEAR filtering, arithmetic and selects on the float, float varyings, `isnan`/`isinf` classification, building the data through JS Numbers.

There is also a range sweep for running any test over a span of the 32-bit space (up to all 2³² patterns), and a plain-text report to copy and compare across devices.

## Known result: llvmpipe

On Chrome → ANGLE → Vulkan → llvmpipe, every way of writing "is ±0" on the integer bits (`(u & 0x7FFFFFFF) == 0`, `(u << 1) == 0`, `u == 0 || u == 0x80000000`, split exponent/mantissa checks) returns true for denormal patterns, even when the data comes from an RGBA32UI texture. Hiding the mask behind a uniform avoids it. The likely cause is the optimizer canonicalizing the test into a float compare against 0.0 that then runs with denormals treated as zero.
