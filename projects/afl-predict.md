[← Edward Hwang · Selected work](https://github.com/EdwardH-jedi#selected-work)

# AFL Predict

I build models that estimate each team's chance of winning an Australian Football League match. My main question is how much trust to put in those probabilities.

<img src="../assets/overview/afl-predict.svg" width="520" alt="A red Australian football arcs over a floodlit oval at sunset">

## Testing one season at a time

I train on past matches, predict a later set of fixtures, then move the cutoff forward. A test rejects a split if the last training match falls on or after the first test match.

Here’s a simplified example of an expanding training window.

| Round of testing | Train on | Forecast |
| --- | --- | --- |
| 1 | Seasons A and B | Season C |
| 2 | Seasons A, B and C | Season D |

Season C moves into the training data only after I’ve scored the forecasts for that season.

## What a 70% forecast means

Imagine 100 games where a model gives the home team about a 70% chance of winning. If the model is well calibrated, the home team should win roughly 70 of them. If it wins only 55, I’d check whether the model consistently overestimates the home advantage.

I compare models such as XGBoost with a simpler Elo forecast on the same fixtures. I use the Brier score to measure the size of probability errors and log loss to catch costly, high-confidence mistakes.

**Python · pandas · XGBoost · FastAPI** · Private source
