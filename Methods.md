# Methods

[← Data](Data) · [Results →](Results)

## The Task

**Binary classification.** Given one team's five statistics from a game, predict whether that team won (1) or lost (0).

## Train/Test Split: By Season, Not at Random

| Set | Seasons | Team-games | Wins / losses |
|---|---|---:|---|
| Training | 2015–2022 | 4,328 | 2,164 / 2,164 |
| Testing | 2023–2025 | 1,708 | 854 / 854 |

We split by season instead of shuffling rows randomly for two reasons:

1. **It is a tougher, more honest test.** The models learn from older seasons and are judged on newer ones, as they would be if used in practice. The NFL changes over time (rule changes, more passing), so a model that still works on 2023–2025 has learned something durable.
2. **No game is split across the two sets.** Both rows from a game (one per team) always land in the same set, so the model never trains on one side of a game and is tested on the other.

## Model 1: Logistic Regression

**How it works.** The model gives each feature a weight (a *coefficient*), multiplies each statistic by its weight, and adds them up:

> score = b₀ + b₁·passing + b₂·rushing + b₃·turnovers + b₄·third-down rate + b₅·penalties

The score is then converted to a win probability between 0 and 1 by the logistic (S-shaped) function. If the probability is above 0.5, the model predicts a win.

**Settings.** scikit-learn `LogisticRegression(max_iter=1000)` inside a pipeline with `StandardScaler`.

**Why standardize first?** The features use very different units: rushing yards run into the hundreds, while third-down rate is between 0 and 1. `StandardScaler` rescales each feature to mean 0 and standard deviation 1 (using the training data only). After that, every coefficient means the same thing: *the change in the log-odds of winning for a one-standard-deviation increase in that feature, holding the others fixed.* This is what makes the coefficients comparable with each other.

**Why it is a reasonable candidate for this problem:**
- Each of our hypotheses is directional ("more turnovers → fewer wins"). A coefficient answers exactly that, giving both direction (sign) and strength (size).
- It has few parameters (six numbers), so it is unlikely to overfit 4,328 training rows.
- It is the standard baseline for binary classification, so it gives a fair reference point for the more complex model.

**Limitation.** It assumes each feature pushes the log-odds in one steady direction. It cannot learn on its own patterns like "rushing yards only matter when turnovers are low."

## Model 2: Random Forest

**How it works.** A decision tree is a flowchart of yes/no questions, for example: *"Turnovers ≥ 2? → Rushing yards < 95? → predict loss."* A random forest trains **200** such trees, each on a random resample of the training rows and considering a random subset of features at each split. Each tree votes, and the forest predicts the majority.

**Settings.** scikit-learn `RandomForestClassifier(n_estimators=200, random_state=42)`. All other settings are left at their defaults, so trees grow until every training row is classified correctly (no depth limit). `random_state=42` only makes the result repeatable.

**Why it is a reasonable candidate for this problem:**
- It can capture **interactions and thresholds** that logistic regression can't, for example if one turnover barely matters but three are nearly fatal, or if rushing only helps when the team is also converting third downs.
- It needs no scaling and makes no assumption about the shape of each relationship.
- It reports **feature importance**: how much each feature reduced classification error across all splits in all trees. That gives a second, model-independent ranking of the features.

**Limitation.** Importance shows *how much* a feature is used, not *which direction* it pushes. Unlimited-depth trees can also memorize the training data (this happened; see [Results](Results#overfitting)).

## Evaluation Metrics

| Metric | What it tells us |
|---|---|
| **Accuracy** | Share of test team-games classified correctly. A fair metric here because the classes are exactly 50/50, so the baseline is 50%. |
| **Precision (win)** | When the model predicts "win," how often it is right |
| **Recall (win)** | Of the actual wins, how many the model catches |
| **Confusion matrix** | Counts of correct and incorrect predictions in each direction |
| **ROC-AUC** | Ranking quality across every probability cutoff, not just 0.5. Equals the chance that a randomly chosen winner gets a higher predicted win probability than a randomly chosen loser. 0.5 = random, 1.0 = perfect. |
| **Training vs. testing accuracy** | A large gap means the model memorized the training data (overfitting) |

Code: the *Model Training*, *Model Evaluation* and *ROC Curve Comparison* sections of [`NFL_Final_Project.ipynb`](https://github.com/KyleCHen0619/NFL-Game-Outcome-Prediction/blob/main/NFL_Final_Project.ipynb).

[← Data](Data) · [Results →](Results)
