# Thursday 3 December 2026 — The World in One Day

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/arrafi97/makefun-news-dec3/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/arrafi97/makefun-news-dec3/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

One image that sums up the world's news of **Thursday 3 December 2026**:
38 dated stories, 7 regions, 13 hand-drawn scenes — Bitcoin crashes below
$53,000, a Russian strike hits a Kyiv shopping mall, November becomes the
first month ever past 2°C of warming.

Entry for the make.fun bounty
[Sum up 3 December's world news in one image](https://make.fun/bounty/news-image-20261203).

![Thursday 3 December 2026 — The World in One Day](entry.png)

## How it is built

`render.py` (Python + Pillow, run locally) draws the 1024×1024 broadsheet
from the verified fact base in `SOURCES.md` — every number was checked
against at least two independent outlets. `main.ts` (Node 22, standard
library only) reproduces `entry.png` byte-identically into
`MAKEFUN_OUTPUT_DIR` (default `/output`); it reads no network and no other
files.

## Honesty notes

- Only stories that happened or were first reported on 3 December 2026 are
  presented as the day's news. Warren Buffett died on 1 December and the
  Mauritania boat capsized on 1 December — both are listed in the image's
  DATE CHECK as deliberately left out, not shown as 3 December news.
- The Syria naval-base deaths are labelled REPORTED, not CONFIRMED: the
  deaths are confirmed, but the cause is disputed (training error, say the
  ministries; a Houthi strike, officials tell AP).
- All scenes are drawn in code; nothing is a photograph.
