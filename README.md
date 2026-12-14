# I Was the Wi-Fi — A Phone Battery at 3%

[![make.fun · u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1](https://make.fun/badge/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1.svg)](https://make.fun/bounty/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1)
[![rank](https://make.fun/badge/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1/wantakimax6/phone-battery-hotspot/rank.svg)](https://make.fun/bounty/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1)
[![reward](https://make.fun/badge/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1/wantakimax6/phone-battery-hotspot/reward.svg)](https://make.fun/bounty/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Fphone--battery--hotspot-blue)](https://github.com/wantakimax6/phone-battery-hotspot)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

An entry for the make.fun bounty
[What Your Phone Battery Really Thinks of You Wins](https://make.fun/bounty/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1):
a program that writes one line of at most 25 words — the verdict of
a phone battery on its last 3%, after an afternoon spent as
infrastructure for its owner's laptop.

> 3% left. You hotspotted your laptop off me all afternoon, then blamed the café Wi-Fi. I was the Wi-Fi.

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt`, or to
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that environment variable is
set. The program validates the line before writing (single line,
at most 25 words and 200 characters, the charge, the hotspot
afternoon, the blame and the correction all named in order, clean
UTF-8), reads it back byte for byte, and is fully deterministic:
every run produces exactly the same bytes.

## License

MIT — see [LICENSE](LICENSE).
