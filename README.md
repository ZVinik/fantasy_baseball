# ESPN Fantasy Baseball — Zach Vinik's fork

This is a fork of [lbenz730/fantasy_baseball](https://github.com/lbenz730/fantasy_baseball), Luke Benz's R codebase for our ESPN fantasy baseball league. It scrapes league and MLB data, runs an R Shiny analytics app, fits win-probability models, and makes graphics.

The base pipeline, Shiny app, and pre-game win-probability model are Luke's. **My contributions are the three projects below.** The weekly report ([PR #1](https://github.com/lbenz730/fantasy_baseball/pull/1), [PR #3](https://github.com/lbenz730/fantasy_baseball/pull/3)) and the rolling-average charts were both merged into the live league app upstream.

| Project | What it is | Where |
|---|---|---|
| [Real-time win probability](#1-real-time-win-probability-model) | Play-by-play win probability for live fantasy matchups, with the WP swing of every play | [`real_time_probability/`](real_time_probability/) |
| [Weekly report](#2-weekly-report) | Auto-generated weekly recap graphics plus a new app tab | [`app/figures/weekly_summary.R`](app/figures/weekly_summary.R) |
| [Player rolling-average charts](#3-player-points-over-time-rolling-averages) | Interactive charts of individual MLB players' production over time against the league | [`app/helpers.R`](app/helpers.R) (`roll_avg_plot()`) |

---

## 1. Real-time win probability model

**Goal:** Estimate the probability that each team wins a fantasy matchup, updated after every MLB play, and attribute the exact change in win probability to each play (for example, how much *"Carson Benge singles off Luzardo"* moved each team's chances).

**[▶ Open the interactive chart](https://zvinik.github.io/fantasy_baseball/win_prob_demo.html)**: hover over any point to see the play, the player, and how much it moved the win probability.

[![Running score and real-time win probability over one matchup week](docs/img/win_prob_demo.png)](https://zvinik.github.io/fantasy_baseball/win_prob_demo.html)

*Top: each team's running fantasy score, play by play. Bottom: the live win probability. Purple diamonds mark roster moves.*

The model is built as a staged pipeline. Each stage writes its outputs to disk and has to pass a validation check before the next stage builds on it:

| Stage | What it does |
|---|---|
| **0. ID crosswalk** | Maps ESPN fantasy player IDs to MLBAM IDs (98.4% match rate) |
| **1. Play-by-play scraper** | Scrapes MLB play-by-play for 2023–2026 into event, moment, and pitcher-appearance tables |
| **2. Score timeline** | Rebuilds each fantasy team's running point total, play by play, from rosters, lineups, and league scoring rules, including start caps and penalties. **Matches ESPN's official final scores exactly for 156/156 team-matchups in 2026** |
| **3. In-progress pitcher EV** | Models end-of-game pitcher bonuses as probability-weighted expected values that update every play: a GAM for P(quality start), GLMs for P(complete game) and P(shutout), and a two-stage save-situation gate plus a multinomial model for reliever save/hold/blown-save outcomes. Trained on 2023–2025 MLB-wide data and checked for calibration on a held-out split |
| **4. Win-probability engine** | Projects each roster's remaining production (remaining plate appearances, rest-of-start innings, reliever appearance rates, and start-cap constraints) and turns the projected score difference into P(win) |

**Techniques:** web scraping, entity resolution across data sources, GAM and GLM modeling, multinomial classification, calibration checks on held-out data, distribution modeling of remaining production, and validation against ground truth at every stage.

The full design notes, decisions, and validation write-up are in [`real_time_probability/README.md`](real_time_probability/README.md).

## 2. Weekly report

A function that produces the league's weekly recap graphics in one call: `make_weekly_summary(season, week)`. I also added it to the Shiny app as a **Weekly Summary** tab, with a week selector.

It outputs three `gt` tables, styled to match the app:
- **Scoreboard:** matchup results sorted by margin, with close games highlighted and an inline sparkline of each matchup's win probability.
- **Standings & odds:** the standings with a points breakdown (batting, SP, RP), plus playoff, last-place, and championship odds from the season simulations, and how much each changed since the previous week.
- **Top performers:** the week's best individual players.

Code: [`app/figures/weekly_summary.R`](app/figures/weekly_summary.R)

<img src="docs/img/weekly_report_week1.png" alt="Weekly report: scoreboard and standings and odds" width="600">

*Week 1 of 2026, with league team names and logos blurred.*

## 3. Player points over time (rolling averages)

An app tab, **Rolling Averages**, for following individual MLB batters and pitchers over the season. For any player, stat, date range, and window length, the chart shows:
- daily totals as bars,
- the player's rolling average or rolling total,
- the league-wide rolling average for the same stat and window, as a baseline.

There are options to show rolling averages or rolling totals and to restrict pitchers to starters only. Players are matched by MLBAM ID, so players who share a name don't get mixed up.

Code: `roll_avg_plot()` in [`app/helpers.R`](app/helpers.R). UI and server wiring are in [`app/ui.R`](app/ui.R) and [`app/server.R`](app/server.R). I wrote this feature; Luke committed it directly to the upstream `main` branch (commit [`2f5bba1`](https://github.com/lbenz730/fantasy_baseball/commit/2f5bba12854ba382206c4a75159ef9a584239342), "vinik rolling charts"), so the git history shows him as the author.

---

## Original repository documentation

*(The rest of this README is Luke's original documentation.)*

A repository of code for scraping data for my ESPN fantasy baseball league in order to aggregate advanced stats in an R Shiny App, fit win probability models, and make graphics.

### Data

* __update_data.R__: Data build
* __deploy.R__: Deploy Shiny app
* __daily_stats.R__: Script w/ functions to scrape daily player statlines
* __scrape_daily_stats.R__: Wrapper to execute scraping of daily player statlines for entire season(s)
* __trades.R__: Script to find trades and parse trades for tracking of player stats before and after trades
* __define_starts.R__: Outlines matchup boundaries and start caps for each matchup (to csv file) 
* __df_start.csv__: Outlines matchup boundaries and start caps for each matchup
* __stats/__: Folder of statistics for each available season with each of the following files:
    * __teams_YYYY.csv__: Information on teams, including name, logo, owner, record
    * __schedule_YYYY.csv__: Schedule and results for season
    * __trades_YYYY.csv__: Date of trade and team accepting the trade
    * __traded_players_YYYY.csv__: Players involved in the trades and direction of their movement in the trade
    * __sp_weekly_YYYY.csv__: Starting pitcher stats aggregated over each matchup
    * __rp_weekly_YYYY.csv__: Relief pitcher stats aggregated over each matchup
    * __batting_weekly_YYYY.csv__: Batting stats aggregated over each matchup
    * __daily_stats_YYYY.csv__: Daily level statistics
* __playoff_odds/__: Folder containing files on historical playoff odds from simulations
    * __historical_playoff_odds.R:__ Old script used to back compute old playoff odds for 2021
    * __historical_playoff_odds_YYYY.csv__

### App
* __server.R__: Server file for shiny app
* __ui.R__: UI file for shiny app
* __global.R__: Load constants/data for shiny app
* __helpers.R__: Helper functions

### Models

* __model_calibration.R__: Model Calibration
* __build_training_set.R__: Function to build historical training set for training win probability model
* __fit_model.R__: Trains XGBoost model 
* __recipe.rds__: Pre-processing recipe object 
* __log_reg.rds__: Logistic regression model object 
* __xgb_winprob__: XGBoost model object
