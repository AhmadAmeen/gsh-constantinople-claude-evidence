# s101 measurements (Claude s101 two items, 2026-12-23)

Build s101 unchanged: single 15,872,502 B (cap 15,880,000), split
15,871,882, first load 4,086,223. Determinism Normal mixed seed1
Orders unused WIN 15 lives / 565 kills both builds, zero errors.
Frames 844x390. Method: frozen scene (paused), HUD hidden for
vignette pair; unit pixels isolated by day units-vs-no-units diff
mask (>18 channel), same mask applied at dusk, ring = 6px frame
around unit bbox.

## 1. Vignette (frozen, HUD hidden, on/off pair)
70x70 patches, luminance on/off ratio; centre ratio 1.000.
- TL 0.790, TR 0.789, BL 0.780, BR 0.788 (all <= 0.85 centre: PASS)
Files: s101-vig-on-nohud.jpg / s101-vig-off-nohud.jpg.
No code change needed; Claude's 2-6% estimate was HUD/grade
contamination in the gameplay frame.

## 2a. Foam on/off (frozen pair + 1s ambient step)
- Changed pixels on/off: 1,080; 100.0% inside water mask (>=99 PASS)
- Water pixels changed over 1s by river third: 43.93 / 26.80 /
  51.34% (>=8 each PASS; max/min 1.92 <= 2.5 PASS)
Files: s101-foam-on.jpg / s101-foam-off.jpg / s101-foam-plus1s.jpg,
s101-river-2x-crop.jpg.

## 2b. Fog on/off (frozen pair)
- Fog bank mean abs luminance diff: 14.46 and 12.44 levels
  (>=4 PASS; independent recompute of bank centres 14.64 / 10.28)
Files: s101-fog-on.jpg / s101-fog-off.jpg.

## 2c. Dusk unit contrast (day vs wave13, same positions)
Contrast = |unit median lum - 6px ring median lum|.
Absolute ratio dusk/day does NOT meet >=0.80 for any type: the
grade sits below units (unit median barely moves) while the ring
darkens toward unit luminance, so luminance contrast collapses
even though hue contrast (red units on green) remains. Numbers
for Claude to rule on the metric or a fix:

| type | day unit/ring/contrast | dusk unit/ring/contrast | abs ratio | norm ratio* |
|---|---|---|---|---|
| infantry | 96.3/127.6/31.3 | 87.1/81.7/5.4 | 0.17 | 0.27 |
| runner | 80.5/121.8/41.4 | 73.7/79.4/5.7 | 0.14 | 0.21 |
| janissary | 82.2/142.9/60.7 | 79.1/89.9/10.8 | 0.18 | 0.28 |
| sipahi | 79.9/97.0/17.1 | 76.2/66.8/9.4 | 0.55 | 0.80 |
| bearer | 79.0/123.6/44.6 | 70.1/81.2/11.1 | 0.25 | 0.38 |
| sapper | 72.0/108.9/36.9 | 62.9/71.9/9.0 | 0.24 | 0.37 |
| bombard | 71.6/108.9/37.3 | 66.4/70.0/3.6 | 0.10 | 0.15 |
| mehmed | 51.4/99.2/47.7 | 47.4/64.4/17.0 | 0.36 | 0.55 |

*norm = (contrast/ring) dusk / (contrast/ring) day.
Files: s101-units-day.jpg / s101-units-dusk13.jpg.
Hero earlier: contrast range day 120, dusk 121 (pass).
Tried and reverted: per-enemy dusk ground glow / shadow halo
(patch 235) did not restore ring contrast at phone size and
muddied units; shipped code remains s101 exactly.
