# 01 · Data Exploration — explained for a 12-year-old

**Notebook:** `01_Data_Exploration.ipynb`  ·  **Job:** look at the data *before* touching it.

## The idea

Before cooking, you check the fridge: what's there, what's spoiled, what's missing? This notebook does that for our table of 6,534 purchases (39 columns). It fixes nothing yet. It only **finds the problems** that Notebook 02 then fixes.

## What we looked at, and what we found

### 1. The answer column is nicely balanced
- 44% of purchases: **no** repeat
- 56% of purchases: **yes**, repeat

Not perfectly even, but not a big problem.

### 2. Lots of blanks (missing values)
About 3.85% of all cells are empty. The emptiest columns are the *history* ones: `prior_std_gap_days` (23% empty), `prior_mean_gap_days` (20%), and so on.

**Why?** This is the key discovery. We grouped customers by how many purchases they had before:

| Previous purchases | What is blank, and why |
|---|---|
| 0 (brand new) | Everything about history. There is no history yet. |
| 1 | The "how much does it vary" numbers. You need 2+ to see variation. |
| 2 | The "how much do the waits vary" number. Two purchases = one wait, and you can't vary one thing. |
| 3+ | Almost nothing. A few blanks are real mistakes. |

So **most blanks are structural**, meaning they are blank on purpose. Only a few are true errors.

### 3. 65 empty rows
65 purchases have *every* clue missing. Only the ID and the answer exist. They teach us nothing, so Notebook 02 removes them.

### 4. Impossible numbers
- Negative days since the last purchase (you can't wait −4 days).
- Negative "average spend" and "yearly spend" (one is −159,115).
- Some values near **1 billion**, probably a placeholder, not a real amount.

### 5. Numbers that disagree with each other
An *average* must lie between the smallest and biggest value. For 77 rows the average was outside that range, and for 78 rows it didn't equal `total spend ÷ number of purchases`. Those averages can't be trusted.

### 6. Very lopsided numbers
Money columns have a few giant values. The *mean* is much higher than the *median*. Example: `spend_90d` has a mean of 1,254 but a median of only 198.5. Be careful with averages here.

### 7. Which clues relate to buying again?

| Clue | People who **did not** return | People who **did** return |
|---|---|---|
| Days since previous purchase (median) | 105 | **37** |
| Purchases in last 90 days (median) | 0 | **1** |
| Spend in last 90 days (median) | 0 | **746** |

In plain words: **recent, frequent, bigger spenders come back.**

Two categorical clues stand out too:
- Payment type 9: **95%** repeat, compared with 56% overall.
- Salesperson 1: 62% repeat. Salesperson 4: only 39%.

## In pictures (from the notebook)

![chart: 01 Data Exploration](images/01_Data_Exploration_cell9.png)

*Two bars: about 44% "no repeat" and 56% "repeat". The classes are fairly balanced.*

![chart: 01 Data Exploration](images/01_Data_Exploration_cell40.png)

*Four histograms. The black dashed line (mean) sits far right of the orange line (median), the sign of a few giant values stretching each chart.*

![chart: 01 Data Exploration](images/01_Data_Exploration_cell46.png)

*Boxes for "no repeat" vs "repeat". Returners have shorter waits since their last purchase and higher recent spending.*

## Most important findings

1. Blanks in history are mostly **built in** (new customers), not mistakes.
2. A few **impossible values** and **self-contradicting averages** must be cleaned.
3. 65 rows are **empty** and must go.
4. **Recency, frequency and spending** look like the best clues.

## Words to know

| Word | Plain meaning |
|---|---|
| **Missing value (NaN)** | An empty cell |
| **Median** | The middle value when sorted, so one giant value can't drag it |
| **Skewed** | A few huge values stretch the picture to one side |
| **Outlier** | A value far away from the rest |
