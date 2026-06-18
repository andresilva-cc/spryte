# Benchmark

The encoding bake-off: have a frontier LLM author the same subject in several
**text/code encodings**, render each deterministically to a PNG, and compare.

## Encodings under test

| Encoding | The LLM emits… | Renders via |
|---|---|---|
| `char-grid` | a palette + a 2D grid of single-char symbols | direct symbol→color map |
| `rle` | palette + run-length rows (`5. 3R 8.`) | expand runs per row |
| `draw-ops` | palette + ordered `rect` / `line` / `pixel` ops | paint ops onto a fixed canvas |
| `svg` *(planned)* | SVG paths/shapes | rasterize → downscale → palette-snap |

## Method (fair comparison)

- **Subject held constant** across encodings; only the format spec differs.
- **Equal best-effort scaffolding** for every encoding: a worked exemplar in that
  format, a coordinate/counting aid, and an enforced silhouette-first plan.
- **Same frontier model**, fixed canvas + palette budget, N repeats per cell.
- Deterministic metrics (dim-correctness, palette adherence, symmetry) **plus**
  visual judging — visual quality leads, since strict dim-checks over-penalize a
  cosmetically-minor 1-row drift.

## Headline result

`draw-ops` is the reliable default (100% dim-exact; cannot drift) and wins
stroke/shape-decomposable subjects. `char-grid` is the specialist for
soft/dithered/chaotic texture (fire, smoke, water, clouds). `rle` collapses at
≥32px (its run counts stop summing to the width). See the top-level README and
`docs/` for the full write-up.

*(Harness code lands here — currently the runnable scaffold is being ported out
of the prototype.)*
