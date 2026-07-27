# blackhole

A black hole renderer with HDR bloom, written as a Shadertoy-compatible GLSL shader.

## Structure

| File | Description |
|---|---|
| `image.glsl` | Image (final) buffer — tonemapping, HDR bloom composite, and color grading |

The core ray-marching / rendering logic lives in **Buffer A** (not yet uploaded).  
The bloom pipeline (Buffer B/C/D and the Image buffer) is adapted from sonicether's  
[*Gargantua With HDR Bloom*](https://www.shadertoy.com/view/ldK3Wh).

## Safety notes

The `image.glsl` shader has been reviewed for correctness:

- **No division by zero** – In `BicubicTexture`, the `s` components are sums of
  adjacent cubic B-spline weights for `fx in [-0.5, 0.5)`, which are always strictly
  positive (≈ 0.08 – 0.92).  The later `sx`/`sy` denominators equal the full
  weight sum, which is identically 1.0, so no divide-by-zero is possible.
- **No overflow** – The Reinhard tonemapping operator (`color / (1.0 + color)`)
  has a denominator ≥ 1, and all subsequent `pow` calls operate on `saturate`d
  values in [0, 1].
- **GPU sandboxed** – GLSL shaders execute entirely on the GPU and cannot access
  host memory, files, or the network.
- **Attribution** – The adapted bloom code retains the original attribution to
  sonicether in the source file comments.