# 02 · Data Preprocessing — explained for a 12-year-old

**Notebook:** `02_Data_Preprocessing.ipynb`  ·  **Job:** turn messy data into clean numbers a model can eat.

## The idea

A model is a picky eater. It can't handle blanks, words, or impossible numbers. This notebook is the kitchen: wash, peel, chop, then serve. And one golden rule: **wash the vegetables only with water from the training pot, never from the test pot.** Anything we *learn* (like a typical value) comes from training data only.

## The steps

### 1. Throw away 65 empty rows
They had no clues at all. Train goes from 6,534 to **6,469** rows. The test file keeps **all 986** rows, because every test ID needs an answer.

### 2. `random_noise` is a decoy
The dataset contains a column of random numbers on purpose. We tested it:
- Correlation with the answer: −0.008 (basically zero)
- Statistical test: p = 0.35 (no difference between the groups)

It carries no information, so **we drop it**.

### 3. Fix impossible values, with blanks, not zeros
Negative waiting times, averages outside their min–max range, 1-billion placeholders → all turned into **blank (NaN)**.

> Why not zero? In this data zero is a real answer ("spent nothing"), so using it as a "don't know" would lie.

### 4. Structural blanks vs surprising blanks
- **Structural**: a new customer has no history. Blank is correct.
- **Unexpected**: a customer has plenty of history but the number is blank.

For unexpected blanks of the average purchase value we use a formula: `total spend ÷ number of purchases`. It looks only at that one row, so nothing leaks from test. It recovered **272** values in train (875 → 603 missing) and 41 in test.

### 5. Join the customer address book
Add the 5 columns from `clients_cleaned.csv` using `customer_id`. All purchases are kept, even those from customers who were removed from the address book (28 in train, 8 in test).

### 6. Time-ordered practice rounds (3 folds)

```
Fold 1: learn on 2015–2020  → check on 2020–2022
Fold 2: learn on 2015–2021  → check on 2022–2023
Fold 3: learn on 2015–2023  → check on 2023–2025
```

Each round's learning window **grows**, and the check window is always *later*. A **90-day gap** is removed before each check window so labels can't peek ahead.

### 7. Fill remaining number blanks: the **median**
We compared five ways (mean, median, two KNN versions, median + "was missing" flag).
- On model score they were **all tied** (differences ~0.002, noise is ~0.02).
- KNN guessed hidden values better, but it's 50× slower and would *invent* a history for brand-new customers.

**Decision: median.** Simple, safe, and robust to giant values.

### 8. Words → numbers
- Blank words become their own category, "Missing".
- **Rare categories** (under 1% of purchases, or 5% of customers for address-book columns) are grouped as "Other".
- Then **one-hot encoding**: a column like `payment_type` becomes several yes/no columns (`is_type_7`, `is_type_12`, …).

Trying 0%, 0.5%, 1%, 2%, 5% showed the score barely changes, but with no grouping we'd get ~148 columns (or ~410 for the address book) for nothing. So we keep 1% / 5%.

### 9. Save everything
The folds, the final train/test, and IDs go into `outputs/preprocessed_data.joblib` for Notebook 03.

## In pictures (from the notebook)

![chart: 02 Data Preprocessing](images/02_Data_Preprocessing_cell4.png)

*The 15 columns with the most blanks, for train and test. They look alike, which is a good sign.*

![chart: 02 Data Preprocessing](images/02_Data_Preprocessing_cell9.png)

*`random_noise` has the same shape for both classes, so it tells us nothing and gets dropped.*

![chart: 02 Data Preprocessing](images/02_Data_Preprocessing_cell19.png)

Green = blank on purpose (too few past purchases). Red = surprising blank. The right chart shows why: a "mean gap" needs at least 2 purchases, so everything left of the dashed line is green.

![chart: 02 Data Preprocessing](images/02_Data_Preprocessing_cell26.png)

*The three practice rounds. The learning window grows each time and the checking window is always later.*

![chart: 02 Data Preprocessing](images/02_Data_Preprocessing_cell32.png)

*Comparing ways to fill blanks. Median is not the best at guessing hidden values, but all methods give the same model score, so we keep the simple one.*

![chart: 02 Data Preprocessing](images/02_Data_Preprocessing_cell42.png)

*Score against "how rare is rare". The line is nearly flat, so the choice barely matters, and grouping just keeps the column count small.*

## Most important findings

1. **65 rows** removed, **`random_noise`** dropped.
2. Invalid values become **blank, never zero**.
3. **272 means** rebuilt with a simple formula.
4. **Median** imputation chosen. All options tied on score.
5. Validation uses **three time-ordered folds with a 90-day gap**, and everything is fitted per fold.

## Words to know

| Word | Plain meaning |
|---|---|
| **Imputation** | Filling blanks with a sensible value |
| **Leakage** | Accidentally using information the model shouldn't know yet |
| **One-hot encoding** | Turning a category into several 0/1 columns |
| **Fold** | One practice round |
| **Embargo** | The 90-day gap between learning and checking |
