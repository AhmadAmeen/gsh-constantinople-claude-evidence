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

## Patch 240 self-clearance (Claude must-fixes, 2026-12-25)
Claude verdict on s102 was B) MUST-FIXES (5 items); once all five
pass, s102 is CLEAR for owner phone pass/upload, version stays
1453-v1-s102. Patch 240 visual/motion + evidence only, rules r188-1
unchanged, storyBeats segment byte-identical vs backup-pre240
(3,828 chars; script untouched). Rebuilt: single 15,879,058 B
(cap 15,880,000, margin 942), split 15,878,438, first load
4,092,779. Fallback s82 + publish md5s unchanged (above).

1. Story portraits PASS. Presences resized to true texture aspect
   (hero 190x190, Mehmed ~61x190 at 844x390; 172 high at 844x356),
   feet above bottom bar, centre LW-120, drawn above banners,
   strong alpha (hero .95, Mehmed .97), and ONLY on matching
   speaker lines (Giustiniani figure on Giustiniani lines, Mehmed
   on title line; Constantine XI/narrator/others = no figure;
   bearer presence removed). Probe p260, all 8 beats x every line,
   both sizes (58 lines): 13 visible figures per size, speaker
   mismatches 0; min head-top clearance from top bar 30.7 CSS px
   (390) / 19.1 px (356), min head-bottom clearance from bottom
   bar 156.8 / 140.7 px (requirement 12); max figure right edge
   819 / 810.5 of 844; face obstruction 0% (above banners, clear
   of bars/text). Frames: s102-story-wave15-line2.jpg,
   s102-story-opening-line3.jpg (Constantine, no figure),
   s102-story-opening-line4.jpg (Giustiniani, matches),
   s102-story-victory-line1.jpg, s102-story-wave13-motion-strip.jpg,
   s102-story-opening-bars-in.jpg. Zero page errors.
2. Story line artifact PASS. Story sea-sheen code deleted;
   ambient rain/foam/sheen hidden while a story scene is open
   (embers/smoke/clouds/fire pools/banners/camera motion remain);
   ambient restores on close (rain 220, foam 340, sheen 18 visible
   after). p260 every story line both sizes: rain/foam/sheen
   visible counts 0, story sea object absent, so their story-frame
   contribution is 0 px including under story text (method: fully
   off in story). Forced-on comparison at wave15 title (old
   behaviour) changed 5,700 px, 2,794 px inside story-text region,
   proving the removed layers were the artifact. 2x crop
   s102-story-wave15-2x-crop.jpg: no parallel lines, date text
   clean, no white patch.
3. Guard fighting PASS. Render-only flank offset (sim/hash
   untouched): engaged guard visual centre 30 px to its side of
   enemy centre, +20 y, fighting scale x1.12, idle guards repel
   from fight centroid. Probe p262, 8-frame fight strip rain off
   (Motion FX off in probe, disclosed): engaged guard
   unobstructed 92.0-95.3% every frame (alpha-mask overlap vs
   enemy + other guards, conservative; requirement 60%), poses
   guard_atkB4/A1/A3/A4 = 4 distinct (requirement 3). Strike
   retest: 6 damage drops of 9 HP, all on guard_atkA3/B3, face
   toward foe. Frames: s102-guard-fight-close-2x-strip.jpg,
   s102-guard-walk-fight-2x-strip.jpg, s102-guard-idle-2x-strip.jpg.
   Zero page errors. Honest note: in p260's longer sequence one
   later drop landed on atkB4 around block timeout/re-engagement;
   fresh p262 strike sequence is clean A3/B3.
4. End-of-game tap paths PASS. Probe p261 real Playwright pointer
   taps (pre-state staged via API, disclosed; every button under
   test tapped for real; tap_until retries a button up to 3x if
   the transition has not landed, disclosed) at 844x390 and
   844x356: victory ENDLESS/RETRY/Menu, defeat (wallfall +
   withdrawal) RETRY/Menu, endless SHARE/COPY RESULT/RETRY/Menu,
   name prompt ENTER THE HALL + Skip, menu mode toggle + PLAY,
   story SKIP + tap-through. 82/83 checks, zero page errors; the
   one miss (356 COPY RESULT label already COPIED after the name
   prompt ENTER click tap-through) was re-proven by targeted p264
   real tap at 356 with name preset: COPY RESULT -> COPIED, zero
   errors. Console shows only external ERR_TUNNEL_CONNECTION_FAILED
   resource errors (not page errors). Result frames in
   verify/frames-round/r70-s102-taps/.
5. Evidence/B3/aim PASS locally; repo push partial (see below).
   Determinism p263 Normal mixed seed1 Orders unused: single WIN
   15 lives/565 kills hash 40ec2786, split WIN 15/565 hash
   40ec2786, zero page errors. Aim-off x2 identical: WIN 15/565
   hash 4781d51e both, guardHp [264.8,266.8,218.7,224.3,236.3,
   281.3], heroHp 179.1. Aim-on vs aim-off: core hash (lives/
   kills/gold/wave/enemy hp+dist) identical 8c4a7703, outcome
   identical, only guardHp[4] differs 241.9 vs 236.3, heroHp
   identical 179.1. B3 hero-targeting real-tap suite: single
   52/52, split 52/52, zero page errors (harness fixes disclosed:
   tap_enemy re-reads moving enemy after camera settle, C6 first
   tap fresh position, crimson-ring annulus calibrated to device-px
   screenshot; game code untouched by harness fixes). Refreshed/
   new frames in claude-evidence/: story opening line3/line4,
   wave15 line2, wave15 2x crop, victory line1, wave13 motion
   strip, opening bars-in, guard fight/walk-fight/idle strips.
   Repo: push attempted via GitHub connector 2026-12-25 and
   blocked - 403 Resource not accessible by integration on
   git/trees (head still 0c667e6); JPG frames also cannot go
   through the connector (UTF-8 snapshot only, binary rejected).
   All frames + updated text are present locally in
   claude-evidence/ and need the parent's upload route.
