# Results

[← Methods](Methods) · [Discussion →](Discussion)

All results are on the **test seasons, 2023–2025 (1,708 team-games)**, which neither model saw during training.

## Model Performance

| Metric | Logistic regression | Random forest |
|---|---:|---:|
| Accuracy | **72.4%** | 70.4% |
| Precision (win) | **0.71** | 0.70 |
| Recall (win) | **0.75** | 0.72 |
| F1-score (win) | **0.73** | 0.71 |
| ROC-AUC | **0.805** | 0.779 |
| Training accuracy | 71.8% | 100.0% |

Both models clearly beat the 50% baseline: five offensive statistics are enough to classify roughly 7 out of 10 team results correctly. Logistic regression is ahead on every test metric.

### ROC curves

![ROC curves for both models](https://raw.githubusercontent.com/KyleCHen0619/NFL-Game-Outcome-Prediction/main/images/roc_curve.png)

Each point on a curve is one probability cutoff. The further a curve bows toward the top-left, the better the model ranks winners above losers. The logistic regression curve (blue) sits above the random forest curve (orange) across nearly the whole range, so its advantage doesn't depend on the 0.5 cutoff. Both sit far above the dashed random-guessing line.

### Where logistic regression goes wrong

![Confusion matrix for logistic regression](https://raw.githubusercontent.com/KyleCHen0619/NFL-Game-Outcome-Prediction/main/images/confusion_matrix_lr.png)

Of 1,708 test predictions, 1,236 were correct. The errors are fairly even in both directions: 260 losses were called wins and 212 wins were called losses. So the model has no strong bias toward either answer. The random forest's matrix (from the notebook) is 588 / 266 / 240 / 614 in the same layout.

Each team is classified independently, so the model can predict that both teams in a game won (or both lost). The 472 errors are therefore team-level predictions, not whole games.

## Overfitting

![Training vs. testing accuracy for both models](https://raw.githubusercontent.com/KyleCHen0619/NFL-Game-Outcome-Prediction/main/images/train_vs_test_accuracy.png)

- **Random forest: 100% on training data, 70.4% on test data.** Its trees grow until every training row is classified correctly, so it memorized details of the 2015–2022 games that don't carry over to new seasons.
- **Logistic regression: 71.8% on training, 72.4% on test.** Nearly identical, which means it learned general patterns rather than memorizing.

## Feature Effects

### Logistic regression coefficients

![Logistic regression coefficients](https://raw.githubusercontent.com/KyleCHen0619/NFL-Game-Outcome-Prediction/main/images/lr_coefficients.png)

Because the features were standardized, each coefficient is the effect of a **one-standard-deviation** increase. Converting to odds ratios (e^coefficient) gives a football-sized interpretation:

| Feature | Coefficient | 1 SD in real units | Effect on odds of winning |
|---|---:|---|---|
| Rushing yards | +0.80 | ≈ 51 yards | ×2.24 (more than doubles) |
| Third-down rate | +0.44 | ≈ 14 percentage points | ×1.55 |
| Passing yards | +0.25 | ≈ 75 yards | ×1.29 |
| Penalty yards | −0.09 | ≈ 27 yards | ×0.92 (small) |
| Turnovers | −0.86 | ≈ 1.2 turnovers | **×0.42 (cut by more than half)** |

*SDs come from the training data used to fit the scaler. Effects hold the other four features fixed.*

**Reading the table:** with everything else equal, a team that commits about one more turnover than usual has less than half the odds of winning. About 50 extra rushing yards roughly doubles the odds. Passing yards matter much less per yard than rushing yards, and penalty yards barely matter at all.

### Random forest feature importance

![Random forest feature importance](https://raw.githubusercontent.com/KyleCHen0619/NFL-Game-Outcome-Prediction/main/images/rf_importance.png)

The random forest also ranks **rushing yards first** (0.280). It ranks **turnovers last** (0.137), even though logistic regression finds turnovers have the largest effect. The two rankings measure different things:

- Importance counts how much a feature is *used* to split the data across 200 trees. Turnovers take only a handful of values (0–8, and 4 or fewer in 98.6% of team-games), so there are few possible split points. Yardage features take hundreds of values, which gives the trees many more ways to use them. Impurity-based importance is known to favor features with many distinct values.
- The coefficient measures the *size* of the effect directly, regardless of how many values a feature takes.

Both models agree that **rushing yards and turnovers are the two strongest signals.** They disagree only on how to rank turnovers, for the reason above.

## Which Model Is Preferable?

**Logistic regression**, for four reasons:

1. **It is more accurate, and the gap holds up statistically.** On the test set, logistic regression was right on 126 team-games that the random forest got wrong, against 92 the other way. An exact McNemar test gives p ≈ 0.025, and a bootstrap over games puts the accuracy difference between +0.3 and +3.7 percentage points (95% interval). The edge is small but unlikely to be luck.
2. **It generalizes; the random forest memorized.** Its training and test accuracies match, while the random forest dropped from 100% to 70%.
3. **It is interpretable.** It gives the direction and size of every effect (the odds-ratio table above), which is what our research question asks for. Random forest importance gives neither direction nor units.
4. **The extra flexibility didn't help.** The random forest can model interactions and thresholds, but it did not find patterns that improved test performance. This suggests the relationship between these five statistics and winning is close to "each one pushes the odds in one steady direction," which is exactly what logistic regression assumes.

A caveat on point 4: the random forest was not tuned. A depth limit or larger minimum leaf size would likely reduce its overfitting and might close the gap (see [Discussion](Discussion)).

Code: [`NFL_Final_Project.ipynb`](https://github.com/KyleCHen0619/NFL-Game-Outcome-Prediction/blob/main/NFL_Final_Project.ipynb) (metrics, ROC, coefficients, importance) · [`make_figures.py`](https://github.com/KyleCHen0619/NFL-Game-Outcome-Prediction/blob/main/make_figures.py) (figures on this page, training accuracy, odds ratios and the McNemar/bootstrap comparison)

[← Methods](Methods) · [Discussion →](Discussion)
