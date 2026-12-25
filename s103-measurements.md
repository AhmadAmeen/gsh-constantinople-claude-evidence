# s103 measurements (patch 241, 2026-12-25)

Owner s102 verdict positive (water, bridges, towers). s103 adds, visual/UI
only, rules r188-1 unchanged: dynamic weather by wave, rotating cannon
wheels, new-enemy intro card before its first wave.

Build: single 15,874,993 B (cap 15,880,000, margin 5,007), split
15,874,373 B, first load 4,088,714 B. GAME_VERSION 1453-v1-s103.
Byte budget funded by trimming long historical comments to headers.
Fallback s82 md5 d5c0f8f4507c2483f89790e5d51b0765 and publish
b203fc18d080b0664db2251313c9830e untouched.

## Weather (probe p266, 844x390, consecutive frames per type)
Schedule by wave: 1 sun, 2 rain, 3 storm, 4 sun, 5 rain, 6 sun, 7 storm,
8 rain, 9 sun, 10 storm, 11 snow, 12 rain, 13 storm, 14 snow, 15 storm
(snow only after wave 10; endless cycles the table). Mix lerps between
waves; wave preview line names the weather. Motion FX off / story scene
hide it like the rest of the ambient layer.
- Sun: sun glow visible alpha 0.379, rain 0, snow 0. Water sheen boosted.
- Rain: 220 streaks visible, max alpha 0.39.
- Storm: 220 streaks, faster, max alpha 0.60 (cap), fog stronger.
- Lightning: double-blink flash alpha 0.24 then 0.15, thin bolt visible,
  ends clean (flash 0, bolt hidden). Every ~6-13s in storm.
- Snow: 150 flakes visible, max alpha 0.945, rain 0. Flakes are small
  filled discs; first two attempts (soft glow, glint cross) read too
  faint in stills and were replaced.
Frames viewed: rain/storm/snow/lightning read clearly, units and roads
stay readable, nothing obscured at phone size.

## Cannon wheels
Sheet Bombard had painted static wheels; rotating wheel sprites now sit
over the painted hubs (36px/31px), mirror with facing, fade on death,
rotation = ground distance / radius with facing sign. Measured over
35.2px travel: per-400ms-step rotation magnitude 0.568 rad = 8.8/15.5
exact after the facing flip settles; spokes visibly turn in the 4-frame
crop strip. (Probe total-check formula initially missed the sign flip
inside the first interval; per-step magnitudes are exact.)

## New-enemy intro card
Before the build phase of a type's first wave (once ever per type,
codex-cards toggle respected, deferred until after a story beat):
sprite, name, role, Specialty line, Counter tower line, tactic tip,
Got it/Next + Start Wave buttons. Build timer frozen while open
(phase card). Verified: wave 2 Runner card -> Got it -> build; wave 3
Janissary card -> Next -> Great Bombard card (Counter: Counter-Battery)
-> Start Wave -> wave phase; repeat wave 2 shows no card. Zero page
errors. Cards viewed at 844x390: text fits, buttons clear.

## Determinism
Normal mixed seed 1, Orders unused (p263): single WIN 15 lives / 565
kills hash 40ec2786, split WIN 15/565 hash 40ec2786, zero page errors.
Identical outcome and hash to s102.
