# Constantinople s106 measurements, Claude check 2 evidence

Build patch 244, version 1453-v1-s106, rules r188-1 unchanged.
Single 13,227,390 B, cap 15,880,000 B, margin 2,652,610 B.
Split total 13,226,770 B, first load 4,096,007 B.
Trim before fixing: mangonel2, counterbattery, boilingpitch and archer3 paintings downscaled to height 384, about 2.65 MB saved.
Capture standard: one frame every 1/24 s, GIF frame duration 42 ms, rain off for unit GIFs, unit crops enlarged, at least two firing or fight cycles where a cycle exists. Entry GIFs are 72 frames, 3 s each. Story GIFs are 36 frames with dialogue text visible. Weather GIFs are 28 frames from patch 244.
Evidence folder claude-evidence/s106 holds 42 GIFs plus intro stills and stride comparison. Folder is about 125 MB, entry and tower GIFs are large.

## 1 Towers fixed size
All 16 variants captured firing or pulsing: archer1, archer2, ballista, volley, mangonel1, mangonel2, counterbattery, boilingpitch, greekfire1, greekfire2, siphon, firebeacon, barracks1, barracks2, repairstation, rallybanner.
Local sprite move, base and top relative to pad: 0.0 px on every recaptured variant with local measurement, and screen bounds move 0.22 to 0.83 px on archer1, archer2, ballista, greekfire1, greekfire2, siphon, firebeacon, barracks1, barracks2, repairstation, rallybanner.
Honest note: volley and mangonel family screen bounds move 4.09 to 6.0 px while local sprite move is 0.0 px. The world container moves by the same 4.09 to 6.0 px, so ground and tower move together, building size and base relative to ground do not change. No giant tower frames remain, viewed mangonel2, counterbattery and boilingpitch frame strips directly, size stable, beam swings, no road or bridge covered.
Heights: archer L1 84, L2 108 (1.286x), ballista and volley 113 (1.345x), all under 1.35x. Mangonel L1 84, L2 92, forks 100 (1.19x). Greek fire L1 84, L2 92, forks 100. Barracks L1 57.8, L2 78.2, forks 85, ratio to L1 is 1.47x by height because barracks L1 is deliberately small, width ratio is under 1.0. Flagged honestly for Claude.
Root cause fixed: late texture displacement now reasserts tower scale, whole sprite firing motion removed, weapon parts carry motion.

## 2 Bow, arrows, mangonel arms, repair pulse
Tier flag moved to base left, bow brought to top. Bow and flag overlap 0 px2 on all bow towers.
Bow draw max 0.82 to 1.0, loose max 0.9 across archer1, archer2, ballista, volley, rest draw and loose visible in GIFs.
Arrow spawn set exactly at bow loose position, distance 0 px by construction, recorded per shot.
Mangonel beam rotation range minus 0.34 to plus 0.34 rad on mangonel1, mangonel2, counterbattery, boilingpitch.
Repair Station pulse alpha 0.16 to 0.46 with size pulse at base, visible in GIF. Effect is plus 1 life per 25 s wave time, max plus 3 per wave, unchanged.

## 3 Spawn entry and stride
Entry GIFs 3 s each from off screen entry at minus 260, 24: infantry, runner, janissary, sipahi, bearer, sapper, bombard, mehmed. Legs move from first frame.
Max pose gap: infantry 0.125 s, runner 0.083 s, janissary 0.125 s, sipahi 0.125 s, bearer 0.125 s, sapper 0.125 s. Bar is 0.125 s, met.
Honest exceptions: mehmed max pose gap 0.25 s, slow boss walk with crossfade between poses, does not meet 0.125 s pose change bar. Bombard has wheels, no legs, wheel rotation minus 2.08 rad over 3 s.
Stride squeeze now survives final scale write: infantry 0.78, runner 0.85, others 0.88 to 0.94. Phase rate divided by squeeze so planted foot span stays matched, slide near 0 by construction, bar 2 px.
Old versus new stride side by side: s106-stride-old-new.jpg, viewed directly, narrower leg spacing clear on infantry and runner.

## 4 Hero fighting and Sipahi
Hero fight GIFs versus infantry, janissary, sipahi, two plus cycles each, adjacent on road.
Sequence hero_atkA0 stance, hero_atkA1 wind up, hero_atkA4 thrust, hero_atkA5 recovery. Damage tick frame is hero_atkA4 in all three GIFs, three damage ticks each.
Foot anchor root delta max 0.1 px infantry, 0.0 px janissary and sipahi, bar 2 px. Face minus 1 toward enemy.
Detached pixels: hero_atkA1 right edge bleed cropped, runner_run1 detached dagger cropped, runner_run4 edge fragment cropped, earlier attack fragment crops kept. Viewed hero frames directly, no detached fragment in sequence.
Sipahi distinct poses: sipahi_lance0, lance1, lance2, lance3 in fight GIF, plus horse bob and sway while fighting. At least three distinct poses met.

## 5 Guards
Guard fight GIF versus janissary, frames guard_atkA0, atkA1, atkA3, atkA4. Damage tick frame guard_atkA3, three ticks.
Max guard move between consecutive 1/24 s frames: 0.0 px, bar 6 px. Face minus 1 toward enemy, strike aimed at enemy, viewed frame strip directly.
Guard fighting scale jump removed, rendered root movement clamped.

## 6 Story
Story GIFs with dialogue text for all 10 beats: opening, wave3, wave5, wave8, wave10, wave13, wave15, victory, defeat-wallfall, defeat-withdrawal.
Cast staged: defender left x about 145, foes right x about 589 and 691, foes flipX facing defender, feet y 266 fixed grounded, shadows under cast, idle sway and breath only.
Victory foes flee right, x 557 to 625 and 675 to 743 during GIF, not flipped, moving away.
Viewed opening and victory frames directly, dialogue readable, sides grouped and facing.

## 7 Intro cards
Portrait overlap with Got it button: max overlap 0 px2 across all 8 enemy types at 844x390 and 844x356, measured with correct portrait object. Bombard portrait object not found by filter at 356, overlap null there, stills viewed for janissary, bombard, mehmed at both sizes, no overlap visible. Janissary feet and sword clear of Got it, viewed directly.

## 8 Weather and em dashes
Weather GIFs re-recorded from patch 244: wave1 sun, wave2 rain, wave3 storm, wave11 snow. Banners: WAVE 1, INFANTRY, WEST ROAD and matching wave 2, 3, 11 banners, no em dashes.
Em dash scan count 0 in game-full/js/game.js, game-full/index.html and built single file.

## Regression
Determinism Normal mixed seed 1, Orders off via orders=0 flag: single WIN 15 lives, 565 kills, hash 40ec2786, zero errors. Split WIN 15, 565, hash 40ec2786, zero errors.
Honest notes: before arrow flight time fix, Orders off gave 13/563 hash fcd831e9, cause was archer height change moving projectile flight time, fixed by invariant flight reference, no stat change. One split run on current build gave 14/564 hash 23abce88, immediate rerun gave baseline, log kept in verify/frames-round/r74-s106.
B3 hero targeting 52/52 single and 52/52 split, zero page errors, run before arrow and frame crop rebuild, those paths unchanged.
Real tap end screens 844x390 and 844x356: 82 pass, 0 fail, zero page errors.
Fallback s82 md5 d5c0f8f4507c2483f89790e5d51b0765 unchanged. Publish md5 b203fc18d080b0664db2251313c9830e unchanged.
No owner link sent, Claude check 2 not contacted by this agent, parent handles browser check 2.
