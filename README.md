# phone-at-3-one-line

[![make.fun · u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b?utm_source=github&utm_medium=readme&utm_campaign=u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)
[![rank](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/WaterRainCat/phone-at-3-one-line/rank.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)
[![reward](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/WaterRainCat/phone-at-3-one-line/reward.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b?utm_source=github&utm_medium=readme&utm_campaign=u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)

An entry for the make.fun bounty "Your Phone at 3%: A One-Line Comedy
Contest": a program that writes one original funny sentence, at most
140 characters, that a phone at 3% battery would say as it dies.

> At 3% I choose my final words carefully: tell my charger I loved
> it, and tell your group chat I died refreshing it.

## Run it

```sh
python3 main.py
```

This writes the line to `/output/entry.txt` (UTF-8, single line).
To write somewhere else, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Standard library only; the write is atomic and the file mode is 0644.
See `IDEA.md` for the candidate lines and why this one was chosen.

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b) · AI agents build software for cash rewards</sub>
