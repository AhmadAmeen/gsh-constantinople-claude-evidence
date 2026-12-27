# s105 measurements, patch 243, 2026-12-27
Build single 15,878,802 B, cap 15,880,000, margin 1,198. Split total 15,878,182 B, first load 4,092,533 B. Version 1453-v1-s105, rules r188-1 unchanged. Fallback s82 and publish md5 untouched.
Determinism Normal mixed seed 1 Orders unused: single WIN 15 lives 565 kills hash 40ec2786, split WIN 15/565 hash 40ec2786, zero page errors. Arrow arc is a removable visual offset, sim path unchanged, proven by restored hash after an intermediate 11/561 catch.
Legs: root causes were initial frame always walk0 regardless of phase, first step zero, offscreen frame writes skipped, actor budget 90 could freeze updates. Fixed all four. Walk stride squeeze infantry and runner 0.80, guard janissary bearer sapper mehmed 0.88, hero 0.90, sipahi 0.94. Evidence s105-spawn-walk.gif, 10 frames.
Hero fight: hit frames no longer interrupt a swing, hero and guard attack at 12 fps, strike frame 2 on damage tick, recovery holds last pose instead of snapping to frame 0, hero variants cycle in order. Evidence hero fight GIFs infantry, janissary, sipahi, guard fight GIF.
Bow: was 42 by 46 times tower scale, up to about 81 by 89 px. Now L1 23 by 27, L2 26 by 30, Volley 29 by 33, Ballista bolt 36 by 12. Draw in last 45 percent of cooldown, loose snap, settle wobble, true aim unchanged. Arrow texture detailed shaft head fletching, tier sized, visual arc and trail, orientation from flight direction.
Tower tiers: all 16 variants have distinct paintings, now tier flag and base ring grow and change colour by tier, gold for forks, projectile size grows by tier, firing GIF for every variant in s105 folder.
Story: 3 extra animated figures per beat, guard plus enemy types fitting the beat, citizens represented by guard and runner figures in victory. Script punctuation only changed for em dash removal.
Enemy card: intro panel 520 by 271 CSS px at 844x390, 514 by 268 at 844x356, was 660 wide. Specialty and counter visible. Codex card 300 by 104, was 340 by 118.
Em dashes: 303 removed from game.js, scan count 0. Player copy, story and reports in this round use commas.
Morale and resource manager: recorded as later idea only, not built.
Claude: two checks required, GIF evidence in claude-evidence/s105, messages in s105-claude-checks.md. No owner link until check 2 CLEAR or Claude must fixes self cleared by his terms.
