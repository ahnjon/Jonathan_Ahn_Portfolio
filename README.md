# Jonathan Ahn — Data Science Portfolio

**Co-founder, NYX Aether LLC · Active contributor · Built the Players & Teams experience for an MLB analytics platform**

[My work](#my-work--players--teams) · [Forecasting engine](#the-platforms-forecasting-engine) · [Skills](#skills) · [Live product](https://baseball.nyx-aether.com)

I'm a co-founder of NYX Aether LLC and an active contributor to its MLB analytics platform, where I built the Players and Teams pages, including every individual player and team page. I care about analytics that hold up outside the notebook: numbers with honest context, presented so fans can actually read them.

---

## NYX Aether — Baseball Intelligence

> **My role:** Co-founder of **NYX Aether LLC** and an active contributor to the platform. I developed the **Players** and **Teams** sections, including the individual player and team pages.

[NYX Aether](https://baseball.nyx-aether.com) is a free MLB analytics and forecasting platform that turns public baseball data into plain-language insight: live scores, matchup context, standings, player and team intelligence, and calibrated pregame win probabilities.

## My work — Players & Teams

### Players page

![Players page — MLB hitting leaders](assets/screenshots/players.png)

- MLB top-five leader boards for hitters (AVG, HR, RBI, H, SB, OPS) and pitchers (W, ERA, SV, K, WHIP, FIP), showing tied ranks and MLB's qualified-player minimums for rate stats.
- A season selector and a link to the full season stats table.
- Hot and cold form badges beside hitters. They compare the team's last 10 games with the hitter's own season to date. Mastery-class badges highlight each player's standout skills.
- A "How to read the leaders" glossary that explains every stat in plain language.

### Individual player page

![Individual player page — Yordan Alvarez](assets/screenshots/player.png)

- **Profile header:** headline stats, a radar chart against an elite full season, and a hitter/pitcher toggle.
- **Percentile context:** batting and fielding percentile bars against hitters in the NYX database with 100+ PA, Statcast quality-of-contact percentiles, and MLB league-rank badges.
- **Recent form:** a rolling 10-game trend line across the last 30 games, switchable by stat, with a last 7 / 15 / 30 game table.
- **Storylines:** awards, standout box scores, and season notes. A "What stands out" list ranks feats by how rare they were among qualified hitters, next to an NYX Impact score.
- **Statcast views:** batted-ball spray profile, launch angle, strike-zone profile, and exit velocity distribution.
- **Plate discipline and splits:** K%, BB%, swing, whiff, and contact rates, and splits vs RHP / LHP and home / away, plus an in-season last-14-days split.

### Teams page

![Teams page — season overview and division standings](assets/screenshots/teams.png)

- Recent team performance, including a postseason series recap with game-by-game results and the regular-season head-to-head.
- Season standouts: best record, most runs scored, fewest runs allowed, and longest win streak.
- Division standings for all six divisions, with streaks, postseason outcome, and a last-10 sparkline for every club.

### Individual team page

![Individual team page — Houston Astros](assets/screenshots/team.png)

- **Team header:** record, run differential, division finish, and a radar chart of key team stats.
- **League ranks:** batting, fielding, pitching, and bullpen stats ranked among all 30 clubs.
- **Last 10 games:** results, run differential, and the running record after each game.
- **Context cards:** top hitter and pitcher, team storylines, next game or season status, postseason result, and best MLB rank.
- **Standings, splits, and injuries:** division standings, batting splits (home / away, vs LHP / RHP, last 30 days), and the current injured list.

_Screenshots captured from the live product on November 8, 2026, after the 2026 season ended._

---

## The platform's forecasting engine

The platform's core data science problem: estimate the probability that an MLB home team wins a game **using only information that existed before first pitch**, lock that forecast, and grade it after the game without ever rewriting history.

MLB games are close to coin flips, so the goal isn't a big accuracy number. It's well-calibrated probabilities (a 70% forecast should come true about 70% of the time) and an evaluation process you can trust.

### Two engines

- **Engine 2.2 (production):** a transparent, hand-weighted scoring engine with a calibrated probability layer. It writes the official forecasts in the live product.
- **Engine 3.0 (challenger):** an L2-regularized logistic regression. It runs in shadow mode on the same games and publishes only to candidate-labeled views, with no production authority.

### Methodology highlights

- **Point-in-time feature engineering:** recent form, rolling run differential, season-to-date strength, rest days, and home field, each rebuilt only from data available at prediction time.
- **Walk-forward validation:** a chronological split instead of a random one, so the test set really is "the future".
- **Probability calibration:** identity, Platt scaling, and isotonic regression, chosen on out-of-fold validation data and never on the test set.
- **Proper scoring rules and calibration:** log loss, Brier score, and calibration (ECE) as primary metrics, with AUC and accuracy as secondary checks.
- **Paired champion–challenger testing:** both engines score the *same* games, with bootstrap confidence intervals around the difference.
- **Production ML:** shadow-mode challenger, versioned model and calibration artifacts, monitoring, and rollback.

### How it works

```text
MLB Stats API · Statcast · contextual data
                 ↓
point-in-time feature engineering
                 ↓
Engine 2.2 (production)  ·  Engine 3.0 challenger: logistic regression (L2) → calibration
                 ↓
walk-forward validation → champion–challenger comparison
                 ↓
pregame forecast lock → post-game grading + monitoring
                 ↓
live web product (official forecasts from Engine 2.2)
```

### Validation design (Engine 3.0)

```text
2024                     2025                         2026
TRAIN                    VALIDATION                   TEST
fit model + scaler       model & calibrator choice    final comparison only
```

A random split would leak future seasons into training and make the task look easier than it is. Time is built into the experimental design.

### Engine benchmark — Engine 2.2 vs Engine 3.0

Strict historical benchmark: **120 paired 2026 games across 9 dates**. Both engines scored the same games, so this is a paired model evaluation, not an A/B test (games weren't randomly assigned).

| Metric | Engine 2.2 (production) | Engine 3.0 (challenger) | Δ (3.0 − 2.2) |
|---|---:|---:|---:|
| Log loss ↓ (primary) | 0.701 | **0.685** | −0.016 |
| Brier score ↓ (primary) | 0.254 | **0.246** | −0.008 |
| ECE ↓ (primary) | **0.037** | 0.045 | +0.009 |
| AUC ↑ | 0.511 | **0.557** | +0.046 |
| Accuracy ↑ | **54.2%** | 53.3% | −0.8 pp |

_Log loss / Brier: probability error (lower is better) · ECE: calibration error · AUC: how well the model ranks winners (0.5 = random). Δ is computed from unrounded values, so it can differ from the rounded columns by 0.001._

**Paired uncertainty:** log-loss Δ 95% CI [−0.045, +0.013] · Brier Δ 95% CI [−0.022, +0.007] · sign test p = 0.201

> **Conclusion:** Engine 3.0 is *directionally better* on log loss and Brier score, but the improvement is **not statistically established** because both paired confidence intervals include zero. Engine 2.2 is slightly better on ECE and accuracy.

#### The benchmark that caught its own bug

The first run of this comparison wasn't reproducible. The cause was paginated database reads with no total ordering, so rows could shift across page boundaries between runs. The response:

1. Discarded the original result.
2. Added deterministic ordering to paginated reads and checked that the ordering keys were unique.
3. Re-ran both engines from scratch and reproduced the same 120-game cohort across independent runs.
4. Kept the conservative conclusion above.

---

## Skills

**Sports analytics product (my work):** Player & Team Pages · Leaderboards · Percentile & League-Rank Context · Splits · Rolling Form Trends · Statcast Visualizations

**Platform tech stack:** Python · SQL · PostgreSQL / Supabase · pandas · scikit-learn · TypeScript · Next.js · GitHub Actions · Cloudflare Workers · Vercel

**Platform forecasting methods:** Logistic Regression (L2) · Point-in-Time Features · Platt / Isotonic Calibration · Log Loss · Brier · ECE · Bootstrap CIs · Walk-Forward Validation · Champion–Challenger Evaluation

---

## Contact

GitHub: [@ahnjon](https://github.com/ahnjon)

---

_NYX Aether uses free public data sources (MLB Stats API, Statcast, The Odds API, Kalshi, Open-Meteo, NOAA). It is independent and not affiliated with, sponsored by, or endorsed by Major League Baseball or any data provider. Data shown in the screenshots remains the property of its respective owners._
