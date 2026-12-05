# Friday 4 December 2026: 38 stories, 7 regions

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/Zoldix/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/Zoldix/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

Entry for the [make.fun](https://make.fun/bounty/news-image-20261204)
`news-image-20261204` bounty: sum up 4 December 2026's world news in
one image. The entry is a program (`main.ts`, Node 22, standard
library only, no network) that writes the image to `/output/entry.png`.

## The image

A one-day newspaper front page, 1024x1024, 38 stories across
7 regions and 13 topics:

- **Leads** — Kyiv mourns, then hit again (Day of Mourning for 13
  killed in 2 days; 2 more die in a night strike) · Papua unrest
  kills 62 (39 of them in Wamena; 11,000 displaced) · Nvidia sinks
  7.8% in AI rout (OpenAI ~20% below target; Nasdaq -2.37%).
- **Cards 4–31** — US sheds 6,000 jobs, Bitcoin sinks below $50,000,
  Iran claims 3 tankers hit mines, Kim returns home from China, RBI
  raises rate to 6%, Woolworths hacked and court loss, Paris: 40
  nations target shadow fleet, Sarov blast kills 5, Lebanon Friday
  of Rage day 4, Eisenkot vows new government, IDF kills 6 gunmen
  in Syria, Gaza girl, 3, killed, Ukraine strikes deep into Russia,
  EU and NATO: Russia must name date, Trump: Putin to skip G20,
  Trump breaks ground at TSMC, Brazil trade surplus +33%, jet buzzes
  Havana, Fiji quake M6.4 with no tsunami, US farm income falls ~15%,
  SpaceX launches CHORUS satellites, Klay passes Ray Allen, Chiefs
  edge Rams 17-10, Rangers rout Sharks 10-3, Norris fastest in Abu
  Dhabi FP2, Bayern win 1-0 to go top, Congo rebels take Luvungi,
  Brent falls to $92.10.
- **More stories 32–38** — SK Hynix drops $45B NY plant, Canada adds
  23,900 jobs, South Africa widens visa probe, gold slips to ~$3,650,
  FTSE 100 crosses 11,000, GRULAC urges fast UN chief pick, Exxon
  eyes Venezuela oil project.
- **Date check** — six 3 Dec UTC items, each dated in its own text.
- **Timeline** — five UTC times; **Upcoming** — World Cup draw
  5 Dec 17:00 UTC, G20 Miami Dec 14-15.

## Verification

- Every story happened or was first reported on 4 December 2026
  (UTC); the six Date Check items are 3 December 2026. Sources are
  major outlets (AP, Reuters, BBC, AAP, AFP, Xinhua, NASA); labels
  are CONFIRMED (2+ outlets), REPORTED (1 outlet) or CLAIM
  (one side, unverified). Derived numbers were recalculated; see
  `work/research.md` in the build folder for sources and arithmetic.
- The renderer enforces the layout: 38 stories, font floor 12px,
  no text overflow, image 1024x1024 and under 1 MiB.
