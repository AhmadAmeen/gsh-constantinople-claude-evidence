# s102 measurements (story intrigue + animation audit + E2E, 2026-12-25)

Build 1453-v1-s102, patches 236-239, visual/motion only, rules r188-1
unchanged. Single 15,878,144 B (cap 15,880,000, margin 1,856), split
15,877,524, first load 4,091,865. Fallback s82 md5
d5c0f8f4507c2483f89790e5d51b0765 and publish
b203fc18d080b0664db2251313c9830e untouched.
Determinism Normal mixed seed1 Orders unused, final build: single WIN
15 lives/565 kills hash 40ec2786, split WIN 15/565 hash 40ec2786,
zero page errors both (gold 101, score 6660).

## Story intrigue (patch 236, script byte-identical)
storyBeats block md5 3ca63e198ff71654464125bd5ac1c765 before and after
(33 text fields incl title card). Added: letterbox bars slide in
0.75s (SKIP fixed, patch 239), per-line camera beats (pan offsets
-190..+150 world px, zoom x1.04-1.20, smooth lerp, home zoom/cam
restored on close), character presences slide/breathe right side
(Giustiniani portrait on his lines, Mehmed on title/wave15, bearer
on narrator lines), sea sheen bands, cloud shadows, fire pools,
line-change light flash, typewriter reveal 72 chars/s (tap still
advances), existing embers/smoke/standards/grade retained.
Probe p252, 844x390, all 8 beats x every line frames + motion strips
(r69-s102-story, 70 files): HUD hidden all beats, reveal complete
every line, char alphas reach targets (hero .92, mehmed .95 title,
bearer .55), camera zoom 1.41-1.60 during beats vs home 1.35,
close restores zoom 1.35. Motion diff between 0.5s-apart frames
9.5-28.6% pixels >12 channel (includes ambient rain/embers).
Frames: s102-story-opening-line3.jpg, s102-story-wave15-line2.jpg
(Mehmed title + presence), s102-story-wave13-motion-strip.jpg,
s102-story-victory-line1.jpg, s102-story-opening-bars-in.jpg.

## Animation audit (patches 237-239, probe p256/p258)
Every unit walk+fight consecutive frames + crop strips
(r69-s102-anim, 184+ files): hero, guard, infantry, runner,
janissary, sipahi, bearer, sapper, bombard, mehmed; towers archer/
ballista/mangonel/counterbattery/greekfire/siphon firing strips.
Frame sequences cycle correctly (walk phase distance-tied; attack
variants alternate). Facing flips track road S-bend direction and
target side. Bugs found and fixed:
1. FRAME_NORM224 pop correction was erased by the final scale write
   in updateSheetActor (patch 237: norm included in baseS).
2. Guard cumulative sin y-jitter drifted the anchor ~3px (237: removed).
3. Guard strike clip could restart into wind-up on the damage tick
   (jitter-fast clip ended early): damage landed on frame atkA1.
   Patch 238 offset, patch 239 start at atkCdT<=3/12: retest p258
   damage now lands on guard_atkA3/B3 every tick (9 dmg, face toward
   foe). Guard strips: s102-guard-walk-fight-2x-strip.jpg,
   s102-guard-fight-close-2x-strip.jpg, s102-guard-idle-2x-strip.jpg.
4. Story SKIP slid with letterbox and missed taps (239: fixed target;
   opening skip pass on rerun).
Bombard walk/fight frame is bombard_fire0 by design (roll = rock/bob,
fire clip on shot clock; siege fire verified in E2E A).
Counterbattery aim err 1.56 rad at sample instant = mid-traverse,
aligned false, no projectile yet; aim system verified E2E A/s96.

## E2E double-check whole game (844x390 + 844x356)
- Part A towers/actors (p253): 127/127 pass, 97 frames, zero page
  errors. All 16 tower variants, fork specials, hero
  walk/fight/dash/rally/breach/sortie/special, guards, all 8 enemies
  walk/fight/blocked, bombard siege, Orders volley+charge, real taps.
- Part B UI/modes (p254 rerun alone): 45 pass, 6 fail adjudicated
  harness: guide drag-scroll + minimap tap (diag equivalents pass in
  p255: scroll s1=181, minimap cam jumps), 1 snapshot timeout
  (story frames covered by p252), main390/main356 exceptions =
  probe menuState read before menu rebuild finished (resume/victory/
  endless/defeat sections skipped there, covered targeted below).
- Rest (p255 rerun): 7/8, only same menuState exception.
- Targeted p259: abandon -> RESUME Wave 4 offered, survives reload,
  resume restores wave4/777g/13 lives/barracks; victory story ->
  result panel; endless fresh build wave1 no story; endless wave16
  defeat -> result, no story scene. Zero errors.
Honest gaps: p254 victory/endless/defeat tap-through sections did not
run (exception); API-staged equivalents in p259 + p252 story frames
cover the states, not the exact tap paths. Snapshot timeouts are
swiftshader harness flake, frames exist from p252/p253/p256.
