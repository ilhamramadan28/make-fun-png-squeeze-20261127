# PNG Squeeze

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/ilhamramadan28/make-fun-png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/ilhamramadan28/make-fun-png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Squeeze screenshots into the smallest PNG, 27 November 2026.

One program, `main.ts` (Node 22, built-ins only), answers all 8 instances of a set in one run: it decodes each 1280x720 RGBA screenshot, reduces its colour type (palette up to 256 colours, grey, RGB, RGBA, single-transparent-value tRNS key), picks each row's PNG filter by fixed, minimum-sum, fewest-pairs, entropy and brute-force (real deflate cost with 32 KiB of context) trials, screens every form at zlib level 6, and re-deflates the two best candidates per form at level 9 (default, filtered and RLE strategies, smallest kept). Deterministic: no clock, no environment, no randomness — two runs write byte-identical outputs.

Practice set (kit): **703,360 / 1,000,000** (baseline fixed-paeth 1.0.0: 420,399), all 8 instances answered, ~24 s wall for the set.

https://make.fun/?ref=wa8qfxzr
