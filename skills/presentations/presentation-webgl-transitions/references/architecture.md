# Architecture of a WebGL deck

Learnings extracted from studying a production WebGL deck (see `source-reference.md`). Everything below is a
description of the design and of original code written for this repository, not a copy of that deck.

## 1. One self-contained HTML file

| Part | How it is shipped | Why |
|---|---|---|
| Fonts | `@font-face` with `src:url(data:font/woff2;base64,…)`, also exposed to JS (`window.__FONTS`) so `FontFace` can load them before the first raster | Offline, no flash of fallback text inside textures |
| Thumbnails | One base64 JPEG per scene (`thumb-<sceneId>.jpg`) | The overview grid and presenter "next slide" preview without rendering every scene |
| three.js | Inlined minified build, license comment kept | Single file; WebGL2 + GLSL 3 (`#version 300 es`) |
| Deck code | One bundle: engine, text, post, audio, scenes, transitions | No build step needed to open it |
| DOM | `<canvas id="stage">` + `<div id="ui">` with `.notes`, `.over`, `.help`, `.toast`, `.load` | Everything visual is the canvas; the DOM only carries UI that needs text selection or accessibility |

The file is big (tens of MB is fine for a keynote; aim for < 15 MB if it will be emailed). Subset fonts to the
glyphs used and keep thumbnails at ~480 px wide.

Bootstrap shape (names are ours):

```js
startDeck({
  scenes: [office, tower, boat, loop, swarm, dominoes, calendar, lamp, selectall, aim, futures, pile, questions],
  transitions: { fade, "portal-in": portalIn, "portal-out": portalOut, fold, wash, flaps, slam, daybreak, line, tear },
  makeAudio,
  headless: new URLSearchParams(location.search).has("headless"),
});
```

## 2. Graphics layer (`gfx`)

A thin wrapper over a `WebGLRenderer` (`antialias:false`, `alpha:false`, `powerPreference:"high-performance"`,
`autoClear:false`, `preserveDrawingBuffer` only in headless). Enable `EXT_color_buffer_float`,
`EXT_color_buffer_half_float`, `OES_texture_float_linear` so render targets can be half-float (HDR).

- `gfx.target({ scale=1, w, h, samples, depth, type=HalfFloat, filter=Linear, wrap=Clamp, mips })` — creates a
  render target sized relative to the canvas (`scale`) or fixed (`w,h`). The helper keeps a registry so
  `resize()` resizes all relative targets, and `park(owner, true)` shrinks a scene's targets to 2×2 while it is
  off screen (huge VRAM saving with 13 scenes).
- `gfx.pass(fragmentSource, uniforms, { blending, defines })` — a full-screen triangle (3 vertices covering
  the viewport, cheaper than a quad) with a common header: `in vec2 vUv; out vec4 o; uniform vec2 uRes; uniform float uTime;`.
  Returns `{ u, render(target, clear) }`. Almost every effect is one or more passes.
- `gfx.copy(src, dst)`, `gfx.draw(scene, camera, target, { clear, color })`.
- `gfx.time(fn, n)` — runs `fn` n times between two 1-pixel `readPixels` (which force a GPU sync) and returns
  ms per call. Used once at start to choose the quality tier.

Shared GLSL chunks are plain strings concatenated in front of shaders: integer-free hashes (`hash11/12/13/21/22/33`),
value noise and 5-octave fbm (2D and 3D, rotated octaves), SDFs (`sdBox`, `sdTorus`, `sdRound2`, `sdCapsule`,
`sdSeg2`, smooth min), `rot2`, colour (`toLin`, `toSrgb`, `luma`, `blackbody(kelvin)`).

JS helpers mirror them: `clamp`, `lerp`, `remap` (`(x-a)/(b-a)` clamped), `smoothstep`, `smootherstep`, an
easing table (`lin, in2, out2, in3, out3, io3, in4, out4, io4, in5, out5, inExpo, outExpo, ioExpo, inBack,
outBack, spring`), a seeded PRNG (mulberry32-style), a 1D value noise and frame-rate-independent damping
`1 - exp(-k*dt)`.

## 3. Stage, scenes and beats

**Virtual stage.** Everything is laid out on a 1920×1080 canvas of "units". An orthographic camera maps units to
the screen; on non-16:9 screens the visible rect grows (`x0,y0,x1,y1`) instead of letterboxing, so scenes can
bleed to the edges. `toClip`/`fromClip` convert between units and clip space (needed for anchors and portals).

**Scene object.**

```js
const boat = {
  id: "boat", title: "The paper boat", enterWith: "fold",
  hud: { color: "#111", font: "mono" },            // colour of the slide counter / HUD drawn on top
  beats: [ { dur: 1.2 }, { dur: 0.8, delay: 0.2 }, { dur: 2, hold: true }, { page: true } ],
  notes: ["Speaker note for beat 0", "…"],
  create(api) {                                    // called once, lazily, before first render
    const title = api.text("Ship it.", { font: "serifIt", size: 160, align: "center", x: 960, y: 480 });
    return {
      enter(st) {}, exit(st) {},
      update(st) { title.show(st.k(0), { style: "rise", by: "word", q: st.k(3) }); },
      render(out, st) { /* draw into the target `out` */ },
      resize() {}, pointer(type, x, y) {},
      anchor: () => ({ x: 1220, y: 640, size: 380, angle: -0.1 }),   // where an incoming object should land
      portal: { in: (p) => ({ c: [[x,y],…4], a: 1, shade: 0 }), out: (p) => … },
    };
  },
};
```

**Beats.** A beat is one click. `dur` is how long its animation runs after the click, `delay` an offset,
`hold` keeps the scene waiting (no auto-advance), `page` marks a page break used by the overview grid.
The state `st` passed to `update` gives:

- `st.k(i, t0=0, t1=1, ease)` — eased progress (0→1) of beat *i*, optionally sub-ranged. This is the workhorse:
  every property of a scene is a function of a few `st.k()`.
- `st.at(i)` — whether beat *i* has been reached; `st.p[]` raw progress; `st.since()` seconds since the last click.
- `st.enter`/`st.exit` (0→1 during the transitions), `st.t`, `st.dt`, `st.dir` (+1/−1), `st.mouse`, `st.q`
  (quality), `st.beat` (index).

Because everything is derived from beat progress, going back (←) just animates progress back; there is no
imperative undo. Clicking fast skips: the engine completes the pending beat instantly before starting the next.

**Scene API (`api`).**

- `api.text(str | spans, opts)` → a text block (see §4).
- `api.overlay()` → a 2D layer drawn in stage units, for UI-like elements.
- `api.SelectBox` → a reusable "selection rectangle" with handles, used by the "select all" slide.
- `api.sfx(name, { gain, pitch, pan })` and `api.audio.param(name, value)`.
- `api.snapshots[id]` → the last rendered texture of another scene (used by the "pile" scene, which shows all
  previous slides lying in 3D).
- `api.asset(name)` → embedded images.

## 4. Text as instanced glyphs

Text is the hardest part of a WebGL deck. The approach that works:

1. **Layout on the CPU** with a 2D canvas `measureText`: split into glyphs, words and lines; support mixed
   spans (font/size/colour per span), `maxWidth` wrapping on spaces, `align` (left/center/right),
   `valign` (top/middle/bottom/base), `leading`, `tracking`.
2. **Rasterize** each glyph into an atlas canvas at `devicePixelRatio × stageScale × raster` (cap ≈ 6×), with
   padding proportional to size so blur and glow do not clip. Upload as an RGBA texture, linear filtering, no
   mipmaps. Re-raster when the scale changes (resize, fullscreen).
3. **Draw one instanced quad per glyph.** Per-instance attributes: rect, atlas UV, translation (dx, dy),
   scale, rotation, alpha, blur radius, clip flag, skew, colour, per-axis scale, line top/bottom. The fragment
   shader samples alpha inside the glyph's cell (outside = 0, so atlas neighbours never bleed), does a 28-tap
   golden-angle disc blur when `blur > 0`, and optionally clips to the line box (for "rise from behind a mask").
   Premultiplied alpha blending.
4. **Animate per glyph** with a callback `(glyph, out) => { out.dy = …; out.alpha = … }`, which fills the
   instance buffer. Presets on top of it (`block.show(p, { style, by, stagger, q })`):
   - `rise` — each unit slides up from below its line box, clipped (classic editorial reveal);
   - `blur` — fades in from a blur of ~0.28 × size with a slight drift and scale;
   - `fade`, `type` (on/off typewriter), `scatter` (from random directions with spin), `track`
     (letters converge horizontally), `drop` (falls in with an overshoot).
   `by` = `glyph | word | line`; `stagger` ∈ [0,1] spreads units over the timeline; `q` is the exit progress
   (the same preset played out).
5. **Text in 3D.** The same block can be parented to a 3D group (`in3D(scale)`), switching the shader to linear
   colour and a Y flip, so titles can sit on objects in a 3D scene and receive depth testing.

## 5. Post-processing and present

One `gfx.post(src, dst, opts)` pass per scene frame:

- **Bloom**: 6-level downsample chain (½, ¼ … 1/64) with a 13-tap filter; the first level applies a soft
  threshold on max(r,g,b) and a luminance compression (prevents fireflies); upsample with a 3×3 tent and add.
- **Composite**: optional radial chromatic aberration, add bloom (with "halation": bloom tinted red/blue
  outwards), exposure, tone map (`agx` default, `aces`, or `none`), encode to sRGB, contrast, saturation,
  lift/gain, vignette by aspect-corrected radius, optional fade to a colour, film grain weighted to mid-tones
  (`(1 - |luma-0.5|)`) and animated by time.
- Typical settings per scene: `{ exposure: 1, bloom: 0.2, threshold: 1, radius: 0.85, tone: "agx", contrast: 1.05,
  saturation: 1, vignette: 0.2, grain: 0.03 }`.

**Present** to the screen with a last pass: triangular-PDF dither (two hashes minus 1, divided by 255) to kill
banding, pure white kept pure white, plus a global `black` uniform for fade-to-black (B key).

## 6. Presenter features

- Keys: → / space / click next beat, ← previous, Home/End, number + Enter to jump, `O` overview (grid of
  thumbnails, `page` beats as separate cards), `N` notes (DOM panel with the current beat's note), `B` black,
  `M` mute, `F` fullscreen, `?` help. Mouse idle hides the cursor (`body.idle`).
- Touch: swipe left/right.
- Toast messages for state changes (muted, quality tier).
- Loading bar while fonts load, shaders compile (`compileAsync` / `KHR_parallel_shader_compile`) and the first
  frame of each scene warms up — warm up all transitions before the talk to avoid a hitch on first use.
- `?headless`: no audio, no idle timer, deterministic time stepping, `window.deck.goto(scene, beat, t)` exposed
  so an export script can screenshot each state.

## 7. Audio

`makeAudio()` builds everything with the Web Audio API — no audio files:

- **One-shots** synthesized from noise and oscillators: `paper` (band-passed noise bursts with a crackle),
  `whoosh` (noise through a sweeping band-pass), `thud` / `boom` / `sub` (pitched-down sine with fast decay),
  `snap`, `click`, `tick`, `type`, `creak` (slow FM), `shimmer` (detuned sines), `rise` (sweep up), `select`.
  Each takes `gain`, `pitch` (playback-rate-like detune) and `pan`.
- **Continuous parameters** (`tension`, `wind`, `speed`, `hum`) drive looping beds whose filter and gain follow
  the animation, so a transition can "breathe".
- Start the `AudioContext` on the first user gesture; everything must still work muted.

## 8. Transition plumbing

```js
// engine side, per frame while a transition runs
const T = transitions[next.enterWith || "fade"];
const p = clamp((now - t0) / T.dur);           // linear; the transition eases internally
renderScene(prev, A); renderScene(next, B);     // both scenes keep animating during the transition
T.render({ A, B, p, out, from: prev, to: next, dir, gfx, sfx });
```

- Going backwards plays the same transition with `p` from 1 to 0 (or uses a mirrored variant).
- **Anchors**: the incoming scene can expose `anchor()` → `{ x, y, size, angle }` in stage units; transitions
  that carry an object (the paper boat in `fold`) fly it there, so the object becomes part of the next slide.
- **Portals**: a scene can expose `portal.in(p)` / `portal.out(p)` returning the four clip-space corners of where
  the other slide should appear, plus alpha and shade. The portal transitions draw slide A (or B) as that warped
  quad on top of the other scene — this is how a slide "falls into" a 3D pile of previous slides.
- Common helpers used by many transitions:
  - **multisample target** for anti-aliased geometry passes;
  - **linear mip chain** of A or B (manual downsample, not `generateMipmap`) to sample blurred versions
    by LOD — used for refraction (wash), defocus (daybreak), minification (portal);
  - **contact-shadow mask**: render the moving object's alpha at ¼ scale, separable Gaussian blur with two radii
    (near/sharp, far/soft) and darken the background by a mix depending on height;
  - **homography from 4 corners** (solve the 3×3 projective map) to texture a quad in perspective without a
    3D camera;
  - **coverage AA** for warped quads: compute signed distance to the quad edges in pixels and use it as alpha.
