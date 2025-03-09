Default features are [here](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/discussion/401382).

I'd like to try these features to improve accuracy.
- ELO rating
  - I added elo rating to data, and training score is better, but evaluation score is worse. I guess that elo rating is based on conference results mainly. Therefore, when we evaluate tournament result only, evaluation score is worse.
- Home court indicator(home->1, away-> -1, neutral->make home and away, calculate average)
- Conference labels
- Time-aware feature engineering
  - Derived rolling 2-week averages, medians, maxes, mins, and standard deviations of each Massey ranking
  - Derived rolling averages, medians, maxes, mins, and standard deviations for box score statistics, going back 6 months (effectively all season), 3 months, 1 month, and 2 weeks.
  - Win ratio in 2 weeks
- Points
  - Point Difference
  - Points For: The total points a team scores in games
  - Points Against: The total points a team concedes (opponent's points)
- Strength of Schedule
<img width="600" alt="image" src="https://github.com/user-attachments/assets/ac902032-6375-46ac-96b5-f14020023f83" />

- Quadrant 1 wins  
<img width="600" alt="image" src="https://github.com/user-attachments/assets/2a72a446-2a8d-49d0-8c68-8300e346f55e" />

- External rankings (Sagarin, Pomeroy, Moore, 538 ratings)
- Is extracting train data by year meaninguful? For example, we use only 2020~2024 season data for training to predict 2025 result.

- SeedBenchmarkStage1.csv