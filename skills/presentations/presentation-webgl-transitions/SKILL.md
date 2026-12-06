---
name: presentation-webgl-transitions
description: Build cinematic slide transitions and scene-based slides with WebGL (three.js + GLSL) inside a single self-contained HTML deck — fold into a paper boat, wash away with water, split-flap board, ink slam, bokeh daybreak, CRT line collapse, paper tear, portal into a 3D pile. Use when the user wants a deck whose slides or transitions go beyond CSS (shaders, physics-like paper, light, post-processing), or asks to reproduce effects like the "The Last Boring Slide" deck.
---

# WebGL slide transitions and scenes

Some decks are not a stack of DOM slides: every slide is a **scene rendered into one `<canvas>`** and every
change of slide is a **shader that mixes two rendered images**. This skill explains how to build that, from the
engine down to ten concrete transitions. It complements the DOM template in `presentations/_template/`; it does not
replace it. Use it only when CSS transitions are not enough (paper that folds, water that refracts, light that
blooms) — otherwise stay with `presentation-create` and `presentation-slide`.

Read these before writing code:

- [`references/architecture.md`](references/architecture.md) — the engine: render loop, scenes, beats, text, post-processing, presenter UI, headless/export.
- [`references/transitions.md`](references/transitions.md) — every transition described step by step (timeline, geometry, shading, sound, cost).
- [`references/recipes.md`](references/recipes.md) — small, original GLSL/JS building blocks to implement them.
- [`references/source-reference.md`](references/source-reference.md) — the deck these learnings came from, and what may or may not be reused.

## The model in one paragraph

A deck is a list of **scenes**. Each scene renders itself into an offscreen texture at the current progress of
its **beats** (the clicks inside the slide). When the presenter advances past the last beat, the engine renders
the outgoing scene into texture **A**, the incoming scene into texture **B**, and runs a **transition** that
receives `A`, `B` and a progress `p ∈ [0,1]` and writes the final frame. Transitions are chosen per scene
(`enterWith: "fold"`), have their own duration, and may ask either scene for extra information (an **anchor**
point where something should land, or the **portal** quad where a slide sits inside a 3D world). A single
post-processing pass (bloom, tone mapping, grain, vignette) and a dithered present pass finish every frame.

## Steps

1. **Decide that WebGL is worth it.** It costs a lot more than CSS: a GPU, careful text rendering, a fallback
   for projectors and PDFs. Good reasons: one or two signature moments, a talk about craft or "boring slides",
   a keynote. Bad reasons: decoration on every slide. Mix: a mostly static deck with 3–5 special transitions.
2. **Set up a single HTML file**: one `<canvas id="stage">`, one `<div id="ui">` for DOM overlays (notes, overview,
   help, loading bar), fonts embedded as base64 `@font-face` (WOFF2), three.js inlined or pinned from a CDN
   (MIT — keep its license comment), and the deck code in one module. See architecture §1.
3. **Build the engine before any effect** (architecture §2–§6): fixed 1920×1080 virtual stage, `gfx.target()` /
   `gfx.pass()` helpers, the scene/beat state machine, keyboard + click + touch navigation, `?headless` mode.
4. **Write scenes as plain objects** with `create()` returning `{ enter, exit, update(st), render(out, st) }`.
   Text goes through an instanced glyph renderer so it can rise, blur, scatter per letter (architecture §4).
5. **Add transitions one at a time** from `references/transitions.md`. Each is a function
   `(gfx) => ({ dur, render(A, B, p, out, ctx) })`. Start with `fade`, then pick the signature ones.
6. **Finish every frame** with the post pass (architecture §5): AgX or ACES tone map, bloom only on true
   highlights, grain ≤ 0.04, vignette ≤ 0.3, then dither on present so gradients do not band.
7. **Quality tiers**: measure the first frames (`gfx.time()`), drop render scale (`q` 1 → 0.75 → 0.5) and the
   expensive passes (bokeh taps, shadow maps, mip blends) on weak GPUs. Never drop a beat or a transition.
8. **Export and fallback**: `?headless` + `preserveDrawingBuffer` lets headless Chrome step to each beat and
   screenshot (see `presentation-export`). Ship a PDF of those frames for when WebGL is not available.
9. **Check** with `presentation-check-visual` (renders) and by playing every transition forwards and backwards
   at least once on the projector machine; watch for 60 fps, text crispness and colour space (sRGB vs linear).

## Rules that matter

- **Work in linear colour, present in sRGB.** Decode textures with `toLin`, tone-map once, encode once.
- **Render scenes at the size they will be seen.** Targets scale with the canvas (`scale` relative to `W×H`);
  park (shrink to 2×2) the targets of scenes that are not on screen.
- **Transitions are pure functions of `p`.** No accumulated state, so scrubbing backwards (←) replays the
  transition in reverse for free and headless export is deterministic. Randomness comes from seeded hashes.
- **Ease inside the transition, not outside.** The engine passes linear `p`; each transition splits it into
  phases with `remap(p, a, b)` and its own easing (smootherstep, out-expo, spring).
- **Sound is part of the transition.** A short synthesized sfx (paper, whoosh, thud, boom) is triggered at the
  phase boundaries; continuous parameters (wind, tension, hum) follow `p`. Everything works muted.
- **Text must stay sharp.** Rasterize glyphs at device pixel ratio × stage scale, re-raster on resize, never
  scale a bitmap of text up.
- **Respect the audience's eyes.** No full-screen flashes brighter than the slide, no strobe faster than 3 Hz,
  keep shake under ~1% of the screen and under half a second.
