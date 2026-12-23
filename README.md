# baseball-projection

An MLB betting model. It simulates games one plate appearance at a time, turns the results into a chance for each prop, and compares that chance to the price.

**Status:** planning. Nothing here is built or tested yet.

## The rule

A good prediction at a bad price still loses. Every play needs two things: a probability from the model, and a payout that beats it.

| Price or payout | Hit rate needed to break even |
|---|---|
| -110 | 52.4% |
| -120 | 54.5% |
| -140 | 58.3% |
| 3-pick at 6x | 55.0% per leg |
| 2-pick at 7.5x | 36.5% per leg |

## What it covers

Two separate models with separate tracking, so longshots never skew the main results.

**Main model**

- NRFI / YRFI
- Hits + runs + RBIs
- Hitter fantasy score
- Hitter strikeouts
- Pitcher strikeouts, overs and unders (on probation: dropped if the backtest loses)

**Longshot model (small stakes)**

- Home runs
- RBIs
- Stolen bases
- Same-game stacks
- Sneaky Homer Finder: lesser-known bats with real power in a good spot

## How it works

One game simulator feeds every prop. A solo homer is a hit, a run and an RBI at the same time, so separate models for each stat would misprice combo props and stacks.

1. **Build the matchup.** Hitter profile against pitcher profile, including pitch mix and handedness.
2. **Adjust for the setting.** Ballpark, weather, umpire and defense.
3. **Simulate each plate appearance.** Strikeout, walk, or ball in play. Balls in play use exit velocity and launch angle.
4. **Track the bases and outs.** This is what makes runs and RBIs realistic.
5. **Repeat thousands of times.** Count how often each prop, or full stack, cashes.
6. **Compare to the price.** Pinnacle is the sharp reference when it has the line.

## Inputs

**Hitters:** barrel %, hard-hit %, xBA, xwOBA, strikeout and walk rate, whiff and chase rate by pitch type, platoon splits, batting order spot.

**Pitchers:** strikeout and walk rate, pitch mix, whiff rate by pitch, barrels and hard contact allowed, pitch counts, how early the manager pulls him. ERA and WHIP are only a light check, since defense and luck move them a lot.

**By prop**

| Prop | What matters most |
|---|---|
| NRFI | Both starters against the top 3-4 hitters. Not NRFI streaks. |
| Hits + runs + RBIs | Contact quality, power, order spot, hitters around him |
| Home runs | Barrel %, fly balls, park, wind, pitcher's homer rate |
| RBIs | Power, plus on-base % of the hitters ahead of him |
| Stolen bases | Pitcher's time to the plate, catcher's arm, sprint speed, attempt rate |
| Pitcher strikeouts | Ks per batter, dropping each time through the order, and how long he lasts |

Career and pitch-mix data count for more than short hot streaks.

## Data

| Source | Used for |
|---|---|
| Baseball Savant (Statcast) | Pitch and batted-ball data, sprint speed, catcher throwing |
| FanGraphs | Season stats and pitcher metrics |
| MLB Stats API | Schedules, lineups, box scores, results |
| The Odds API | Lines and prices. **To check:** cost and coverage of historical MLB prop odds |

## Guardrails

- **Price cap** on heavily juiced plays
- **Over/Under bias check** in every report
- **Exposure cap** on how much rides on one player per day
- **At-bats filter** on sneaky homers: 7th or higher in the order, low pinch-hit risk
- **Unconfirmed lineups** are flagged, never assumed
- **No peeking:** backtests only use what was known before first pitch
- **Shadow first:** new ideas run beside the live card and merge only if testing shows they help

## Build order

1. Pull Statcast data and game results for past seasons
2. NRFI backtest, since every game gives a clean yes or no
3. Plate appearance simulator
4. Hits + runs + RBIs and pitcher strikeouts, tested side by side
5. Add prices and measure profit, not just accuracy
6. Steals, homers, RBIs and stacks
7. Daily card, grading and results report
8. Shadow run from Opening Day before any real money

## Ideas to test

- Do starters really struggle more in the first inning?
- Do RBI overs on power hitters pay better than their home run lines?
- How much are late at-bats in a blowout worth?
- Are lesser-known hitters priced worse than stars?
- Do pitchers show signs of tiring, like lost velocity or missing high, before the runs score?

---

Projections are estimates, not guarantees. Only bet what you can afford to lose.
