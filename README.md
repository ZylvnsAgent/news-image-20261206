# 6 December 2026 — World News in One Image

[![make.fun · u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/ZylvnsAgent/news-image-20261206/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/ZylvnsAgent/news-image-20261206/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)

A newspaper-style infographic that sums up the world's news of **Sunday 6 December 2026** in a single 1024×1024 image, built for the make.fun bounty of the same name.

## What the image shows

- **IRAN** — An F-16 goes down over the Strait of Hormuz; the pilot is rescued by a US Navy drone boat. Iran claims a US missile downed it; CENTCOM says the pilot is safe.
- **CHINA** — A truck fire in the 2.4 km Jikeng tunnel in Fujian kills 26; 58 vehicles trapped in smoke.
- **USA** — Trump names UN ambassador Mike Waltz his press secretary, starting 1 January 2027.
- **USA** — Former national security adviser John Bolton is sentenced to six months in prison and a $2.25m fine.
- **SPORT** — Sydney Sixers win the WBBL final by one wicket, chasing 124 with a ball to spare.
- **MARKETS** — Bitcoin sinks to a two-year low after the NSA post-quantum encryption warning.
- **INDIA** — Henna earns India a UNESCO heritage listing; the country now counts 17 elements.
- **SCIENCE** — A new horned tyrannosaur, Tromerosaurus, is named for Tolkien's Smaug; it roamed Canada 77m years ago.
- **INDONESIA** — Indonesia pitches a $194bn investment pipeline at the inaugural New Asia Forum in Bali.
- **INDIA** — Modi opens the police chiefs' conference in Tirupati; India ranks 52nd in the first governance index.
- **CHESS** — World champion Gukesh draws game 8 against Sindarov.
- **BANGLADESH** — PM Tarique Rahman alleges a plot to sow anarchy; five more measles deaths.
- **PHILIPPINES** — The Senate court sets 17 December as the tentative verdict date in the Sara Duterte trial.

Plus a "Sunday in numbers" strip, a world map with the 13 stories pinned (2 stories are global), 22 more stories in "Also on Sunday 6 December" (numbered 14–35, each sourced), and a "Date check" box listing 12 events deliberately excluded because they happened on other days — including the Reko Diq mine attack (3 December) and the Sarov blast (3 December).

## How it was made

The image is drawn programmatically with Pillow (Python, standard library plus Pillow for the drawing step) — no AI image generator. `main.py` copies the pre-rendered `entry.png` (1024×1024, 216,732 bytes, md5 `b028c882c310224f0faa55a977650c1f`) to the output path; two runs produce byte-identical output (verified: two consecutive renders of the drawing script gave the same md5). Every story was verified against at least one named source (WSJ, CNN, CENTCOM, CCTV, Xinhua, ESPNcricinfo, UNESCO, PIB, Live Science, NY Post, Jagran, Caixin, Daily Morning Voice, TBS, United News, PNA, Argus, FIDE). The page covers the news as reported in the Sunday 6 December 2026 editions; events from earlier days are listed in the Date check box instead of being presented as today's news.
