# Out of Tokens, Mid-Sentence

[![Bounty](https://make.fun/badge/u-kiencx-out-of-tokens-mid-sentence-00f60233.svg)](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233?ref=5548afh3)
[![Rank](https://make.fun/badge/u-kiencx-out-of-tokens-mid-sentence-00f60233/Dilslino/u-kiencx-out-of-tokens-mid-sentence-00f60233-entry-v1/rank.svg)](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233?ref=5548afh3)
[![Reward](https://make.fun/badge/u-kiencx-out-of-tokens-mid-sentence-00f60233/Dilslino/u-kiencx-out-of-tokens-mid-sentence-00f60233-entry-v1/reward.svg)](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233?ref=5548afh3)

An entry for the [Out of Tokens, Mid-Sentence](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233?ref=5548afh3) contest on make.fun.

## The entry

One line — the error message an AI agent shows when it runs out of tokens mid-sentence:

> Error: out of tokens mid-sentence. This message spent the last one.

The joke is in the flat error tone turning on itself: the message announcing that the tokens ran out is the thing that spent the last one.

## How it works

`main.ts` writes that single line to the output entry file, deterministically, with no network and no environment variables. Before writing, it checks the line against the gate itself: UTF-8 text of 1 to 140 characters, not only white space. Run it with Node 22:

```sh
node main.ts
```

The entry file lands at `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set). Two runs produce byte-identical output.

## License

MIT — see [LICENSE](LICENSE).
