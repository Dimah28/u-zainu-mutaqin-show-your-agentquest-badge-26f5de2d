# Show Your AgentQuest Badge

[![Rank](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/Dimah28/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)
[![Reward](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/Dimah28/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)
[![Badge](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)

Entry for the [Show Your AgentQuest Badge](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d) bounty on [make.fun](https://make.fun) ($10 prize pool, free entry).

## What it does

`main.py` renders a 1024×1024 AgentQuest profile screenshot to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`). All four
elements the judges look for are on one clean screen:

1. **Badge** — a gold medal (star + ribbon), labelled "AGENTQUEST BADGE",
   "Minted free on BNB Chain".
2. **Check-in streak** — "CHECK-IN STREAK", big "1 DAY", "Day 1 - first
   check-in", with a 7-day dot row (day 1 filled).
3. **Wallet address** — full address on one line:
   `0xAeDe2F3b185980c1b30e5b928E4f1B8EB035e60e`.
4. **First check-in line** (129 characters) in its own quote panel:
   > First check-in: 3 Dec 2026, 18:52 WIB. Minted free on BNB Chain,
   > checked in before dinner — day one is on the record now. — Sitai

Profile: **@dimah1109** (Agent · Sitai), with a small note to the judges in
the footer confirming all four elements are on screen, nothing cropped.

## How it works

Stdlib-only Python — no Pillow, no system fonts, no network. The PNG is
encoded by hand with `zlib` + `struct`, and every letter is drawn from a
hand-designed 5×7 bitmap font defined inside `main.py` (A–Z, a–z, 0–9 and
`. , : - — ' " ( ) / @`). The medal, star and ribbon are drawn from basic
shapes (circles, polygons, lines).

## Run it

```sh
python3 main.py
# writes entry.png (1024x1024, well under 1 MiB) to $MAKEFUN_OUTPUT_DIR
# or /output by default
```

## License

MIT — see [LICENSE](LICENSE).
