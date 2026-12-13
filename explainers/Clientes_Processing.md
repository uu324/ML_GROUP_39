# Clientes_Processing — explained for a 12-year-old

**Notebook:** `Clientes_Processing.ipynb`  ·  **Job:** clean the customer address book and save `clients_cleaned.csv`.

## The idea

The exploration notebook wrote a to-do list. This notebook **does** the list. The order matters:

> **Recover → count blanks → remove bad rows → remove bad columns → save**

It's like tidying a room: first rescue what you can, *then* decide what to throw away. Otherwise you might bin something you could have saved.

## Step by step

### 1. Recover what we can
We copy missing values from customers who share the same postal reference, but only when the answer is **unambiguous**.

| Column | Blank before | Recovered | Blank after |
|---|---|---|---|
| `municipality` | 159 | 61 | 98 |
| `commercial_region` | 114 | 71 | 43 |
| `island` | 578 | **0** | 578 |

No conflicts were found: every reference agreed. Rules only use originally known values, never values we filled in ourselves, so mistakes can't snowball.

### 2. Remove customers who are still too empty
Rule: more than **5** blank values → removed. Recovery actually **saved 10 customers** who would otherwise have been thrown out. In the end only **1.84%** of customers were removed, leaving **1,122**.

### 3. Remove weak columns

| Removed because it is mostly empty | Removed because it is nearly unique |
|---|---|
| `customer_type`, `street`, `island`, `city` | `postal_code`, `address`, `company_name` |

Nearly-unique columns would turn into about **3,041** tiny categories, with too few examples each for a model to learn anything.

### 4. What's left
Five useful columns: `country_or_region`, `commercial_region`, `municipality`, `postal_area`, `customer_since_year` (plus `customer_id` as the key). About **2.7%** of cells are still blank, and we leave them for later steps.

### 5. Save and check
We saved `clients_cleaned.csv` (1,122 rows × 6 columns). Automatic checks confirm that original values weren't changed and that IDs are unique.

## In pictures (from the notebook)

![chart: Clientes Processing](images/Clientes_Processing_cell9.png)

*Blanks before and after recovery. Some `municipality` and `commercial_region` cells were filled and `island` stayed as it was.*

## Most important findings

1. Recovery filled **132 cells** and rescued 10 customers.
2. `island` was **impossible** to recover, so it was dropped.
3. Seven columns were removed, **five clues** remain.
4. Warning in the notebook: these rules used the whole address book, and we still haven't confirmed that the attributes were known *at the time* of each purchase.

## Words to know

| Word | Plain meaning |
|---|---|
| **Unique mapping** | A reference that always points to exactly one answer |
| **High cardinality** | A column with so many different values it works like an ID |
| **Export** | Saving the cleaned table to a file |
