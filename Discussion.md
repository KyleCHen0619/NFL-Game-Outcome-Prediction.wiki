# Discussion

[← Results](Results) · [Home](Home)

## What the Results Mean

The data supports two of the popular claims and weakens two:

| Claim | Verdict |
|---|---|
| "Turnovers decide games" | **Supported.** Largest effect in the model: about one extra turnover cuts the odds of winning by more than half. |
| "Establish the run" | **Supported as an association, but likely overstated.** See the game-script effect below. |
| "Win on third down" | **Moderately supported.** A 14-point better conversion rate raises the odds by about 1.5×. |
| "Avoid penalties" | **Weak.** Winners and losers average nearly the same penalty yards (51 vs. 54), and the coefficient is close to zero. |

### The game-script effect: does running cause winning, or winning cause running?

Rushing yards have the biggest positive coefficient, but that does not mean running the ball more would make a team win. The direction likely runs both ways:

- **Teams with a lead run the ball to use up the clock.** Run plays keep the clock moving, so a team ahead in the fourth quarter piles up rushing attempts and yards *because* it is winning.
- **Teams that are behind pass to catch up.** This inflates passing yards for losing teams, which explains why passing yards barely separate winners (249 avg.) from losers (240 avg.) and get a small coefficient, even though the NFL is a passing league.

Our data can't separate these two directions, because the features are totals for the whole game. Turnovers are less affected by this problem: a team doesn't throw fewer interceptions because it is ahead to the same degree it runs more. So **avoiding turnovers is the most trustworthy takeaway** from this project.

## What Went Well

- **A realistic evaluation.** Training on 2015–2022 and testing on 2023–2025 showed the models still work on seasons they never saw, despite rule changes and a more pass-heavy league.
- **Clean, verified data.** All five internal checks found zero problems, and the spot check against Pro Football Reference matched on winners and turnovers.
- **Two complementary models.** Using both an interpretable and a flexible model let us confirm the main finding (rushing and turnovers matter most) in two different ways, and explain where they disagree.
- **Clear, balanced baseline.** Because every game has one winner and one loser, the 50% baseline is unambiguous, and both models beat it by about 20 points.

## What Could Be Improved, and How

| Weakness | Improvement |
|---|---|
| **The models explain, they don't predict.** Every feature comes from the game being classified, so the model can't be used before kickoff. | Replace in-game totals with information known in advance, such as each team's averages over its previous 4 games, Elo-style team ratings or betting lines. Then test true pre-game prediction. |
| **Each row sees only one team's offense.** The model never knows how the opponent played. | Use one row per game with *differences* between the teams (rushing yards difference, turnover margin). Turnover margin in particular is likely a stronger feature than turnovers alone. |
| **Game script inflates rushing yards.** | Compute features from the first half only, or remove plays when one team leads by more than 14 points late in the game, and see whether the rushing effect shrinks. |
| **The random forest overfit (100% train vs. 70.4% test).** | Tune `max_depth`, `min_samples_leaf` and `max_features` with cross-validation on the training seasons, then compare again. |
| **Small external validation (3 games).** | Compare a random sample of 50–100 games across all seasons with Pro Football Reference, using net passing yards so all statistics can be checked. |
| **Playoffs mixed with regular season.** 133 of 3,018 games are playoffs, where teams are stronger and more evenly matched. | Report results with and without playoff games to confirm they don't change the conclusions. |
| **Gross passing yards.** | Use net passing yards (minus sack yardage) or yards per attempt, which reflect passing efficiency better than volume. |

## Questions for Future Research

1. **Do the same statistics predict games *before* they are played?** Pre-game averages may rank differently than in-game totals. Turnovers in particular are often considered partly luck, so a team's past turnovers may predict its next game less well than its in-game turnovers explain the result.
2. **How much does defense add?** Adding sacks, opponent yards allowed and takeaways would show how much of winning our offense-only model misses.
3. **Has what wins games changed over time?** Fitting the model on each season separately would show whether the value of rushing or passing has shifted across 2015–2025.
4. **Do efficiency stats beat totals?** Yards per play, success rate or expected points added (EPA, available in NFLverse) may separate winners better than raw yardage, and may be less affected by game script.

## Conclusion

Using 532,376 plays from 11 NFL seasons, we built one row per team per game with five statistics and classified wins and losses on seasons the models had never seen. Logistic regression was the better model: 72.4% accuracy and 0.805 ROC-AUC, a small but statistically significant edge over random forest, with no overfitting and coefficients that can be read directly. Turnovers and rushing yards are the strongest signals. Turnovers are the more trustworthy of the two, because rushing totals partly reflect teams protecting a lead rather than building one.

[← Results](Results) · [Home](Home)
