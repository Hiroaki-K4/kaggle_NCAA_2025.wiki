# [2nd](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/401578)
Code(R)
  - [Prep men's and women's data](https://www.kaggle.com/code/matthiask/01-prep-march-mania-2023-data-round-1)
  - [Feature engineering](https://www.kaggle.com/code/matthiask/02-march-mania-2023-feature-engineering)
  - [Modeling](https://www.kaggle.com/code/matthiask/03-march-mania-2023-modeling)
  - [Smoothing predictions](https://www.kaggle.com/code/matthiask/04-march-mania-2023-smooth-predictions)
  - [Model evaluation technique](https://www.kaggle.com/code/matthiask/05-march-mania-2023-submission-evaluation)

## Data
Author used only non-conference data. The model originally overestimated teams like South Dakota State because they dominated in a weak conference (Summit Conference).

## Primary features
- Each team's in-conference point differential to control for how good the team is within their conference
- Home court indicator(home->1, away-> -1, neutral->make home and away, calculate average)
- The season (as a factor), as many conferences have gone up and down over the years
- Conference labels (and interaction between season and conference).
- Time-aware feature engineering
  - Derived rolling 2-week averages, medians, maxes, mins, and standard deviations of each Massey ranking (for men)
  - Derived rolling averages, medians, maxes, mins, and standard deviations for box score statistics, going back 6 months (effectively all season), 3 months, 1 month, and 2 weeks.

## Model
- Point differential model(Men&Woman)
- Home win model(Men&Woman)

He used regression model([Generalized additive model](https://en.wikipedia.org/wiki/Generalized_additive_model#:~:text=In%20statistics%2C%20a%20generalized%20additive,inference%20about%20these%20smooth%20functions.)
) to predict home win probability on the predicted home point differentials.

<br></br>

# [4th](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/401588)
Code(Python)
- https://github.com/NickHilton/March-Madness

Author calculated ELO ratings and used some features for adjusting ratings. Parameters of ELO ratings are as follows.
- k: How fast the ELO ratings update
- seed: The seed difference to adjust
- link: The response function to turn a rating diff into a probability
- fgp: Field Goal Percentage difference
- fgp3: Field Goal 3pt Percentage difference
- reb: Rebounding Average difference

## Example

<img width="600" alt="image" src="https://github.com/user-attachments/assets/dfcce38a-74a6-42cc-97db-9a6d20f5a248" />

## Conversion from ELO ratings to probability
He used normal distribution for men, and he used logistic Function for women.

<br></br>

# [6th](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/400709)
Code(R)
- https://www.kaggle.com/code/djscott1909/march-madness-2023-ds

## Main statistics
- ELO rating
- Win percentage
- Points for and against
  - Points For: The total points a team scores in games
  - Points Against: The total points a team concedes (opponent's points)
- Strength of Schedule
<img width="600" alt="image" src="https://github.com/user-attachments/assets/ac902032-6375-46ac-96b5-f14020023f83" />

- Quadrant 1 wins  
<img width="600" alt="image" src="https://github.com/user-attachments/assets/2a72a446-2a8d-49d0-8c68-8300e346f55e" />

## Stepwise regression
Author used stepwise regression model for prediction. Stepwise regression can automatically select the most important variables for the model. This can save time and effort for the data scientist or analyst, who does not have to manually select the variables for the model.

<br></br>

# [8th](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/400834)
Code(Python)
- https://www.kaggle.com/code/pwh70411/8th-place-solution

## Model
Author used an an ensemble of 4 models(LGBM, Logistic Regression, CatBoost, XGBoost).

## Features
He used following features.  
['T1_FGMmean','T1_FGAmean','T1_FGM3mean','T1_FGA3mean','T1_ORmean','T1_Astmean','T1_TOmean','T1_Stlmean','T1_PFmean','T1_opponent_FGMmean','T1_opponent_FGAmean','T1_opponent_FGM3mean','T1_opponent_FGA3mean','T1_opponent_ORmean','T1_opponent_Astmean','T1_opponent_TOmean','T1_opponent_Stlmean','T1_opponent_Blkmean','T1_PointDiffmean','T2_FGMmean','T2_FGAmean','T2_FGM3mean','T2_FGA3mean','T2_ORmean','T2_Astmean','T2_TOmean','T2_Stlmean','T2_PFmean','T2_opponent_FGMmean','T2_opponent_FGAmean','T2_opponent_FGM3mean','T2_opponent_FGA3mean','T2_opponent_ORmean','T2_opponent_Astmean','T2_opponent_TOmean','T2_opponent_Stlmean','T2_opponent_Blkmean','T2_PointDiffmean','T1_POSmean','T1_opponent_POSmean','T1_PPPmean','T1_opponent_PPPmean','T1_PPPMarg','T2_POSmean','T2_opponent_POSmean','T2_PPPmean','T2_opponent_PPPmean','T2_PPPMarg','T1_seed','T2_seed','T1_win_ratio_14d','T2_win_ratio_14d','Seed_diff','T1_quality','T2_quality']

<br></br>

# [9th](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/400151)
Code
- None

## Women
### Model
Logistic regression

### Feature used
Aggregates (Min/Max/Mean/Median) of key metrics like Point Difference and Total Points.

## Men
### Model
XGBoost

### Feature used
- External rankings (Sagarin, Pomeroy, Moore, 538 ratings).
- Ranking changes throughout the season.
- Win rates & point differentials (home/away).
- Aggregated team box scores.

## Post-processing techniques
- Different forms of scaling (didn’t work).
- Added a "Risk Appetite" feature based on:
  - Head-to-head matchups
  - Seed differences (higher-ranked teams vs. lower-ranked teams)
- Ensembling with a Logistic Regression model (worked the best):
  - This helped generate better-balanced predictions, neither too extreme nor too conservative.