# 04 · Modelling — explained for a 12-year-old

**Notebook:** `04_Modelling.ipynb`  ·  **Job:** build several predictors, compare them fairly, pick one and make the final answers.

## The idea

A *model* is a recipe for turning clues into a guess. We tried **8 different families** and ran a fair contest between them, on **3 feature sets** and **3 time folds**. That's 684 trials.

## The contestants

| Model | Kid explanation |
|---|---|
| **Decision tree** | A game of 20 questions: "recent purchase? yes → big spender? …" |
| **Logistic regression** | Adds up clues with weights and squashes the total into a 0–1 chance |
| **Random forest** | Many different trees voting |
| **Bagging** | Many trees trained on shuffled copies of the data, then averaged |
| **kNN** | "Find the 5 most similar past purchases and copy their answer" |
| **Naive Bayes** | Assumes every clue is independent, and they are *not* here |
| **Voting** | A committee of logistic + forest + kNN |
| **Gradient boosting** | Trees built one after another, each fixing the last one's mistakes |

Gradient boosting wasn't covered in class, so the notebook labels it a benchmark. It's still plain scikit-learn.

## First: the "do nothing" robot
A robot that always says "repeat" gets **F1 = 0.72** but **AUC = 0.5** and balanced accuracy = 0.5. That's why **AUC is our main score** and F1 is only read next to this robot.

## The results (average AUC over 3 time folds)

| Group | Models | AUC |
|---|---|---|
| **Top (tied)** | Boosting 0.805, forest 0.803, voting 0.800, logistic 0.798, bagging 0.797 | ~0.80 |
| Lower | Decision tree 0.78, kNN 0.77, naive Bayes 0.74 | 0.74–0.78 |

"Tied" because the gaps (~0.01) are smaller than how much a model moves from fold to fold (~0.02). The chart's error bars show exactly that overlap.

- **Full vs Majority features:** nearly the same. Dropping clues costs almost nothing.
- **Unanimous:** clearly worse (boosting 0.787).
- **Overfitting example:** an unlimited decision tree scores **1.00 on training** but only **0.61 on validation**. It *memorised* instead of *learning*, like memorising the answer sheet.

## Choosing the winner
Validation couldn't separate the top group, so the tie was settled with the leaderboard: tuned **gradient boosting** won. The simplest tied model, a logistic regression, was submitted too and scored clearly lower (0.782 vs 0.805), so it was **rejected**. This is disclosed as weak evidence from a single score.

**Honest score:** pick using only folds 1–2, then score on fold 3 → about **0.81**. (Scores that picked the winner are always a bit optimistic.)

## The final model: bagged boosting
- Each split sees a random 30% of the columns.
- **10 copies** with different random seeds are averaged. Mean AUC **0.806**, a tiny, low-risk gain.

## The threshold: where do we say "yes"?
The model outputs a chance (0–1). We pick a cut-off. We chose **0.38**, the value that maximises F1 on validation, because the leaderboard appears to use F1.

| Cut-off | Effect |
|---|---|
| 0.38 | Finds **85%** of real repeaters, but only **53%** of non-repeaters (many false alarms) |
| ~0.56 | Balances the two groups better (best balanced accuracy) |

It's a trade-off: **catch more repeaters ↔ more wrong alarms.**

## Things we tried that did **not** make it in

| Idea | Outcome |
|---|---|
| Mixing different model families | +0.002 AUC at best, which is noise. Strong models are 93–97% alike, so averaging them adds little. |
| Adding naive Bayes to the mix | Made things **worse** (0.797) |
| Stacking | Better on one fold, worse on another |
| Top-70%-positive rule | Same leaderboard score (0.80476) |
| ExtraTrees blend | Lower leaderboard score |

## Final output
The bag is refitted on **all** training data and applied unchanged to `test.csv`. The file `ML_Group_39_VersionNN.csv` has `ID` and 0/1 labels. About **79%** of test rows are marked "repeat".

## In pictures (from the notebook)

![chart: 04 Modelling](images/04_Modelling_cell16.png)

*Best score for each model family on each feature set. The bars are the Mean validation AUC, the black lines the fold-to-fold spread. The top models overlap, which is why we call it a tie.*

![chart: 04 Modelling](images/04_Modelling_cell27.png)

*Left: at threshold 0.38 the model catches 85% of repeaters but also raises false alarms on 47% of non-repeaters. Right: the three folds give similar curves well above the dashed "coin flip" line.*

![chart: 04 Modelling](images/04_Modelling_cell35.png)

*Mixing different models. The gains are tiny, so the simple bagged boosting stays.*

## Most important findings

1. Five model types **tie** at ~0.80 AUC.
2. **Boosting + 10-seed bagging** is submitted; honest AUC ≈ **0.81**.
3. Unrestricted trees **memorise** (1.00 → 0.61).
4. Threshold 0.38 trades **precision for recall**.
5. Fancier ensembles did not beat the simple bag.

## Words to know

| Word | Plain meaning |
|---|---|
| **ROC AUC** | Chance that a random "returner" ranks above a random "non-returner" |
| **Balanced accuracy** | Accuracy averaged over both groups |
| **Overfitting** | Memorising training data, so it fails on new data |
| **Hyperparameters / tuning** | Settings of a model, searched for the best combination |
| **Ensemble** | Combining many models |
| **Threshold** | Score above which we answer "yes" |
