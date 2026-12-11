# The transitions, one by one

Each transition receives the outgoing slide **A**, the incoming slide **B** (both already rendered, both still
animating), and a linear progress `p ∈ [0,1]`. Below: what the audience sees, then how it is built — timeline,
geometry, shading, sound and cost. Durations are the ones used in the reference deck; treat them as a starting
point. `remap(p,a,b)` = clamp((p−a)/(b−a)); "phase a–b" means that part of `p`.

| Name | Duration | Feeling | Used for (in the reference deck) | Cost |
|---|---|---|---|---|
| `fade` | ~0.8 s | neutral | default between scenes | trivial |
| `portal-in` | 3.2 s | slide becomes an object in a 3D world | into the "You are here" pile | medium |
| `portal-out` | 2.8 s | the camera leaves the world through a slide | from the pile into "Any questions?" | medium |
| `fold` | 3.4 s | origami: slide folds into a paper boat | between earlier scenes; the boat lands on the next scene's anchor | high |
| `wash` | 2.6 s | a wave of water wipes the slide | between two scenes | high |
| `flaps` | 2.6 s | airport split-flap board | between two scenes | medium |
| `slam` | 1.9 s | the next slide is stamped like a printing press | between two scenes | medium |
| `daybreak` | 3.4 s | defocus into bokeh, bokeh become stars, refocus | into "select all" | high |
| `line` | 2.4 s | old CRT TV switching off and on | into "aim" | low |
| `tear` | 2.8 s | the slide is ripped in two and falls away | into "futures" | high |

---

## fade

The baseline. A crossfade in linear space with a smootherstep curve, optionally with a tiny exposure dip
(0.9 at the middle) so two bright slides do not look washed out half-way. Always provide it: it is the fallback
for low-quality tiers, reduced-motion users (`prefers-reduced-motion`) and any scene without `enterWith`.

---

## portal-in (3.2 s) and portal-out (2.8 s)

**What you see.** *In:* the current slide detaches from the screen, shrinks and tilts in perspective, and flies
into a 3D world where it lands as one more sheet on a long pile of the previous slides laid out along a curve
("You are here"). *Out:* the reverse idea — the camera dives into one slide of the world until it fills the
screen and becomes the next slide.

**How.**

1. The 3D scene (B for `in`, A for `out`) is rendered normally; it owns a `portal.in(p)` / `portal.out(p)` hook
   that returns **four clip-space corners**, an alpha `a` and a `shade` (darkening as the sheet turns away
   from the light). The scene knows where its sheet is in 3D, projects the corners with its camera and returns
   them. In the pile scene the previous slides are placed along an exponential curve receding into depth, each
   one textured with `api.snapshots[id]` (the real last frame of that scene).
2. The transition draws the flat slide as a **quad warped by a homography** computed from those four corners.
   Per pixel: invert the homography to get the slide UV, discard outside [0,1]², alpha = coverage from the signed
   distance to the four edges in pixels (crisp, anti-aliased edges without MSAA).
3. **Minification**: when the sheet is small, sampling the full-resolution slide aliases; estimate the screen
   footprint of one texel (derivatives of the UV) and blend between levels of a **linear mip chain** of the
   slide.
4. Shade = mix toward black by `shade`, plus a faint edge highlight; a soft contact shadow under the sheet when
   it lands.
5. If a scene does not provide the hook, a **default fly-away quad** is used: the slide scales down to ~35%,
   rotates ~15° around Y and ~6° around Z with perspective, drifts off-centre and fades — enough to sell "it went
   somewhere".

Timeline: phase 0–0.15 the slide lifts (scale 1→0.97, shadow appears); 0.15–0.8 it travels on an eased path
(out-cubic in position, in-out on rotation); 0.8–1 it settles with a small overshoot and the world camera
finishes its own move. Sound: `whoosh` at start, `paper` + soft `thud` at landing.

---

## fold (3.4 s) — slide → paper hat → paper boat

**What you see.** The slide becomes a sheet of paper. It folds in half, the corners fold down into a paper hat,
the hat is opened and flattened, folded again and pulled open into a **paper boat**, still printed with the
slide. The boat glides over to a spot in the next slide and becomes part of it.

**How.**

- **Geometry by polygon clipping, not a mesh simulation.** The sheet is a polygon in its own 2D paper space.
  Each fold is a line (a **crease**); folding = clip the polygon by the crease line, reflect the part on one
  side across the line, and lift it on a higher **z-layer**. The sequence of named creases follows the real
  origami: centre fold, left/right corner folds (`tfl/tfr`), brim folds front/back (`bf/bb`), then the
  "open and flatten" steps (`cr/cl`, `tbl/tbr`). Each fold has its own sub-range of `p` and an angle eased from
  0 to π; mid-fold, the flap is drawn rotated around the crease in 3D (cos of the angle squashes it towards the
  crease, sin lifts it towards the camera).
- **Rendering**: each layer is a textured polygon; the UV of every vertex is its original position on the flat
  slide, so the printed content follows the paper exactly. The **back side** of the paper (any layer whose
  winding flips) shows paper fibres (fbm noise, warm white) instead of the slide.
- **Lighting**: a directional light, Lambert + a little sheen; a **shadow map** with PCF (4–9 taps) so the upper
  flaps shade the lower ones; ambient occlusion faked near creases.
- **Creases** are lit lines: brighter on the convex side, darker on the concave side, with a tiny "cracked ink"
  effect where the printed content crosses a crease (ink lightened along a noisy line).
- **Ink stops before the cut edge** (a 1–2% white margin like a real print), and the **brim fades the ink** where
  the paper is folded many times.
- **Flight**: once the boat is formed (phase ≈ 0.75), it flies to the **anchor** of the next scene
  (`{ x, y, size, angle }`), scaling to `size`; a **contact shadow** (blurred alpha mask, two radii) tracks it
  on B, so it visibly lands on the next slide. B fades in underneath during 0.6–0.85.
- Sound: one `paper` crackle per fold (pitch slightly randomized, panned by the fold side), `whoosh` for the flight.

Cost: dozens of polygons per frame, a shadow map and the slide texture; fine on laptops, use the low tier
(no shadow map, flat shading) on integrated GPUs.

---

## wash (2.6 s) — water wipes the slide

**What you see.** A diagonal wave of water sweeps across the slide. Through the water the slide is refracted and
blurred; the wave's lip foams. Behind it the water drains from top to bottom, leaving rivulets, little beads
that dry out, and a few drops sliding down with trails — revealing the next slide underneath.

**How.**

1. **Height-field pass** at 0.66 resolution: the water thickness `h(x,y,p)`.
   - Wave front: a line moving diagonally across the screen; distance to it perturbed by fbm so the **lip** is
     irregular.
   - Drain: thickness falls with a top-to-bottom front that lags behind the wave, also perturbed.
   - Residue: **rivulets** (vertical streaks: noise stretched in y), **beads** at three scales (cellular/worley
     spots whose radius shrinks over time = drying), **sliding drops** (a few seeded drops that move down with
     acceleration and leave a fading **bead trail** behind).
2. **Shading pass** at full resolution:
   - Normal from the gradient of `h` (central differences).
   - **Refraction**: sample the background (A before the wave, B after) offset by the normal × thickness, with a
     **chromatic split** (r, g, b at slightly different offsets).
   - **Blur through water**: choose the mip level of a linear mip chain by thickness (thicker water = blurrier).
   - **Absorption / murk**: tint toward a dark blue-green by thickness (Beer–Lambert `exp(−σ·h)`).
   - **Fresnel** reflection of a vertical sky gradient, plus a **specular** highlight from a fixed light.
   - **Foam** on the lip: worley noise thresholded by the wave front distance, white, slightly blurred.
3. Swap from A to B is driven by the wave front: pixels behind the front show B (under water), ahead show A.

Sound: `whoosh` with a long tail, `wind` parameter up during the wave, a few soft `tick`s for drops.

---

## flaps (2.6 s) — split-flap board

**What you see.** The slide is cut into a grid of tiles (12 rows). Tiles flip like an airport departures board,
in a diagonal wave with some randomness; each tile goes through two or three flips showing other "slides"
before settling on its piece of the next slide.

**How.**

- Grid: 12 rows, columns chosen to keep tiles ~square for the aspect. Per tile, start time = diagonal position
  (x + y) × spread + hash jitter; number of flips 2–3 from a hash.
- **Intermediate faces**: either procedural **fake slides** (blocks of title-like bars, a colour accent — cheap,
  generated in the shader) or **shuffled tiles** (the tile samples a random other tile of A or B). This is what
  makes it feel like a real board cycling through destinations.
- Each flip is a **hinged quad**: the upper half folds down around the tile's horizontal axis in perspective
  (instanced quads, one draw call). Top half shows the new face, bottom half the old one until the flap passes
  90°, as in the physical mechanism.
- Shading: the falling flap darkens with the angle (cosine), a thin dark **gap** between tiles and between the
  two halves, a little specular on the flap at ~45°.
- Sound: a `click` per flip, thinned out (not every tile) and randomized in pitch so it sounds like a real board.

---

## slam (1.9 s) — ink press

**What you see.** The next slide comes at the screen from the front with speed (motion-blurred, edges darkened)
and **hits** the current slide like a printing press: the image is printed into the paper with ink pressure,
the screen shakes, a dust ring puffs out.

**How.**

1. **Approach** (phase 0–0.45): B is drawn as a quad shrinking from very large to full screen (homography), with
   a **radial zoom blur** (8–16 samples along the direction to the centre) whose strength follows the speed, and a
   darkened rim. A stays behind as a "paper face".
2. **Impact** (≈ 0.45): `boom` + `sub`, camera **shake** (offset and small rotation driven by damped noise),
   tiny zoom punch, all decaying exponentially in ~0.4 s.
3. **Printing** (0.45–1): B appears as ink on A's paper through a **pressure front** expanding from the centre:
   ahead of the front, nothing; on the front, a **wet rim** (darker, glossier ink); behind it, the ink settles.
   **Paper tooth**: ink density modulated by fine noise so flat colours look printed, not pasted. A **ripple ring**
   distorts the image slightly as it propagates. **Dust ring**: particles (or noise in an annulus) pushed
   outward and fading; a few **fibres** (thin dark curves) in the dust.
4. At p → 1 the print fades into the clean B (so the next scene is pixel-identical when the transition ends).

---

## daybreak (3.4 s) — defocus, bokeh, stars, refocus

**What you see.** The current slide goes out of focus; its bright parts bloom into big soft **bokeh discs**. A
warm glow rises like a sunrise. The discs shrink and sharpen into **stars**, the light settles, and the next
slide comes into focus.

**How.**

- **Defocus of A**: a 40-tap **golden-angle disc** blur (sample `i` at angle `i·2.39996`, radius `√(i/N)·R`),
  with a **highlight boost** (weight samples by brightness, so bright pixels dominate like real bokeh) and a
  **cat-eye** shape toward the corners (clip the disc by a second offset disc, as with real lenses). `R` grows
  0 → max over phase 0–0.4.
- **Sun glow**: an additive radial gradient low on the screen, colour from `blackbody(2500 K → 6500 K)`.
- **Bokeh particles**: an instanced grid of 34×20 discs; each takes its colour and size from A's luminance at its
  cell (read from a small mip of A), so the discs "come from" the slide. Over phase 0.4–0.75 their radius shrinks
  and their edge hardens → points of light with a tiny twinkle: the **stars**.
- **Refocus to B**: the same disc blur on B with `R` going max → 0 over phase 0.65–1, crossfading from the stars.
- Sound: `shimmer` and `rise`, the `hum` parameter swelling and falling.

Cost: 40 taps at full resolution is heavy; on the medium tier blur at half resolution, on the low tier use the
mip chain instead of the disc.

---

## line (2.4 s) — CRT off/on

**What you see.** Like an old television being switched off: the image collapses vertically into a single
glowing horizontal line that vibrates like a plucked string, leaves a phosphor afterglow, and then the line
opens back up into the next slide.

**How.**

- **Vertical collapse**: scale the image in y toward the centre line with an in-expo curve; the content does
  not just squash — it is **pre-filtered by row averaging** at three widths (160, 20 and 2 rows) so that as the
  image gets thinner its colours average into the line's colour instead of aliasing.
- **The string**: a horizontal line whose y offset is a sum of a few **standing sine modes**
  (`sin(kπx)·cos(ωₖt)·e^(−dₖt)`), thickness and brightness peaking at the collapse; HDR values so bloom makes it
  glow.
- **Smear**: accumulate **12 exposures** of the vibrating line at sub-frame times (motion blur of the string).
- **Phosphor ghost**: the last image before collapse stays faintly and decays exponentially, slightly bluish.
- **Expansion of B**: the reverse, from the line out, with an out-expo curve and a short overshoot.
- Sound: `snap` at collapse, a short `hum` with falling pitch, `click` when B opens.

Cheap — good for low-end machines.

---

## tear (2.8 s) — paper ripped in two

**What you see.** The slide is a sheet of paper that tears from top to bottom along a ragged line. The two halves
curl outward and fall away, showing their white torn edges and dark backs, with little scraps of paper flying;
the next slide is underneath, receiving their shadows.

**How.**

- **Tear path**: a mostly vertical line from top to bottom, x offset by fbm; the tear **front** progresses
  downward over phase 0–0.5 (ease in-out), and only the part above the front is separated.
- **Fibrous edge**: the edge distance is perturbed by three octaves of noise at different scales (big wobble,
  fibres, fuzz), so the torn border looks like real paper.
- **Curl**: each half is bent around a **virtual cylinder** whose axis moves away from the tear; points beyond the
  axis wrap around the cylinder (classic page-curl mapping: arc length → angle). The halves also translate and
  rotate outward and down (gravity) during phase 0.3–1.
- **Layered edge**: a thin **white core** (paper fibres exposed by the tear), a **bevel** shading next to it, and
  the **dark backside** where the curl shows the reverse of the sheet.
- **Scraps**: 46 small polygons released along the tear, each with seeded velocity, spin and flutter, white with
  a bit of printed content.
- **Shadows on B**: render the alpha of the halves and scraps into a mask, blur it (near and far radii) and
  darken B by the mask depending on how far the paper is lifted.
- Sound: a long `paper` rip (noise burst with fast crackle, pitch rising), small `tick`s for scraps.

---

## Choosing transitions for a talk

- Use **at most one signature transition per 4–5 slides**; the rest `fade` or cut.
- Tie each transition to meaning: `fold` when an idea "ships", `tear` when you break with the past, `line` for
  "switching off" an old habit, `daybreak` for a new beginning, `portal` for "where are we in the story".
- Test on the real projector: fine paper fibres and grain may disappear; bloom may look grey on a washed-out
  projector — prefer contrast over subtle glow.
