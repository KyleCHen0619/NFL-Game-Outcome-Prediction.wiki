# NFL Game Outcome Prediction

**CSE 2600 Final Project | University of Connecticut**

## 1. Introduction and Research Question

Football games are influenced by many factors, including offensive performance, turnovers, and penalties. The purpose of this project is to use data science methods to understand which team statistics are most related to winning NFL games.

Our main research questions are:

- Which team statistics are most strongly associated with winning NFL games?
- How well can machine learning models classify wins and losses?
- Does logistic regression or random forest perform better on the testing dataset?

## 2. Data Sources

The main data source for this project is NFLverse, which provides detailed NFL play-by-play data. We collected data from 11 NFL seasons, covering 2015 to 2025.

The original combined dataset contains:

| Dataset Information | Value |
| --- | ---: |
| Seasons | 2015-2025 |
| Play-by-play records | 532,376 |
| Original columns | 372 |
| Total games | 3,028 |
| Team-game records | 6,056 |

We also used Pro Football Reference as a secondary source to validate selected game statistics.

## 3. Data Cleaning and Processing

The original dataset contains individual plays rather than complete team-game statistics. Therefore, we processed the data before training the models.

The main processing steps were:

1. Load and combine the CSV files from all 11 seasons.
2. Identify the winner of each game using the final scores.
3. Remove plays without an identified offensive team.
4. Handle missing values in relevant statistical columns.
5. Group the data by game and team.
6. Calculate the five features used in the models.
7. Create a binary target variable representing wins and losses.
8. Remove the 10 tied games.

The final modeling dataset contains 6,036 team-game records from 3,018 games, including 3,018 wins and 3,018 losses.

### Selected Features

| Feature | Description |
| --- | --- |
| Passing yards | Total gross passing yards gained by a team |
| Rushing yards | Total rushing yards gained by a team |
| Turnovers | Total interceptions and lost fumbles |
| Third-down conversion rate | Successful third downs divided by total third-down attempts |
| Penalty yards | Total penalty yards charged to a team |

The target variable is `win`, where 1 represents a win and 0 represents a loss.

## 4. Model Methodology

### Training and Testing Split

Instead of randomly splitting the dataset, we divided the data by season. Earlier seasons were used for training, while later seasons were used for testing.

| Dataset | Seasons | Team-game records |
| --- | --- | ---: |
| Training | 2015-2022 | 4,328 |
| Testing | 2023-2025 | 1,708 |

This allows us to evaluate the models using games from later seasons that were not included in the training dataset.

### Logistic Regression

Logistic regression is a classification model that estimates the probability of a team winning a game.

We used StandardScaler to standardize the features before training the model. Logistic regression also allows us to examine the coefficients and understand whether each feature has a positive or negative relationship with winning.

### Random Forest

Random forest combines multiple decision trees to make classification decisions.

We used 200 decision trees and set the random state to 42 for reproducibility. Random forest can capture nonlinear relationships between team statistics and game outcomes.

## 5. Model Performance and Results

We evaluated both models using accuracy, precision, recall, F1-score, confusion matrices, and ROC-AUC scores.

### Model Comparison

| Evaluation Metric | Logistic Regression | Random Forest |
| --- | ---: | ---: |
| Accuracy | 72.37% | 70.37% |
| Precision (Win) | 0.71 | 0.70 |
| Recall (Win) | 0.75 | 0.72 |
| F1-score (Win) | 0.73 | 0.71 |
| ROC-AUC | 0.805 | 0.779 |

Logistic regression performed slightly better than random forest in both accuracy and ROC-AUC.

Both models performed better than random guessing. The results suggest that the five selected features provide useful information for classifying NFL game outcomes.

### ROC Curve Analysis

The ROC curve compares the true positive rate and false positive rate at different classification thresholds.

Logistic regression achieved a ROC-AUC of approximately 0.805, while random forest achieved approximately 0.779. This shows that logistic regression was better at distinguishing winning teams from losing teams in our testing dataset.

## 6. Feature Importance

### Logistic Regression Coefficients

| Feature | Coefficient |
| --- | ---: |
| Rushing yards | 0.804 |
| Third-down conversion rate | 0.436 |
| Passing yards | 0.253 |
| Penalty yards | -0.087 |
| Turnovers | -0.865 |

Rushing yards had the strongest positive coefficient, while turnovers had the strongest negative coefficient.

This suggests that teams with better rushing performance and fewer turnovers are more likely to win, when the other selected features are held constant.

### Random Forest Feature Importance

| Feature | Importance |
| --- | ---: |
| Rushing yards | 0.280 |
| Passing yards | 0.209 |
| Third-down conversion rate | 0.192 |
| Penalty yards | 0.182 |
| Turnovers | 0.137 |

Random forest also identified rushing yards as the most important feature.

Unlike logistic regression coefficients, random forest feature importance measures the relative contribution of each feature without showing whether the relationship is positive or negative.

## 7. Data Validation

### Internal Validation

Several checks were performed to make sure the processed dataset was suitable for model training and evaluation.

| Validation Check | Number of Issues |
| --- | ---: |
| Duplicate team-game records | 0 |
| Games without exactly two teams | 0 |
| Games without exactly one winner in the modeling dataset | 0 |
| Overlapping training and testing games | 0 |
| Missing feature values | 0 |

All of these validation checks returned zero issues.

### External Validation

We compared three games from the 2015 NFL season with records from Pro Football Reference.

| Game | Winner | Turnovers |
| --- | --- | --- |
| Baltimore vs. Denver | Denver | BAL: 2, DEN: 1 |
| Carolina vs. Jacksonville | Carolina | CAR: 1, JAX: 3 |
| Cincinnati vs. Oakland | Cincinnati | CIN: 0, OAK: 2 |

The game winners and turnover totals matched our processed dataset for all three games.

We also checked passing yards for Baltimore and Denver. Our dataset uses gross passing yards rather than net passing yards.

These checks provide additional support for the accuracy of our processed data, although they do not verify every statistic in the full dataset.

## 8. Limitations and Future Improvements

There are several limitations in this project:

- The models use statistics collected during completed games, so they cannot predict winners before games begin.
- Only five team statistics are included in the models.
- Defensive performance and opponent strength are not directly included.
- The relationships identified by the models do not necessarily represent causal relationships.
- External validation was limited to a small sample of games.

Future improvements could include defensive statistics, historical team performance, opponent strength, and other information available before games begin.

Additional machine learning models and parameter tuning could also be explored.

## 9. Conclusion

This project used NFL play-by-play data from 2015 to 2025 to analyze the relationship between team statistics and game outcomes.

Logistic regression performed slightly better than random forest, achieving an accuracy of 72.37% and a ROC-AUC of 0.805.

The results suggest that rushing performance and avoiding turnovers are important factors associated with winning NFL games.

Overall, this project demonstrates how data cleaning, feature engineering, machine learning, and data validation can be applied to sports analytics.

## 10. References

- [NFLverse Data](https://github.com/nflverse/nflverse-data)
- [Pro Football Reference](https://www.pro-football-reference.com/)
- [2015 NFL Game Results](https://www.pro-football-reference.com/years/2015/games.htm)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Project Jupyter Notebook](https://github.com/KyleCHen0619/NFL-Game-Outcome-Prediction/blob/main/NFL_Final_Project.ipynb)
