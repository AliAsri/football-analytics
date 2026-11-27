# Football analytics — web scraping, KPIs, visualisation and match prediction

Three Python sports-analytics case studies built with public match data (FBref, Understat).
Raw scraped data is not redistributed: each notebook re-collects it.

## 1. Premier League — 10 seasons, rolling form features and backtest (`premier-league-prediction/`)

- Scraped and cleaned **3,800 matches** (2015–16 to 2024–25) with Selenium and BeautifulSoup.
- Built home/away rolling features over the last 5 matches (points, goals, xG), shifted to avoid leakage, plus an ELO variant.
- Teams and players dashboard in Power BI (2 pages).
- **Temporal backtest**: XGBoost trained on earlier seasons, tested on the 380 matches of 2024–25.

| Metric (380 test matches) | Value |
|---|---|
| Accuracy | 53.2 % |
| Naive baseline (always home win) | 40.8 % |
| Macro F1 | 0.43 |
| Draw recall | 0.04 — draws remain the hard class |

## 2. Arsenal 4–1 Tottenham, 23 November 2025 (`arsenal-tottenham-match-report/`)

Match report from collected FBref/Understat statistics: shot map of the 20 shots with mplsoccer, stats dashboard and
timeline. Arsenal dominated with 17 shots to 3 and 1.9 xG to 0.1.

## 3. Liverpool 2025–26 defensive analysis (`liverpool-performance/`)

Exploratory analysis of goals vs xG, xG against, possession and individual defensive errors on the first 14 matches
played and 22 players. Possession and xGA show a weak correlation (0.19): descriptive, not causal.

![Liverpool performance trend](liverpool-performance/liverpool_performance_trend.png)

## Stack

Python · pandas · NumPy · Selenium · BeautifulSoup · soccerdata · scikit-learn · XGBoost · Matplotlib · Seaborn · mplsoccer · Power BI

## Author

Mohamed-Ali ASRI — [LinkedIn](https://linkedin.com/in/mohamed-ali-asri)
