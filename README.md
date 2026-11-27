# PNG Squeeze — png-squeeze-01-run-20261127

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Naivexyz/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Naivexyz/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Hand-written lossless PNG compressor (Node 22, no dependencies, no network).
It decodes each 1280×720 RGBA screenshot, reduces the colour type
(palette ≤ 256 colours, grey, grey+alpha, RGB, RGBA, plus a one-value tRNS
key for images that are opaque except for a single transparent colour),
searches per-row PNG filters (fixed 0–4, minimum-sum, fewest-distinct-pairs,
and brute force by zlib cost with a 32 KiB dictionary window), screens every
(form, filter) at zlib level 6, then re-compresses the best three at level 9
(default / filtered / RLE / fixed-Huffman strategies) and writes the smallest
valid PNG. Fully deterministic: fixed work per image, no clock, no randomness.

Practice set score: **705,347 / 1,000,000** (house baseline fixed-paeth: 420,399).

## Reproduce locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Or grade exactly as the server does:

```sh
cd <kit>
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process
```
