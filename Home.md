# NFL Game Outcome Prediction

**CSE 2600: Introduction to Data Science and Engineering · Final Project · University of Connecticut**

**Team:** Ohifeme Unuigboje & Kyle Chen Chen

## Table of Contents

1. [Introduction](Home) (this page)
2. [Data](Data): sources, features, pre-processing, and why the data is trustworthy
3. [Methods](Methods): the two models and why each was chosen
4. [Results](Results): metrics, figures, and which model is preferable
5. [Discussion](Discussion): what went well, what to improve, and future questions

Code: [`NFL_Final_Project.ipynb`](https://github.com/KyleCHen0619/NFL-Game-Outcome-Prediction/blob/main/NFL_Final_Project.ipynb) (full analysis) · [`make_figures.py`](https://github.com/KyleCHen0619/NFL-Game-Outcome-Prediction/blob/main/make_figures.py) (rebuilds every figure on this wiki)

---

## Problem Statement

Football coverage is full of claims about what wins games: *"you have to establish the run,"* *"turnovers decide games,"* *"win on third down."* These ideas shape how coaches call plays and how analysts explain results, but they are usually argued from memorable examples rather than from data.

This project tests those claims using 11 NFL seasons (2015–2025). For every team in every game, we measure five statistics and ask how well they separate winners from losers.

### Research Questions

1. Which of five team statistics (passing yards, rushing yards, turnovers, third-down conversion rate and penalty yards) are most strongly associated with winning?
2. How accurately can those statistics classify a team's result as a win or a loss?
3. Does a simple, interpretable model (logistic regression) or a flexible one (random forest) do better on seasons it has never seen?

### Why This Is Interesting

- **For analysts and coaches,** it puts numbers on popular claims. It tells us not just whether turnovers hurt, but how much compared with, say, 50 extra rushing yards.
- **For a data scientist,** it is a clean test case: the classes are perfectly balanced (every game has one winner and one loser), the data is public and large, and two very different models can be compared on the same features.
- **It also shows a common trap:** a statistic can be strongly associated with winning partly *because* of winning. Rushing yards turn out to be a good example (see [Discussion](Discussion)).

## Summary of Findings

| | Logistic regression | Random forest |
|---|---:|---:|
| Test accuracy (2023–2025) | **72.4%** | 70.4% |
| Test ROC-AUC | **0.805** | 0.779 |
| Training accuracy (2015–2022) | 71.8% | 100.0% |

- Both models beat the 50% coin-flip baseline by about 20 percentage points.
- **Logistic regression is the preferred model.** It is slightly more accurate, it does not overfit, and its coefficients show the direction of each effect.
- **Turnovers** have the largest negative effect: one extra turnover (≈1 standard deviation) cuts a team's odds of winning by more than half.
- **Rushing yards** have the largest positive effect, but part of that comes from winning teams running the ball late to use up the clock.

Details are on the [Results](Results) and [Discussion](Discussion) pages.
