# Features

| Team | Features |
| ---- | -------- |
| 1st  | `['T1_FGM', 'T1_FGA', 'T1_FGM3', 'T1_FGA3', 'T1_OR', 'T1_Ast','T1_TO', 'T1_Stl', 'T1_PF', 'T2_FGM', 'T2_FGA', 'T2_FGM3', 'T2_FGA3', 'T2_OR', 'T2_Ast', 'T2_TO', 'T2_Stl','T2_Blk','PointDiff']` `['T1_win_ratio_14d', 'T2_win_ratio_14d', 'T1_quality', 'T2_quality', 'Seed_diff', 'T1_seed', 'T2_seed']` |
| 3rd  | `['Score', 'FGM', 'FGA', 'FGM3', 'FGA3', 'OR', 'Ast', 'TO', 'Stl', 'PF', 'seed']` |
| 5th  | Win Ratio, Seed, PPP, Team, EFG, TOV, OREB, SET, TS, FTR, DREB, Season, 4F, Gender, ORTG, DRTG, Opponent Stats |
| 7th  | point difference, offense/defense efficiency, offense/defense pace, etc. (i.e. what is team A's impact on offense efficiency, score difference, etc. after controlling for opponent, home court, etc.?) |

# Models

| Team | Model |
| ---- | ----- |
| 1st  | `xgb.cv(folds = KFold(n_splits = 5, shuffle = True))` |
| 3rd  | `xgb.cv(repeat_cv=4, max_depth=3, folds=KFold, n_splits=5)` |
| 5th  | XGBoost |
| 7th  | XGBoost |

# Links to Notebooks
- 1st
  - [Discussion](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/399553)
  - [Notebook](https://www.kaggle.com/code/rustyb/paris-madness-2023)
- 3rd
  - [Discussion](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/401641)
  - [Notebook](https://www.kaggle.com/tihonby/march-madness-3th-place-solution/)
- 5th
  - [Discussion](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/401382)
  - [Notebook](https://www.kaggle.com/code/mbund1237/marchmadness/notebook)
- 7th
  - [Discussion](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/400116)
  - [Notebook](N/A)