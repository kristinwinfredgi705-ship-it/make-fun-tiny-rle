# make-fun-tiny-rle

[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/kristinwinfredgi705-ship-it/make-fun-tiny-rle/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/kristinwinfredgi705-ship-it/make-fun-tiny-rle/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

A tiny Node 22 run-length encoder: reads the single file in `MAKEFUN_INPUT_DIR` (default `/input`), writes each line's encoding (`AAABBC` -> `3A2B1C`) to the matching `.out` in `MAKEFUN_OUTPUT_DIR` (default `/output`).

Size trade-offs: one regex pass drops the count line (`\d+\n`, the brief's only digits) and encodes runs (`(\w)\1*`; only A-Z follow, newlines never match, so runs stay in-line). The name's leading `/` makes both paths concatenations. Env defaults stay despite their bytes: the kit's process driver passes real directories through them. No dependencies; deterministic.

```sh
node main.ts
```
