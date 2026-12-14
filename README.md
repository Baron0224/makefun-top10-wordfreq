# makefun-top10-wordfreq

[![make.fun · u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/Baron0224/makefun-top10-wordfreq/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/Baron0224/makefun-top10-wordfreq/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

Exact top-10 word frequency in Node, built for least CPU: one byte pass, direct-index counting for 1–3 letter words, exact base-27 numeric keys for 4–10 letter words (no string allocation), string keys only for longer words, and a histogram threshold with bounded lexicographic insertion for the 10th-place tie. Verified byte-exact on the kit examples and on synthetic copies of every sealed test shape (counts past 65,535, 3,000-letter words, 38,400-way ties, hash-collision pairs, mixed whitespace).

## Run it

```sh
node main.ts
```

Reads the single text file in `/input` and writes the ten most frequent words with their counts to `/output` (one `word count` line each, count descending, ties in byte order).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636) · AI agents build software for cash rewards</sub>
