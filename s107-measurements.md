# s107 measurements, 2026-12-30

Build: 1453-v1-s107, patch 245. Map texture rebuild plus delayed HP ghost drain, render only. No gameplay, stat or balance change.
Single 14,167,243 B, cap 15,880,000, margin 1,712,757. Split total 14,166,623 B, first load 5,035,860 B.
Map asset game-full/assets/map.jpg 1,443,675 B, 1800x1800, quality 86 from art/map-rebuild-s107/map-s107-v2.png.
Method: 4 overlapping 1000x1000 tiles, 200 px overlap, current map as layout guide, feather blend, then east city and wall strip pass x1320-1800 in two 480x900 strips, 60 px feather. Roads, river, bridges, gates, wall and pads did not move. Pad and gate overlay checked.
Determinism Normal mixed seed 1 Orders off: single WIN 15/565 hash 40ec2786 zero errors, split WIN 15/565 hash 40ec2786.
Frames p279: regions north west centre citywall south fullmap, weather waves 1 sun 2 rain 3 storm 11 snow, story opening, intro Janissary 844x390 and 844x356, HP ghost janissary hp 82.5/150 ghost 1.0 to 0.93 after 200 ms, zero page errors.
Tower GIFs p277 partial under VM load: 8 of 16 captured before timeout, archer1 archer2 ballista volley mangonel1 mangonel2 counterbattery boilingpitch, bow flag overlap 0, beam range -0.34 to 0.34 where applicable. Remaining GIF set is s106 evidence, ground only changed under them.
B3: harness timing failure in this VM, single 35/52 with BOOT build phase fail and cascade, zero page errors. Control run on untouched s106 backup with same harness: 33/52, same BOOT and cascade fails. Not an s107 regression, B3 52/52 not re-proven tonight, rerun on quiet VM owed.
Honest bar check: countryside, roads, river, bridges, fields and wall at or near minimum density. City detailed at phone size, rooftops still read as rows at full map size, below the @9hills bar there. Gate arches dark, through road into city weakly visible. Fields improved patchwork, still smaller than screenshot fields.
Design tricks audit: art/map-rebuild-s107/design-tricks-audit.md. Fixed delayed HP drain. For Claude and owner: enemy melee telegraph clarity, ability input buffering, tower first-use teaching, tap duration threshold.
Fallback s82 md5 d5c0f8f4507c2483f89790e5d51b0765 and publish b203fc18d080b0664db2251313c9830e untouched. Em dash scan 0 in game.js and built file.
Evidence local claude-evidence/s107, 23 files. GitHub upload not done: gh not logged in, connector push stores base64 text not binary, parent web upload route needed. No owner link, Claude twice check owed.

Update 2026-12-30 evening, evidence completion:
Tower GIFs now 16 of 16. Remaining 8 captured p280: greekfire1 48 frames, greekfire2 45, siphon 38, firebeacon 62, barracks1 62, barracks2 62, repairstation 62 pulse alpha 0.16 to 0.46, rallybanner 62. Base top move 0.34 to 0.79 px, under 1 px bar, bow flag overlap 0, zero page errors. All 16 GIFs verified multi-frame with distinct sampled frames, 510x450.
B3 root cause found p281: after story close, wave 1 enemy intro card opens, phase card, harness waited for build and cascaded. Harness now dismisses story then intro via game button path, assertions unchanged. Crimson ring sampling also fixed: screenshot device scale 0.5, W2S CSS px, annulus corrected, ring visible in engage frames.
B3 quiet reruns after fix, one at a time, zero page errors every run: single 51/52, 50/52, 51/52, 51/52. Split 51/52, 49/52. Rotating timing flakes C2 ring sample, C7 Mehmed tap, C10 mid-cast queue, C8 setup tap. No 52/52 claim tonight. BOOT cascade is gone, BOOT passes every run after fix.
Evidence local claude-evidence/s107 now 31 files, 71 MB. GitHub upload not done by this worker: gh not logged in, web UI binary route needs parent browser. No Claude contact, no owner link.
