# s108 measurements, Claude s106 check 3 must-fixes, 2026-12-31

Build 1453-v1-s108, patch 246, on s107 map. No gameplay, stat or balance change.
Single 14,167,841 B, cap 15,880,000 B, margin 1,712,159 B. Split total 14,167,221 B, first load 5,036,458 B.
Em dash scan 0 in game.js and built file. Fallback s82 and publish md5 untouched.

## 1 Weather evidence
Local re-recorded gameplay GIFs copied into s108 evidence: wave 3 storm 36 frames, Wave 3/15, Weather Storm, rain every frame, lightning frames 9 to 14 brightest, banner WAVE 3, INFANTRY, WEST ROAD, no story overlay, no em dash. Wave 11 snow 36 frames, Wave 11/15, Weather Snow, flakes every frame, banner WAVE 11, COASTAL ROAD + SOUTH ROAD + WEST ROAD, no story overlay.
Honest note: Claude check 3 saw old story versions, so public repo s106 folder still holds old weather files. Parent browser upload must replace s106 weather GIFs and upload s108 folder. Local files are the re-recorded ones, verified by viewing frames.

## 2 Determinism and B3
Determinism Normal mixed seed 1, Orders off: 10 single and 10 split in a row, every run WIN 15 lives, 565 kills, hash 40ec2786, zero errors. Logs verify/frames-round/r77-s108/determinism-single.jsonl and determinism-split.jsonl.
B3 hero targeting 52/52 single and 52/52 split on final s108, zero page errors. Harness p282 fixes tap timing only, same 52 assertions, no weakening: coordinates re-resolved after camera settle, camera stable 3 polls with clock advancing, 40 ms press, tight polling of short-lived state, pinned targets halted, CDP timestamps for C5 and C10, ring annulus from live radius.

## 3 Mangonel family, one arm, solid stone
Flat traverse arm overlay arm224 hidden always. Exactly one painted cut beam per frame: arm224 visible 0 frames on mangonel1, mangonel2, counterbattery, boilingpitch. Beam visible every frame, rotation range minus 0.34 to plus 0.34 rad.
Stone solid: darker outlined texture, alpha 1 every sampled frame, width 24 px L1, 27 px L2, 30 px forks. Shadow alpha cut to 0.18.

## 4 Repair station pulse
Ring texture fx_pulsering, green tint, alpha 0.18 to 0.90, size pulse. Capture 72 frames at 12 fps, 6 s, 2 peaks over 0.8 alpha. Ring band brightness low frame 11 to peak frame 27: top 80 pixel mean difference 34.1 levels, bar 12. Viewed sheet, ring clearly expands and brightens, no drift.

## 5 Greek fire jets at nozzle
Jet origin moved to 6 px along aim from pad centre, cone texture narrow at nozzle, held alpha, nozzle flare, flames from t 0. Measured jet start distance to nozzle, max over firing frames: greekfire1 3.2 px, greekfire2 1.4 px, siphon 2.2 px. Bar 8 px. Viewed frames, jet starts at pot.

## 6 Boiling pitch pale shape
Cause identified as drifting fog bank edge, cloudblob alpha 0.24 to 0.34 sliding past base. Fog alpha cut to 0.09 to 0.13, drift speed halved. Recaptured boilingpitch 46 frames, viewed sheet, no flat pale shape sliding past base, only mist and hazard glow.

## 7 Stride measured
s108-stride-measured.jpg, annotated, widest frame foot span from atlas alpha bottom band: infantry old 103 px, new 80.3 px, ratio 0.78x, bar 0.80x. Runner old 120 px, new 102.0 px, ratio 0.85x, bar 0.87x. Viewed directly, new clearly narrower.

## Evidence
Local claude-evidence/s108: 8 tower GIFs, 2 weather GIFs, stride JPG. GitHub upload not done by this worker, parent browser route needed for s108 folder plus s106 weather replacement, verify GIFs animate there. No Claude contact, no play link.
