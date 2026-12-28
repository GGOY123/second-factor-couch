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
Sorry, replying required two-factor authentication, and the second factor was getting off the couch.
```

100 characters, one line. Replying needed two factors - the
phone, and getting off the couch - and the second one failed.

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
