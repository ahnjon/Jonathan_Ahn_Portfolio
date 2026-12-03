# Jonathan Ahn — Data Science Portfolio

**Co-founder, NYX Aether LLC · Active contributor · Built the NBA and MLB Players & Teams experience for a sports analytics platform**

[NBA work](#my-work--nba-players--teams) · [MLB work](#also-built--mlb-players--teams) · [Forecasting engine](#the-platforms-forecasting-engine) · [Skills](#skills) · [Live product](https://baseball.nyx-aether.com/?sport=nba)

I'm a co-founder of NYX Aether LLC and an active contributor to its sports analytics platform, where I built the Players and Teams pages for the NBA and MLB, including every individual player and team page. I care about analytics that hold up outside the notebook: numbers with honest context, presented so fans can actually read them.

---

## NYX Aether — Baseball & Basketball Intelligence

> **My role:** Co-founder of **NYX Aether LLC** and an active contributor to the platform. I developed the **Players** and **Teams** sections for the **NBA** and **MLB**, including the individual player and team pages.

[NYX Aether](https://baseball.nyx-aether.com) is a free sports analytics platform that turns public data into plain-language insight: live scores, matchup context, standings, player and team intelligence, and pregame win probabilities from betting markets. Its NBA Players and Teams pages cover league leaders, a directory of current players, conference standings, and a page for every player and every current club, with the stats computed from stored box scores, results, and shot data.

## My work — NBA Players & Teams

The NBA pages share the design of the MLB pages and are built around basketball's own numbers: per-game averages, shooting efficiency, plus-minus, pace, and offensive and defensive ratings.

### NBA Players page

[Live page →](https://baseball.nyx-aether.com/players?sport=nba)

![NBA Players page — season leaders and big games](assets/screenshots/nba-players.png)

- **Season leaders:** nine top-five boards (points, rebounds, assists, steals, blocks, field-goal %, threes made, three-point %, and free-throw %). Only qualified players rank: at least 70% of their club's games for the per-game boards, and the NBA's prorated minimums for the shooting boards.
- **Big games:** switchable top-five lists of the players with the most triple-doubles or double-doubles, and the most 30-, 40-, or 50-point games, with ties marked.
- **League leaders ticker:** a slowly scrolling row with the leader in all nine categories. It pauses under the mouse, and every name opens that player's page.
- **Hot, cold, and injured marks:** a flame or snowflake after a name compares a player's last five games with his earlier games this season across six stats, stacked up to three times by level. A white cross on red flags players on the latest injury report as out, doubtful, questionable, or day-to-day. Hover a mark for the details.
- **How to read:** a plain-language guide to per-game values, qualification, ties, the marks beside names, and where the numbers come from.

### NBA player directory

[Live page →](https://baseball.nyx-aether.com/players?sport=nba&players=current)

![NBA player directory — current players sorted by points per game](assets/screenshots/nba-player-directory.png)

- **Two lists:** Current Season shows every player on the latest daily list of current NBA players, with games played and this season's per-game averages. All History switches to every stored player, former franchises included, with career averages.
- **Sort by stat:** the list opens on points per game. Click any stat header from MIN to +/- to sort by it, and click again to flip the order. Every column header explains itself on hover.
- **Filter and search:** by position (G, F, or C, combination positions included), by team from a menu grouped by conference, or by the start of a first or last name.
- **At a glance:** the Current Season list carries the same hot, cold, and injured marks as the NBA Players page. The directory shows 50 players a page, links to every player's page and every current club's page, and turns into compact cards with a Sort menu on a phone.

### Individual NBA player page

[Live page →](https://baseball.nyx-aether.com/players?sport=nba&player=56677822)

![Individual NBA player page — Victor Wembanyama](assets/screenshots/nba-player.png)

- **Profile header:** position, height, weight, college or pre-NBA club, country, and draft slot; the season's per-game line; and a radar chart of six stats against an elite full season.
- **Highlights:** a standout card (here, his #1 NBA rank in blocks per game), plus his double-doubles and triple-doubles this season, with a mark for each of his last 10 games.
- **Last 10 games and next opponent:** last-10 averages, the team's record in those games, and his plus-minus; then the team's next game, with his numbers against that opponent this season and last, the opponent's defensive ranks, and both clubs' injury counts. Both clubs' injury lists and the game's analysis page are one click away.
- **Recent form:** a game-by-game bar chart against his average for points, rebounds, assists, PRA (the three added together), threes made, steals, or blocks, over his last 5, 10, or 20 games (all, home, or away), with this season's game log in a pop-up (below).
- **Storylines:** "In the news" items on streaks, hot stretches, and big box scores, and a "What stands out" note.
- **Splits, minutes, and usage:** home / away, wins / losses, starter / bench, and back-to-back (0 days rest) splits with true shooting, plus his minutes and usage rate over the last 10 games against his season average.
- **Shooting:** a half-court shot chart with his FG% and attempts in eight areas, each graded Poor, Average, or Good once it has 5 attempts; a scoring profile (true shooting against the NBA average; points from twos, threes, and free throws); and makes and attempts by zone.
- **Career and injuries:** a career card whose "All career stats" pop-up lists every season, and an injury card with his status on the latest injury report and a pop-up of major injuries on the reports stored since October 27, 2026.

<p align="center"><img src="assets/screenshots/nba-player-game-log.png" width="780" alt="See full stats pop-up — Victor Wembanyama's last 10 games"></p>
<p align="center"><em>Pop-up: "See full stats" opens his game log for the last 5, 10, or 20 games, or the whole season.</em></p>

### NBA Teams page

[Live page →](https://baseball.nyx-aether.com/nba/teams)

![NBA Teams page — conference standings](assets/screenshots/nba-teams.png)

- **Conference standings:** all 30 clubs in side-by-side Western and Eastern Conference tables with record, win %, streak, a last-10 W/L strip, point differential per game, and the next opponent. Every club name opens its team page.
- **Conference highlights:** each conference's Leader, its Hottest club (the longest active winning streak), and its Best Diff. (the highest point differential per game).
- **Hot and cold form:** a flame (wins) or snowflake (losses) after a club's name shows its form over the last 10 games: once for 6 or 7, twice for 8 or 9, and three times for all 10.
- **Team leaders ticker:** the league leader in nine team stats, from points scored and fewest points allowed to three-point %.
- **Filter, search, and sort:** show the West or East alone, switch to a Divisions view of all six divisions, search for a team, or sort by record, point differential, streak, or name.

### Individual NBA team page

[Live page →](https://baseball.nyx-aether.com/nba/teams/sas)

![Individual NBA team page — San Antonio Spurs](assets/screenshots/nba-team.png)

- **Team header:** record, games behind, point differential, conference and division place, and last season's record; points scored and allowed per game, net rating, and pace; and a six-sided chart that places the club's offensive and defensive ratings, shooting, turnovers, offensive rebounding, and free-throw rate within this season's league range.
- **Team strength and last 10 games:** the club's standout NBA rank; the last-10 record, point margin, and streak; and the next game, with the record against that opponent this season and last, the last meeting, the opponent's defensive ranks, and both clubs' injury counts.
- **Recent form:** a bar per game for point margin, points scored, or points allowed. Switch between the whole game, either half, or any quarter; all, home, or away games; and the last 5, 10, or 20 games or the whole season. Clicking a bar opens the club's box score for that game (below).
- **Top players and rookies:** the club's five leading scorers with a last-5 trend against their season average, and a Rookie Watch of its newest draft class.
- **Splits that matter:** record and point margin at home and away, against each conference, on back-to-backs and with rest, and against teams at .500 or better and below .500.
- **Ranked team stats:** team efficiency with a Four Factors switch, an offense profile, and a defense & rebounding card, each stat ranked among the 30 clubs.
- **Context:** team storylines, the latest availability report, the full conference standings, and next-game context with rest days, the season series, and the games after it.

<p align="center"><img src="assets/screenshots/nba-team-box-score.png" width="780" alt="Box score pop-up — Spurs vs Celtics, November 29"></p>
<p align="center"><em>Pop-up: each bar in the Recent form chart opens the club's box score for that game.</em></p>

_Screenshots captured from the live product on December 3, 2026, during the 2026–27 NBA regular season._

## Also built — MLB Players & Teams

The MLB Players and Teams pages came first. _Captured December 3, 2026, after the 2026 MLB season ended._

<p>
  <img src="assets/screenshots/mlb-players.png" width="49%" alt="MLB Players page — hitting leaders">
  <img src="assets/screenshots/mlb-player.png" width="49%" alt="Individual MLB player page — Yordan Alvarez">
</p>
<p>
  <img src="assets/screenshots/mlb-teams.png" width="49%" alt="MLB Teams page — final 2026 division standings">
  <img src="assets/screenshots/mlb-team.png" width="49%" alt="Individual MLB team page — Houston Astros">
</p>

- **Players:** MLB's top five in six hitting and six pitching categories, with tied ranks, qualified-player minimums for rate stats, hot and cold form marks for hitters, skill badges (mastery classes such as Slugger), a plain-language How to read guide, and a link to the season stats table.
- **Player page (Yordan Alvarez):** headline stats with a radar chart against an elite full season; batting and fielding percentile bars against hitters in the NYX database; a rolling 10-game form chart; storylines with his 2026 awards; Statcast batted-ball, launch-angle, zone, and exit-velocity charts; plate discipline and splits; and a career stats card (2026 so far).
- **Teams:** all six division tables with a last-10 W/L strip, run differential per game, games behind, and postseason results, plus the World Series recap and season standouts.
- **Team page (Houston Astros):** record, run differential, and division finish; batting, fielding, pitching, and bullpen stats ranked among all 30 clubs; and the last 10 games, top players, storylines, standings, splits, and the injured list.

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

**Sports analytics product (my work):** NBA & MLB Player and Team Pages · League Leaderboards · Sortable Player Directory · Conference Standings · Shot Charts · Rolling Form Trends · Hot/Cold Form Ratings · Splits & Percentile Context · Injury Reports · Statcast Visualizations

**Platform tech stack:** Python · SQL · PostgreSQL / Supabase · pandas · scikit-learn · TypeScript · Next.js · GitHub Actions · Cloudflare Workers · Vercel

**Platform forecasting methods:** Logistic Regression (L2) · Point-in-Time Features · Platt / Isotonic Calibration · Log Loss · Brier · ECE · Bootstrap CIs · Walk-Forward Validation · Champion–Challenger Evaluation

---

## Contact

GitHub: [@ahnjon](https://github.com/ahnjon)

---

_NYX Aether's data sources include the MLB Stats API and Statcast for baseball, BALLDONTLIE for basketball, The Odds API for market prices, and Open-Meteo and NOAA for weather. It is independent and not affiliated with, sponsored by, or endorsed by Major League Baseball, the National Basketball Association, the National Football League, or any data provider. Data, team names, and trademarks shown in the screenshots belong to their respective owners._
