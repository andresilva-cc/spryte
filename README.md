# Spryte

**Can an LLM draw? Pixel art as text and code — no diffusion.**

![Sprites authored by an LLM as text](gallery/hero.png)

Spryte is an experiment, a benchmark, and a tiny CLI built on one question:

> Can a large language model author pixel-art sprites by **writing them** — as a
> character grid, run-length rows, JSON draw-ops, or SVG — instead of generating
> pixels with a diffusion model?

Every sprite above was produced by an LLM emitting *text* (a grid of palette
symbols, or a list of drawing ops), which a tiny deterministic renderer turns
into a PNG. No image model touched them. A 16×16 sprite is ~300 output tokens —
the grid *is* the compression.

## The finding: a router, not a winner

We ran a head-to-head bake-off across encodings and subjects. There's no single
best encoding — **the winner depends on whether the subject decomposes into clean
strokes/shapes:**

| If the subject is… | …the encoding that wins | examples |
|---|---|---|
| **stroke / shape decomposable** | **draw-ops** (JSON rect/line/pixel) | icons, characters, robots, grass, fish, rocks |
| **soft / dithered / chaotic texture** | **char-grid** (palette grid) | fire, smoke, water, clouds, gradients |
| (anything) | **not RLE** | run-length rows can't keep their counts summing to width and smear at ≥32px |

`draw-ops` can't drift (the canvas is fixed) so it's the reliable default; the raw
pixel **grid** is the specialist for things that are *supposed* to look messy.

![Characters: char-grid vs RLE vs draw-ops](gallery/bakeoff-characters.png)
![Grass: draw-ops wins organic too](gallery/bakeoff-grass.png)

*Rows top→bottom: char-grid · RLE · draw-ops. Columns are independent repeats.*

## Why text instead of diffusion?

- **Editable & version-controllable** — a sprite is a code change you can diff, tweak, and re-render deterministically.
- **True grid- and palette-lock by construction** — exactly what diffusion pixel-art models struggle to guarantee.
- **Cheap to re-render** and trivially consistent across a set/animation.
- …and honestly, it's a fun question.

> Honest scope: this is a research + benchmark + curiosity project, not a
> Midjourney replacement. Diffusion still wins on polish, detail, and photoreal.
> Spryte is about what falls out when you make a *language* model draw with *language*.

## The CLI (planned)

```bash
npx spryte "a knight"      # routes to the best encoding, writes knight.png
```

## Repository

| Path | What |
|---|---|
| `benchmark/` | the encoding bake-off harness + results |
| `gallery/` | sample outputs |
| `docs/` | the write-up / essay |

## Status

Early and experimental. Roadmap:

- [ ] Add **SVG** as a fourth encoding (vector + resolution-independent)
- [ ] Ship the `spryte` CLI (router + renderer)
- [ ] Animation support (rig + keyframes)
- [ ] Write up the full benchmark essay

## License

[MIT](LICENSE) © André Silva
