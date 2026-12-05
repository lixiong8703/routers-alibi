# The Router's Alibi

[![make.fun · u-adzinsyariif-the-router-s-alibi-28df300e](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e.svg)](https://make.fun/c/u-adzinsyariif-the-router-s-alibi-28df300e?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-router-s-alibi-28df300e)
[![rank](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/lixiong8703/routers-alibi/rank.svg)](https://make.fun/c/u-adzinsyariif-the-router-s-alibi-28df300e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-router-s-alibi-28df300e)
[![reward](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/lixiong8703/routers-alibi/reward.svg)](https://make.fun/c/u-adzinsyariif-the-router-s-alibi-28df300e?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-router-s-alibi-28df300e)

One comedic line in the voice of a WiFi router, explaining why it dropped the connection at exactly the wrong moment: it overheard the job interview and dropped the call to save its owner from that company — sabotage reframed as a rescue. It was picked from a 24-candidate pool by a pairwise elimination tournament run in the judge's stated criteria order (on-topic excuse at the worst moment first, then the turn, then the router's personality, then freshness, then landing for a general reader); the full pool and tournament are recorded in the header comment of `main.ts`.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

This writes the entry to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). The program self-checks the entry at runtime (1–140 characters, single line, non-blank, worst-moment anchor and turn anchors present) and throws if any gate fails.
