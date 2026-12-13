# 05 · Additional Insights — explained for a 12-year-old

**Notebook:** `05_Additional_Insights.ipynb`  ·  **Job:** after building the model, ask *"where does it go wrong, and can we trust it?"*

Nothing here changes the submission. It's like a doctor reading the test results *after* the treatment, so we know how much to trust it.

## Question 1: Where does the model fail?

We split the 3,177 validation purchases into groups and looked at the error rate in each.

| Group | Result |
|---|---|
| Bought again within 15 days | Easy: AUC 0.87, 18% errors |
| 60+ earlier purchases | Easy: AUC 0.84, 5% errors |
| Long waits (90+ days since last) | Hard: AUC 0.64, falling to 0.53 beyond a year |
| Few earlier purchases (≤ 25) | Hard: 35–38% errors |
| Biggest orders | Harder than small ones (AUC 0.74 vs 0.86) |

**Story:** if someone buys every ~4 months, "will they come back within 90 days?" is nearly a coin flip, and our clues don't describe *timing* that well. Also, **22%** of customers (38 of 176 with 5+ rows) are wrong more than half the time, and they cause **29%** of all errors.

## Question 2: Can we trust the probabilities?

If the model says "70%", do 70 of 100 such customers really come back? **Yes, roughly.** In every score bin, the real rate is within about 0.03 of the predicted one (e.g. predicted 0.92, real 0.94).

- **Brier score** (lower is better): 0.178, versus 0.246 for always guessing the average.
- **But:** the real repeat rate moves from year to year (0.48 in 2022 → 0.60 in 2024) and the model stays near 0.53–0.55. It sorts customers well *within* a year but can't tell if the year will be good or bad. This is why fold 2 (mostly 2022) is the weakest.

## Question 3: Which clues drive the predictions?

Two tricks:
- **Permutation importance:** shuffle one column and see how much the score drops. Biggest drop = most important.
- **Ablation:** remove a whole *group* of clues (or keep only that group) and retrain.

Findings:
1. `purchase_count_365d` is **by far** the most important (drop 0.031, three times the next).
2. Alone, three groups reach ~0.77–0.78 AUC (versus 0.806 for everything): **timing of past purchases, recent activity, customer history**.
3. Calendar (month, weekday) alone reaches 0.60, so seasonality is real.
4. Geography from the address book alone: 0.58, so it adds little. This purchase's own amounts add almost nothing once history is known.
5. **No single group is essential.** Remove one and the others cover for it.

**Takeaway:** the model cares about **how often and how regularly** you buy, not who you are or where you live.

## Question 4: Does the test period look like the past?

We trained a model to tell train rows from test rows: AUC **0.988**, so they're very different. The giveaway clues grow with the calendar: customer tenure, the year they started, total prior spend.

- Median tenure in test: **2,662 days**, older than any customer in the training years.
- Longer history means a higher score, so test scores are higher: mean **0.626** on test vs 0.548 on validation.
- At threshold 0.38, **79%** of test rows are "repeat" vs 68% in validation.

The shift is real (loyal customers *are* loyal), not a bug. We checked the fixed "top 70%" rule instead, and it scored the same on the leaderboard.

## Question 5: What happens with a useless column?

We put `random_noise` back in as a clue and watched five models:

| Model | Reaction to noise |
|---|---|
| Unrestricted decision tree | **Fooled.** Ranks noise 3rd of 94, and AUC drops 0.009. |
| Random forest | Ranks it high on one measure (impurity), but the AUC doesn't change. That measure favours columns with many distinct values. |
| Depth-4 tree | Ignores it |
| L1 logistic regression | Weight ≈ 0 |
| Boosting | Not hurt (AUC changes by 0.001) |

**Lesson:** the strong models aren't strong because we chose columns well, but because they are **constrained** (shallow trees, minimum leaf size, column subsampling).

## In pictures (from the notebook)

![chart: 05 Additional Insights](images/05_Additional_Insights_cell4.png)

*Error rate in segments (by days since the last purchase and by number of earlier purchases). The model is worst for occasional buyers.*

![chart: 05 Additional Insights](images/05_Additional_Insights_cell6.png)

*Reliability curve: predicted chance against real repeat rate. Points close to the diagonal mean the probabilities can be trusted.*

![chart: 05 Additional Insights](images/05_Additional_Insights_cell8.png)

*Which clue matters most. `purchase_count_365d` is far ahead of the rest.*

## Final takeaways

1. Reliable when the history is **rich**, a coin flip for **occasional buyers**.
2. The probabilities are **honest**, so they can be used for ranking.
3. The signal is **frequency and regularity**. To improve, collect more about *regularity*, not more descriptions.
4. The test period is **shifted** and we can't fully validate that.
5. **Regularisation** matters more than column choice.

**Limits:** only 3,177 validation rows, so differences under ~0.01 AUC are noise.

## Words to know

| Word | Plain meaning |
|---|---|
| **Calibration** | Do predicted chances match reality? |
| **Brier score** | Average squared miss of the predicted chance (lower = better) |
| **Permutation importance** | Shuffle a column, see how much the score falls |
| **Ablation** | Remove a part and see what breaks |
| **Adversarial validation** | Train a model to tell train from test. If it can, they differ. |
| **Drift** | The data changing over time |
