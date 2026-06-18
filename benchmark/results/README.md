# Benchmark results — run archive

The actual rendered outputs behind Spryte's findings. Every PNG here was produced
by a frontier LLM emitting a **text/code** encoding (no diffusion), rendered by a
deterministic stdlib rasterizer. Kept for provenance — these are the runs the
README's "router" conclusion is drawn from.

## How to read a bake-off sheet

Each sheet is one subject. **Rows, top → bottom:**

1. **char-grid** (blue tab) — palette + 2D character grid
2. **RLE** (green tab) — run-length-encoded rows
3. **draw-ops** (orange tab) — JSON `rect` / `line` / `pixel` ops

**Columns, left → right = independent repeats** of the same prompt (shows
reliability/variance — not animation).

## Folders

| Folder | What | Notes |
|---|---|---|
| `01-hand-authored/` | proof-of-concept: a human-readable model placing every pixel by hand | sprites, a 32² knight, a 4-frame bounce + GIF |
| `02-bakeoff-cut1/` | first bake-off, 3 subjects × 3 encodings × 5 repeats | heart, swordsman, flame |
| `03-bakeoff-cut2/` | expanded, 10 subjects × 3 encodings × 8 repeats | grouped: icons / characters / organic-fx |
| `04-bakeoff-scaffolded/` | the **fair** run — equal best-effort scaffold (worked exemplar + counting aid + enforced plan) for all encodings | sword, coin, swordsman, robot, flame, smoke |
| `05-organic-variety/` | char-grid vs draw-ops across 6 *different* organic families | water, cloud, grass, fish, mossy rock, cat |

## What the runs show

- **`draw-ops`** is 100% dimension-exact (the canvas is fixed, so it cannot drift)
  and wins **stroke/shape-decomposable** subjects — icons, characters, robots, and
  organic-but-structured ones (grass blades, fish, rocks). The reliable default.
- **`char-grid`** is the specialist for **soft / dithered / chaotic texture** —
  fire, smoke, water spray, clouds, gradients — where per-pixel control beats clean
  shapes. It drifts ~half the time at ≥32px (usually a cosmetically-minor 1-row
  wobble), so visual judgment must outweigh strict dimension checks.
- **`RLE`** collapses at ≥32px: the model can't keep each row's run-counts summing
  to the width, and the sprite smears. Dropped from `05-`.

The dividing line is **"can the subject be built from clean strokes/shapes?"** —
not organic-vs-geometric. See the top-level `README.md` and `docs/` for the
write-up.
