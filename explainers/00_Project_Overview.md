# 00 · Project Overview — explained for a 12-year-old

**Notebook:** `00_Project_Overview.ipynb`  ·  **Read this one first.**

## The story in one minute

Imagine a big shop that sells things to other shops (a *wholesaler*). Some shops buy from it all the time. Others buy once and vanish.

The owner asks: **"When someone buys something today, will that same shop buy again in the next 90 days?"**

If we can guess this, the owner can treat the "might leave" customers differently, for example by calling them or giving a discount.

So our job is a **yes/no guess** for every purchase:
- `1` = yes, they will buy again within 90 days
- `0` = no, they won't

In machine-learning words this is a **binary classification** problem. The column we guess is called `repeat_purchase_90d`.

## The data

| What | How many |
|---|---|
| Past purchases with the answer known (**train**) | 6,534 |
| Newer purchases where we must guess the answer (**test**) | 986 |

About **56 out of 100** past purchases were followed by another purchase. That detail matters later.

## The big ideas (and why they matter)

### 1. We can't peek at the future
The test purchases happen *after* the training purchases. So we practise the same way: learn from the past, then check on a *later* piece of the past. This is called **time-ordered validation**.

> Like studying for a Friday quiz using Monday–Wednesday lessons, and practising on Thursday's lesson. You would never practise on the quiz questions themselves.

We also leave a **90-day gap** between the learning part and the checking part. The answer for a purchase looks 90 days into the future, so without the gap we would be sneaking a look at the answers.

### 2. A score can lie
Since 56% of the answers are "yes", a lazy robot that always says "yes" is right 56% of the time and scores well on some metrics. That sounds good, but it learned nothing.

So we use scores that cannot be fooled this way:
- **ROC AUC**: "if I pick one buyer-who-returns and one who doesn't, how often does my model rank the returner higher?" 0.5 is a coin flip, 1.0 is perfect.
- **Balanced accuracy**: accuracy that treats both groups fairly.

### 3. Everything is learned *inside* each practice round
Filling in blanks, grouping rare things, choosing useful clues: each is learned only from the training part of a round, never from the checking part or the test. Otherwise it's cheating.

## Where is everything?

| Part of the project | Notebook |
|---|---|
| Look at the data | `01_Data_Exploration`, `Clientes_Exploration` |
| Clean the data | `Clientes_Processing`, `02_Data_Preprocessing` |
| Pick the useful clues (features) | `03_Feature_Selection` |
| Build, compare and choose models | `04_Modelling` |
| Ask "where does the model fail?" | `05_Additional_Insights` |

Run order: `Clientes_Exploration` → `Clientes_Processing` → `01` → `02` → `03` → `04` → `05`.

## The most important findings

1. A group of 5 different model types all score about **0.80 AUC**. They are tied.
2. The final model is **gradient boosting** (many small trees that fix each other's mistakes), 10 copies averaged. The honest score estimate is about **0.81 AUC**.
3. The clues that matter most describe **how often and how regularly** a customer buys.
4. The test period looks different from the training period (customers are older), and we report that honestly.

## Words to know

| Word | Plain meaning |
|---|---|
| **Feature** | One clue about a purchase (e.g. "days since last purchase") |
| **Target** | The thing we guess (`repeat_purchase_90d`) |
| **Train / Test** | Practice questions with answers / real questions without |
| **Validation** | A mini-test made out of the practice data |
| **Threshold** | The cut-off score. Above it we say "yes". |
