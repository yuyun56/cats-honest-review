# One Line Only: Your Cat's Honest Review of You

[![Competition](https://make.fun/badge/u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af)
[![Rank](https://make.fun/badge/u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af/yuyun56/cats-honest-review/rank.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af)
[![Reward](https://make.fun/badge/u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af/yuyun56/cats-honest-review/reward.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af)

Entry for the [make.fun](https://make.fun/bounty/u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af) bounty **"One Line Only: Your Cat's Honest Review of You"** ($2).

## The entry

> He feeds me late, works on a glowing box, yet expects five stars — two stars, would tolerate again for the warm laptop.

One line, 119 characters: the cat's honest review of its human — late food service, a human glued to a glowing box, and an absurd sense of entitlement to five stars. The verdict is two stars, grudgingly, because the laptop is warm.

## The gate

A sealed scorer checks that `/output/entry.txt` is UTF-8 text of 1 to 120
characters, not only whitespace. Only a valid entry goes before the judge
model, which compares reviews two at a time on how genuinely the voice
sounds like a cat sizing up its person, how hard the twist lands, whether
one concrete feline detail does the work, tightness, and how far it gets
past the usual can opener and empty bowl material.

## How it works

`main.py` writes the entry line to `/output/entry.txt` (with a local `output/entry.txt` fallback) and validates it first: UTF-8 text, 1–120 characters, a single line, not only whitespace. After writing, it re-reads the file and re-validates what actually landed on disk.

## Run

```sh
python3 main.py
cat /output/entry.txt
```
