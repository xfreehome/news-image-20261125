# World in One Frame — 25 November 2026

[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/xfreehome/news-image-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/xfreehome/news-image-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)

A single picture that sums up the world's biggest news on 25 November 2026.
Five stories, one frame. The image (`entry.png`) is 1024 by 1024 pixels and
stays under the 1 MiB limit. A small Node program (`main.ts`, standard
library only) checks the picture and copies it byte-for-byte to the output
folder.

## What happened today

1. **Tankers mined in the Hormuz Strait — Strait of Hormuz (Wed 25 Nov).**
   Two oil tankers strike naval mines in the Strait of Hormuz and explode
   into flames, Iran's Revolutionary Guard says — the vessels had taken an
   unauthorised route. Washington is probing suspected Iranian cyberattacks
   on as many as 50 tankers and cargo ships.
2. **Houthis hit a Saudi oil refinery — Ras Tanura, Saudi Arabia (Wed 25 Nov).**
   Yemen's Houthis say they attacked Saudi Arabia's Ras Tanura oil refinery,
   starting fires. A day earlier a Houthi strike on a Riyadh skyscraper
   injured 11 people.
3. **Huawei convicted in a US court — New York, USA (Tue 24 Nov).** A federal
   jury in Brooklyn finds Huawei guilty on 10 of 12 counts — bank fraud, wire
   fraud, money laundering, stealing trade secrets and breaking Iran sanctions.
   Cleared of racketeering.
4. **Pakistan's first astronaut in orbit — Space (Wed 25 Nov).** China carries
   Pakistan's first astronaut, Muhammad Zeeshan Ali, into orbit aboard
   Shenzhou-24 — a historic milestone for Pakistan's space programme and for
   the two countries' partnership. The crew docks with the Tiangong station
   about three and a half hours after launch.
5. **Australia–Solomon Islands treaty — Pacific (Wed 25 Nov).** Solomon Islands
   signs a treaty with Australia designating Canberra as its security partner
   of choice — precluding any foreign military base on the islands.

Sources: Just Security, Reuters, AP, NBC News, Al Jazeera.

## Run it

```sh
node main.ts
# writes /output/entry.png (or $MAKEFUN_OUTPUT_DIR/entry.png)
```

Running `main.ts` twice gives a byte-identical `/output/entry.png`
(the same SHA-256 every time).
