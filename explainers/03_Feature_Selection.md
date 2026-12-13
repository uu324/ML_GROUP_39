# 03 · Feature Selection — explained for a 12-year-old

**Notebook:** `03_Feature_Selection.ipynb`  ·  **Job:** keep the helpful clues, drop the useless or repeated ones.

## The idea

After cleaning we have about **92–96 clues** (features). More clues is not always better: some say the same thing twice, some are just noise, and a model can get confused.

> Think of packing for a trip. You don't bring 96 items, you bring the ones you'll actually use.

## Step 1: invent 5 new clues
Each came from a simple guess:

| New clue | Guess behind it |
|---|---|
| `is_first_purchase` | New customers behave differently |
| `purchase_month` | Seasons matter |
| `purchase_weekday` | Weekday habits |
| `recent_purchase_share` | Share of the year's purchases made in the last 90 days. Active customers come back. |
| `discount_rate` | Discounts might bring people back |

We also tried **8 more ratio clues** and they were **rejected**: none improved the score beyond noise (changes from −0.004 to +0.001).

## Step 2: the train-vs-test surprise
A forest model could tell training rows from test rows almost perfectly (AUC **0.99**). The test period looks different: its customers are much older (median tenure 2,662 days vs 918 in train), and the test file is all one document series.

We tried deleting the clues that give this away. On validation nothing changed, but on the leaderboard the score **dropped** (0.805 → 0.792). So we **kept them**. The switch `DROP_SHIFTED = False` records this rejected experiment.

## Step 3: look before choosing
- Strongest links to the answer: purchase frequency and spending, plus `discount_rate`.
- Many clues are **copies of each other**: the 30/90/180/365-day purchase counts, and the money columns (`Total Bruto`, `Total a Pagar`, …). A simple model hears the same thing several times.

## Step 4: three different ways to choose

| Method | Kind | How it works (kid version) |
|---|---|---|
| **Correlation filter** | Filter | Rank clues by how related they are to the answer. Skip any clue that's a near-copy (above 0.70) of one already picked. Keep 35. |
| **RFE** | Wrapper | Train a model, throw out the weakest clue, repeat until half are left. |
| **L1 logistic regression** | Embedded | The model itself shrinks useless clues' weights to exactly zero. Keep the ones with weight ≠ 0. |

Each choice was checked: RFE's score plateaus from ~30 to 47 features, so half is fine; L1 with `C = 0.1` scores best (0.796) and keeps ~36.

## Step 5: let them vote

Every clue gets one vote per method that picked it.

| Set | Rule | Size (per fold) |
|---|---|---|
| **Full** | everything | ~92 |
| **Majority** | ≥ 2 votes | ~34–39 |
| **Unanimous** | all 3 votes | ~10–12 |

Result: **Majority has the same score as Full** with under half the clues (0.791 vs 0.792 for logistic regression). **Unanimous is a bit worse**, as it throws away some useful ones. The selected sets are only moderately stable between folds, with overlap of about 0.5 in the chart (the notebook text says about 0.6 for Majority and 0.4 for Unanimous).

Clues picked by all three in the final run include `purchase_count_365d`, `recent_purchase_share`, `discount_rate`, `customer_since_year` and `customer_tenure_days`.

## Step 6: do it all again on the full training data
Final sizes: **Full 96 · Majority 41 · Unanimous 13**. Saved for Notebook 04.

## Important rule
Selection is done **separately inside every fold**, using only that fold's training part. So different folds can pick different clues. Sharing one selector between folds would leak.

## In pictures (from the notebook)

![chart: 03 Feature Selection](images/03_Feature_Selection_cell10.png)

*Repeat rate by `is_first_purchase`, month and weekday, and the 20 strongest clues. Month and first purchase show clear differences.*

![chart: 03 Feature Selection](images/03_Feature_Selection_cell23.png)

*Heat map of clues that are near-copies of each other (|r| of at least 0.70): the purchase-count windows and the money columns.*

![chart: 03 Feature Selection](images/03_Feature_Selection_cell35.png)

*What the correlation filter did. Orange/red bars are strong clues skipped because a better copy was already chosen.*

![chart: 03 Feature Selection](images/03_Feature_Selection_cell39.png)

*RFE: score against number of features kept. It rises up to about 30 and then stays flat, so keeping half is safe.*

![chart: 03 Feature Selection](images/03_Feature_Selection_cell43.png)

*L1 logistic regression. As the penalty weakens (right), more clues get a non-zero weight. `purchase_count_365d` enters first.*

![chart: 03 Feature Selection](images/03_Feature_Selection_cell47.png)

*Left: how many clues were picked by one, two or all three methods (most by only one). Right: how similar the chosen lists are between folds (about 0.5 for the majority and unanimous sets, so the choice is only moderately stable).*

![chart: 03 Feature Selection](images/03_Feature_Selection_cell51.png)

*Right panel: 36 to 46 clues score about as well as all 93. The unanimous set (about 11 clues) is a bit lower for the logistic model.*

## Most important findings

1. **Frequency and spending** clues matter most.
2. A smaller set (Majority, ~40 clues) performs as well as the full set.
3. The 8 extra ratio clues did not help.
4. The test period is **shifted**, but removing the shifted clues made the leaderboard worse.

## Words to know

| Word | Plain meaning |
|---|---|
| **Feature selection** | Choosing which clues to keep |
| **Multicollinearity** | Clues that are copies of each other |
| **Filter / Wrapper / Embedded** | Three families of selection methods |
| **Regularisation (L1)** | A penalty that pushes useless weights to zero |
| **Jaccard overlap** | How much two lists share (1 = identical, 0 = nothing shared) |
