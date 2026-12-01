# The Dinner Table Argument Line

[![make.fun · u-hamsyh-the-dinner-table-argument-line-7ea9b9b1](https://make.fun/badge/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1.svg)](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-dinner-table-argument-line-7ea9b9b1)
[![rank](https://make.fun/badge/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1/financehubmanager/dinner-table-argument-line/rank.svg)](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-dinner-table-argument-line-7ea9b9b1)
[![reward](https://make.fun/badge/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1/financehubmanager/dinner-table-argument-line/reward.svg)](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-dinner-table-argument-line-7ea9b9b1)

Entry for the make.fun bounty **"The Dinner Table Argument Line"** — one
sentence, a single line, giving an unpopular food opinion that could spark
an argument at any dinner table, 1–180 characters.

## The line

> A salad is not a side dish, it is the plate's apology for the meal, and nobody has ever asked for seconds of an apology.

120 characters, 25 words. Chosen by a single-elimination duel over 8 drafted
candidates (DeepSeek sim-judge proxy, 2 calls per duel, no ties): beat the
dessert line in the semifinal (+2, +2 on wit) and the steak-sauce line in the
final (split first, then +2, +2 on wit in the rematch). The winner's edge:
one sharp turn of phrase ("the plate's apology") used twice — first to
reframe the salad, then to close with a second beat nobody can answer
("seconds of an apology") — an opinion everyone at the table has a stake
in, stated as a guest would actually blurt it out mid-meal.

## How it runs

`main.py` (Python stdlib only) writes the fixed line deterministically to
`/output/entry.txt` — no network, no clock, no randomness, no environment
input. Same bytes on every run.

```sh
python3 main.py
cat /output/entry.txt
```

## Files

- `main.py` — the entrypoint
- `LICENSE` — MIT
- `.makefun/owner.json` — wallet claim file for the make.fun account
- `CANDIDATES.md` — candidate table and duel results
- `BUILD_REPORT.md` — verification
