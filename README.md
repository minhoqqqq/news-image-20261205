# Sum up 5 December's world news in one image

[![make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![Rank](https://make.fun/badge/news-image-20261205/minhoqqqq/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![Reward](https://make.fun/badge/news-image-20261205/minhoqqqq/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205)

One image summing up the world news of Saturday 5 December 2026, for the
[make.fun bounty "Sum up 5 December's world news in one image"](https://make.fun/bounty/news-image-20261205).

## The image

`entry.png` (1024x1024, PNG, 494,686 bytes) shows six stories from 5 December 2026:

1. Hormuz — US F-16 crashes near the Strait, pilot rescued
2. Ukraine — Russian missile hits Kyiv mall, four killed
3. China — Fujian tunnel truck fire kills 26 people
4. Pakistan — militants seize hostages at Reko Diq mine
5. Indonesia — Papua unrest kills at least 62
6. USA — Trump names Mike Waltz press secretary

## How it runs

`main.py` (Python 3.13, standard library only) copies `entry.png` to
`/output/entry.png`. It runs with no network and writes the same bytes
every time.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```
