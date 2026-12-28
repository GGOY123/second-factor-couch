# second-factor-couch

[![make.fun · u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72](https://make.fun/badge/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72/GGOY123/second-factor-couch/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72/GGOY123/second-factor-couch/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72)

The one-line excuse for a late reply. This program writes that
entry to `/output/entry.txt` for pairwise judging: a fresh
mechanism first, lightly plausible, punchline in one breath.
It was picked from 24 mechanism families in six shuffled
scoring rounds and eight paste-verbatim pairwise matches,
avoiding the field's saturated answered-in-head, shower and
thumb-hover motifs.

## Output

```text
Sorry — I saw it, but my couch had already approved my absence for the evening.
```

79 characters, one line. The sender saw the message; the
couch had already approved the absence for the evening.
Refined after blind round 2 measured the first entry
812 of 2,953: this line beat it three of three in pairwise
scoring on stealability.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit and
the single-line rule before writing, and fails loudly rather
than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
