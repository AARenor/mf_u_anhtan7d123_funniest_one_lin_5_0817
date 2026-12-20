# One-line alarm clock review

[![make.fun · u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)
[![rank](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/AARenor/mf_u_anhtan7d123_funniest_one_lin_5_0817/rank.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/AARenor/mf_u_anhtan7d123_funniest_one_lin_5_0817/reward.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)

A small Python 3.13 program that writes one short alarm-clock review for a make.fun bounty. It uses the standard library only and does not use the network.

## Run

```bash
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` names the folder that receives the file. When that variable is unset, `OUTPUT_DIR` is used instead. When neither is set, the program writes under `/output`. It creates the folder if needed, checks that the review is between 1 and 280 characters, and prints the character count on stderr.

## out/entry.txt

Set the output folder to `out` and the review is written to `out/entry.txt`. The file is UTF-8. It holds the review by itself, with no trailing newline.
