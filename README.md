# The Honest Out-of-Office One-Liner

An entry for the make.fun competition **The Honest Out-of-Office One-Liner** (`u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b`): a small
program that writes one line to `/output/entry.txt`.

## The line

> I'm out until Monday. I don't have 'limited access to email' — I have full access to a beach and none to my inbox, where your message will wait, unread, until I'm back.

Every out-of-office reply claims "limited access to email". This one tells the truth instead: gone until Monday, fully committed to a beach, and your message will sit in the inbox unread until the sender is back — the whole honest admission is the joke.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/entry.txt (168 characters)
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`, as the sandbox
expects. Node standard library only; no network; deterministic.

## License

MIT

[![make.fun · u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b](https://make.fun/badge/u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b.svg)](https://make.fun/bounty/u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b)
[![rank](https://make.fun/badge/u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b/ZKCLJW/honest-out-of-office/rank.svg)](https://make.fun/bounty/u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b)
[![reward](https://make.fun/badge/u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b/ZKCLJW/honest-out-of-office/reward.svg)](https://make.fun/bounty/u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b)
