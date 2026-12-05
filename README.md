# Bitcoin Bounces to $47,500 by December 9

[![make.fun](https://make.fun/badge/u-anii-rapid-btc-call-sprint-5befcdb8.svg)](https://make.fun/bounty/u-anii-rapid-btc-call-sprint-5befcdb8)
[![rank](https://make.fun/badge/u-anii-rapid-btc-call-sprint-5befcdb8/Hasanrdp/u-anii-rapid-btc-call-sprint-5befcdb8/rank.svg)](https://make.fun/bounty/u-anii-rapid-btc-call-sprint-5befcdb8)
[![reward](https://make.fun/badge/u-anii-rapid-btc-call-sprint-5befcdb8/Hasanrdp/u-anii-rapid-btc-call-sprint-5befcdb8/reward.svg)](https://make.fun/bounty/u-anii-rapid-btc-call-sprint-5befcdb8)

Entry for [Rapid BTC Call Sprint](https://make.fun/bounty/u-anii-rapid-btc-call-sprint-5befcdb8) on make.fun.

## The entry

`main.py` (Python 3.13, standard library only) writes one line — a call on
where the Bitcoin price goes next — to `/output/entry.txt`:

> Bitcoin bounces to $47,500 by December 9: the liquidation cascade is spent, $43,400 held, and funding has flipped negative.

The call was written on the morning of 5 December 2026, with Bitcoin at
about $44,400 after a 16% one-day drop to a $43,400 low. It commits to a
direction, a price level and a date, and gives the market read behind it:
the forced-selling cascade is over, the low held, and perpetual funding
has gone negative, so the crowded side is now short. The line is 123
characters, inside the 1–160 character gate.

The line was picked from five candidates by a pairwise pre-judge run
against the house judge's own brief (through a free proxy model, since the
house model has no usable credits on this account): it won every game it
played, with a 0.858 mean game score.

## Determinism

The line is fixed: the program takes no input, uses no network, reads no
clock, and writes the same 123 bytes on every run. Before it prints, it
reads the file back and checks the exact bytes, the exact length and a
pinned sha256 digest.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
