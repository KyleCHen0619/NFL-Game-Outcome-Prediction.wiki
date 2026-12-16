# Data

[← Home](Home) · [Methods →](Methods)

## Sources

| Source | What we used it for |
|---|---|
| [NFLverse play-by-play data](https://github.com/nflverse/nflverse-data/releases/tag/pbp) | Main dataset: one row per play, 2015–2025 seasons (regular season and playoffs) |
| [nflfastR documentation](https://github.com/nflverse/nflfastR) | Description of how the play-by-play data is built and what each column means |

### Why this data is relevant

The question is about which team statistics go with winning, so we need the statistics *and* the result for every team in every game. Play-by-play data gives both: each play records the offensive team, yards gained, turnovers, third-down outcomes and penalties, and every row carries the running score, which tells us the final result.

### Why this data is believable

- - **Public and widely used.** NFLverse is an open-source project whose play-by-play data is produced by its [nflfastR package](https://github.com/nflverse/nflfastR), which [accesses play-by-play data from nfl.com](https://cran.r-project.org/package=nflfastR). It is a standard public source for NFL analytics work.
- **Checked against a second source.** For three 2015 games, the winners and turnover counts matched Pro Football Reference exactly (table below).
- **Realistic totals.** After processing, an average game has about 489 passing yards and 229 rushing yards for both teams combined, in line with typical NFL games.
- **Internal checks found no problems** (see [Validation](#validation) below).

## Raw Dataset

| Item | Value |
|---|---:|
| Seasons | 2015–2025 (11 seasons) |
| Plays (rows) | 532,376 |
| Columns | 372 |
| Games | 3,028 (2,895 regular season, 133 playoff) |

Play types in the raw data include passes (222,063), runs (156,788), plays cancelled by penalty (50,460), kickoffs, punts, field goals, extra points, kneel-downs and spikes.

## Pre-processing

Each play is one row, but our question is about **teams in games**, so the plays were rolled up into one row per team per game.

| Step | What we did | Why |
|---|---|---|
| 1 | Loaded and stacked the 11 season files | One combined table |
| 2 | Took each game's last play and compared `home_score` with `away_score` | Final score → winner. 10 games ended in ties. |
| 3 | Dropped plays with no offensive team (`posteam` empty) | Timeouts, end-of-quarter markers and similar rows don't belong to either offense |
| 4 | Filled blank `passing_yards`, `rushing_yards`, `interception` and `fumble_lost` with 0 | These columns are blank when the play type doesn't apply (for example, `passing_yards` on a run), so blank means 0 |
| 5 | Grouped by `game_id` and `posteam` and summed | One row per team per game: **6,056 rows** |
| 6 | Third-down rate = conversions ÷ (conversions + failures) | Turns counts into a rate that is comparable across games |
| 7 | Penalty yards summed by `penalty_team` | Charges each penalty to the team that committed it, including penalties on defense |
| 8 | Target `win` = 1 if the team equals the winner, else 0 | Binary label for classification |
| 9 | Removed the 10 tied games | A tie is neither a win nor a loss |

**Final modeling dataset: 6,036 team-games from 3,018 games, exactly 3,018 wins and 3,018 losses.** Because every game contributes one winner and one loser, the classes are balanced by design, so always guessing "win" would score exactly 50%.

Code: the *Data Cleaning and Processing* section of [`NFL_Final_Project.ipynb`](https://github.com/KyleCHen0619/NFL-Game-Outcome-Prediction/blob/main/NFL_Final_Project.ipynb).

## Features

| Feature | Definition | Mean | Std. dev. | Median |
|---|---|---:|---:|---:|
| Passing yards | Gross passing yards (sack yardage not subtracted) | 244.7 | 74.6 | 241 |
| Rushing yards | Total rushing yards | 114.5 | 50.9 | 108 |
| Turnovers | Interceptions thrown + fumbles lost | 1.32 | 1.20 | 1 |
| Third-down rate | Third-down conversions ÷ attempts | 0.390 | 0.141 | 0.385 |
| Penalty yards | Yards of penalties the team committed | 52.5 | 26.6 | 49 |

*Statistics are per team per game, over all 6,056 team-games.*

We chose these five because each matches a popular claim about winning (run the ball, protect the ball, convert third downs, avoid penalties) and each can be computed directly from play-by-play data. We deliberately left out points scored, because the team with more points is the winner by definition, so it would simply give away the answer.

### How winners and losers differ

![Box plots of each feature for wins vs. losses](https://raw.githubusercontent.com/KyleCHen0619/NFL-Game-Outcome-Prediction/main/images/wins_vs_losses_features.png)

| Feature | Average in wins | Average in losses | Difference |
|---|---:|---:|---:|
| Passing yards | 249.2 | 239.8 | +9.4 |
| Rushing yards | 132.2 | 96.6 | **+35.6** |
| Turnovers | 0.88 | 1.76 | **−0.88** |
| Third-down rate | 43.1% | 34.9% | +8.2 pts |
| Penalty yards | 51.2 | 53.6 | −2.4 |

Before any modeling, the raw data already points to the main result. Winners average about **36 more rushing yards** and **half as many turnovers** as losers. Passing yards and penalty yards barely differ.

## Validation

### Internal checks

| Check | Problems found |
|---|---:|
| Duplicate team-game rows | 0 |
| Games without exactly two teams | 0 |
| Games without exactly one winner (after removing ties) | 0 |
| Games appearing in both training and testing data | 0 |
| Missing feature values | 0 |

One team-game has −1 total rushing yards. This is a real value (runs for losses and kneel-downs can add up to a negative total), so it was kept.

### External check against Pro Football Reference

| Game (2015, Week 1) | Winner | Turnovers |
|---|---|---|
| Baltimore at Denver | Denver ✔ | BAL 2, DEN 1 ✔ |
| Carolina at Jacksonville | Carolina ✔ | CAR 1, JAX 3 ✔ |
| Cincinnati at Oakland | Cincinnati ✔ | CIN 0, OAK 2 ✔ |

Winners and turnovers matched for all three games. Passing yards were slightly higher than Pro Football Reference's because we use **gross** passing yards and Pro Football Reference reports **net** passing yards (after subtracting sack yardage). This spot check supports the processing logic but does not verify every game.

[← Home](Home) · [Methods →](Methods)
