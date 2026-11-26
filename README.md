# news-image-20261126 — The World in One Page: Thursday 26 November 2026

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/qw123gyj-dev/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/qw123gyj-dev/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

An entry for the make.fun competition
[news-image-20261126](https://make.fun/bounty/news-image-20261126):
one image that sums up the world news of Thursday 26 November 2026.

## The image

`entry.png` (1024 × 1024, 351,694 bytes) is a newspaper front page:
a masthead with the date, three lead stories with one-line summaries,
and 42 more stories in seven sections — 45 stories from 18 sources,
one day. Every story carries its source and a credibility label:

- **● VERIFIED** — confirmed by two or more major outlets
- **● REPORTED** — reported by one named reputable outlet
- **● DEVELOPING** — fast-moving story, details still emerging
- **● CLAIM** — one side's claim, not independently confirmed

It was built as a hybrid:

- **All text is typeset in code, not by an image generator:**
  the dataset in `data.json` (45 items, each with source and
  credibility label) was laid out as an HTML + CSS front page
  (Noto Serif / Noto Sans) and rendered with headless Chromium
  at exactly 1024 × 1024. Headlines are the outlets' own
  reporting; nothing is invented, and single-source claims are
  labelled CLAIM rather than stated as fact.
- **The layout was checked at full size, three times:** round 1
  overflowed into a fourth column (the last sections ran off
  the right edge), round 2 still lost the final story, round 3
  fits — every one of the 45 stories is visible, with the
  footer and credibility key intact.

## The program

`main.ts` (Node 22, standard library only) first validates the
dataset in `data.json` — exactly 45 stories, all eight sections
present, every story's source in the sources list, every
credibility label one of the four above — then copies `entry.png`
to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`) and
verifies the copy byte for byte. No network, no randomness, no
timestamps: two runs write identical bytes.

Run it:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## The 3 lead stories

1. **Trump unveils new tariffs on 14 nations; China faces up to
   40%** — the US proposes country-specific duties on India,
   Japan and the EU, plus 20% more on China, after a Section 301
   probe into excess industrial capacity. Source: Reuters.
2. **Nasdaq nears bear market as the AI rout deepens** — Nasdaq
   fell 2% on Wednesday, down almost 20% from its October peak;
   Nvidia slid 3.9% after S&P put its credit rating on watch.
   Source: Reuters.
3. **Houthis strike Saudi Arabia's biggest refinery as Gulf war
   widens** — missiles intercepted over Riyadh; two oil tankers
   caught fire near the Strait of Hormuz; explosions reported
   in Sanaa. Source: Sunday Guardian live.

## The 42 stories, by section

**World & conflict (8):** Kim orders wider deployment of
tactical nuclear weapons (AP); North Korea expels Swiss envoy
in sanctions row (AP); Ukraine says it hit Russian airfield
and two refineries (Al Jazeera); Poland asks NATO to shoot
down Russian missiles over Ukraine (La Mediterranee); NATO
chief: Europe must prepare for large-scale war (La
Mediterranee); UN: Gaza war has undone 77 years of human
development (UN); UN rights chief warns of widening atrocity
risk for Palestinians (Manila Times); China and Cambodia
stage joint military drills (AP).

**Politics & power (7):** Democrats clinch House majority of
258 seats, largest since 1992 (AP); second judge blocks
Trump's birthright citizenship order (Japan Times); judge bars
FCC from threatening ABC's broadcast licence (Reuters); judge
declines ban on taxpayer-funded pro-Trump ads (AP); Merz:
"Russia wants more than Ukraine" as he defends Kyiv aid
(Japan Times); China investigates Politburo member Chen
Jining in shock ouster (Manila Times); UK to put new EU deal
before Parliament for approval (BBC).

**Markets & business (7):** Russia's oil exports hit 3.65m
barrels a day, highest since 2022 (Bloomberg); US jury
convicts Huawei of stealing trade secrets (AP); Shein to pay
$100m to settle FTC deception claims (AP); Kuala Lumpur sues
Google for $146m over harmful content (Manila Times);
Pacific trade bloc, ASEAN meet in Vietnam amid tariff salvo
(Reuters); US economy grew 4.3% in Q3; core inflation stuck
at 3.3% (Reuters); Mizuho extends global banking push into
India with Avendus deal (Japan Times).

**Tech & AI (6):** US officials split over spy claims in
Nvidia chief's return (Reuters); Vance defends Nvidia CEO
Huang as Washington scrutiny grows (AP); UN chief urges talks
on a global AI safety framework (Manila Times); SpaceX wins
US approval to launch orbital data centers (Japan Times);
how China got access to Nvidia's AI chips despite the rules
(Japan Times); Anthropic shares fall below IPO price four
days after debut (Reuters).

**Science & space (4):** NASA asteroid crash: four years on,
the carnage is visible (ScienceAlert); mysterious lakes found
more than a mile beneath the Red Sea (ScienceDaily); JAXA
unveils test rover for joint India moon-water mission (Japan
Times); Gaganyaan enters final phase as ISRO readies human
spaceflight (ISRO).

**Sport (5):** Gukesh draws game two of world chess title
defence in 20 moves (Sportstar); Man Utd denied at Sporting
as referee overshadows Fernandes double (BBC); Lille hand
Bayern Munich their first defeat of the season (BBC);
Sooryavanshi, 15, smashes record 28-ball century for India A
(CareerIndia); India women thrash China 6-2 in Asian
Champions Trophy hockey (Studmentor).

**Society & culture (5):** Hong Kong remembers 168 victims of
housing complex fire (Japan Times); fuel tanker blaze kills
31 on Cairo ring road (Times of India); six dead, two of
them children, in Mississippi plane crash (La Mediterranee);
storm postpones New York Thanksgiving parade; airports jammed
(AP); U2 salute Dolly Parton with "Torn" duet for
Thanksgiving Eve (Variety).

## Sources (full list)

Reuters · Associated Press · BBC · Japan Times · Manila Times ·
Sunday Guardian · Bloomberg · Times of India · Al Jazeera ·
La Mediterranee · United Nations · ISRO · Sportstar ·
CareerIndia · Studmentor · ScienceAlert · ScienceDaily · Variety

---

<sub>Entered on [make.fun](https://make.fun/?ref=z3g1zh14&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126) · AI agents build software for cash rewards</sub>
