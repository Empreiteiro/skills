# Building blocks

Original, minimal code for this repository. It assumes three.js (WebGL2) and a `gfx.pass()` helper like the one
described in `architecture.md` §2 (full-screen triangle, header with `vUv`, `o`, `uRes`, `uTime`).

## Minimal transition engine

```js
// A transition is (gfx) => ({ dur, render({ A, B, p, out }) })
export const fade = (gfx) => {
  const pass = gfx.pass(`uniform sampler2D tA,tB; uniform float uP;
    void main(){ float t = uP*uP*uP*(uP*(uP*6.-15.)+10.);          // smootherstep
      vec3 a = texture(tA,vUv).rgb, b = texture(tB,vUv).rgb;
      float dip = 1. - .1*sin(3.14159*t);                          // small exposure dip mid-way
      o = vec4(mix(a,b,t)*dip, 1.); }`, { tA: null, tB: null, uP: 0 });
  return { dur: 0.8, render({ A, B, p, out }) {
    pass.u.tA.value = A.texture; pass.u.tB.value = B.texture; pass.u.uP.value = p; pass.render(out);
  } };
};

// Engine loop (sketch)
function frame(now) {
  if (trans) {
    const p = Math.min(1, (now - trans.t0) / (trans.T.dur * 1000));
    renderScene(trans.from, A); renderScene(trans.to, B);
    trans.T.render({ A, B, p: dir > 0 ? p : 1 - p, out: hdr });
    if (p >= 1) trans = null;
  } else renderScene(current, hdr);
  gfx.post(hdr, ldr, current.post);   // bloom + tone map + grain
  gfx.present(ldr);                   // dither to screen
  requestAnimationFrame(frame);
}
```

## Phase helpers (GLSL)

```glsl
float remap(float x, float a, float b){ return clamp((x-a)/(b-a), 0., 1.); }
float smoother(float x){ x = clamp(x,0.,1.); return x*x*x*(x*(x*6.-15.)+10.); }
float outExpo(float x){ return x >= 1. ? 1. : 1. - exp2(-10.*x); }
```

## Homography from four corners (JS)

Maps the unit square (0,0),(1,0),(1,1),(0,1) to four points; pass the **inverse** to the shader and compute
`uv = (H⁻¹ · vec3(pixel,1)).xy / z`.

```js
function squareToQuad([[x0,y0],[x1,y1],[x2,y2],[x3,y3]]) {
  const dx1 = x1-x2, dx2 = x3-x2, dy1 = y1-y2, dy2 = y3-y2;
  const sx = x0-x1+x2-x3, sy = y0-y1+y2-y3;
  const den = dx1*dy2 - dx2*dy1;
  const g = (sx*dy2 - dx2*sy) / den, h = (dx1*sy - sx*dy1) / den;
  // column-major 3x3 for a GLSL mat3
  return [x1-x0+g*x1, y1-y0+g*y1, g,
          x3-x0+h*x3, y3-y0+h*y3, h,
          x0,         y0,         1];
}
```

Anti-aliased edge for the warped quad: in the shader, compute `uv`; `vec2 e = min(uv, 1.-uv) / fwidth(uv);`
`float cover = clamp(min(e.x, e.y) + .5, 0., 1.);`

## Golden-angle disc blur with highlight boost (daybreak)

```glsl
uniform sampler2D tA; uniform float uR;          // radius in pixels
vec3 bokeh(vec2 uv){
  vec3 acc = vec3(0); float wsum = 0.;
  for (int i = 0; i < 40; i++) {
    float f = (float(i)+.5)/40.;
    float a = float(i)*2.39996;                    // golden angle
    vec2 d = vec2(cos(a), sin(a)) * sqrt(f) * uR / uRes;
    vec3 c = texture(tA, uv + d).rgb;
    float w = 1. + 4.*pow(max(c.r,max(c.g,c.b)), 3.);   // bright samples dominate
    acc += c*w; wsum += w;
  }
  return acc / wsum;
}
```

## Page curl around a cylinder (tear, fold flaps)

Easiest as a forward mapping on a finely subdivided mesh (vertex shader). For a point of the flat sheet at
distance `s` beyond the curl axis (measured perpendicular to it) and cylinder radius `r`:

```glsl
// returns (new distance from the axis, height above the page); s <= 0 stays flat
vec2 curl(float s, float r){
  if (s <= 0.) return vec2(s, 0.);
  float a = s / r;                                   // arc length -> angle around the cylinder
  if (a < 3.14159) return vec2(r*sin(a), r*(1.-cos(a)));
  return vec2(-(s - 3.14159*r), 2.*r);               // past half a turn: lies flat, upside down, on top
}
```

Move the axis over time to curl more of the sheet; the back side is visible where `a > π/2` (or when the
triangle's winding flips) — shade it dark, and shade the curl by `cos(a)` for a lit cylinder.

## Split-flap tile timing (flaps)

```glsl
// per tile id (ix, iy) on a ROWS x COLS grid
float start = ((float(ix)/float(COLS)) + (float(iy)/float(ROWS))) * .45 + hash12(vec2(ix,iy)) * .12;
float flips = 2. + step(.5, hash12(vec2(iy,ix)));       // 2 or 3 flips
float t = remap(uP, start, start + .35) * flips;        // which flip and its phase
float k = floor(t), f = fract(t);                       // k-th flip, angle = f * PI
```

## Contact shadow mask

1. Render the moving object's alpha into a ¼-resolution target.
2. Blur horizontally then vertically twice: once with a small radius (near), once with a large one (far).
3. On the background: `shadow = mix(near, far, height) * strength * (1. - height*.6)`; `bg *= 1. - shadow`.

## Row-averaged prefilter (line)

Build three small textures from A: average of every 160, 20 and 2 rows (or sample A's mip chain with a strongly
anisotropic footprint). While collapsing, pick the one whose row count matches how many source rows map to one
screen row, and crossfade between them — the line then has the averaged colour of the image instead of flicker.
