# Clientes_Exploration — explained for a 12-year-old

**Notebook:** `Clientes_Exploration.ipynb`  ·  **Job:** look at the *customer profile* table (`clientes.csv`).

## The idea

Besides the list of purchases, the company also has an **address book** of 1,143 customers: where they live, which region they belong to, and since which year they've been customers. (*Clientes* is Portuguese for customers.) This notebook inspects that address book before we use it.

## What we found

### Each row is one customer
`customer_id` is the key that matches this table to the purchases table, like a student number. No duplicate IDs, no duplicate rows.

### Lots of missing information

| Column | Problem |
|---|---|
| `customer_type` | **Completely empty.** Useless. |
| `island` | Empty for about half the customers (578 of 1,143) |
| `city`, `street` | Empty for about half |
| `commercial_region` | 114 empty |
| `municipality` | 159 empty |

### Can we fill the blanks by being clever? (3.3 in the notebook)
Idea: if two customers share the same **postal code**, they must live in the same municipality. So if one is blank we copy the answer from the other. This only works if everyone with that postal code agrees (exactly one known answer).

**Nothing was filled yet**, only counted. The result: `postal_area` helps the most, `island` can't be recovered at all.

### What the columns look like
- Almost all customers are in **one country**, so comparing countries is pointless.
- One region holds almost **half** of all customers.
- `municipality` and `postal_area` are **very scattered**: hundreds of values, most with only a few customers.
- Most customers have `customer_since_year` equal to the earliest year. That might be the real start, or just where the records begin.

## In pictures (from the notebook)

![chart: Clientes Exploration](images/Clientes_Exploration_cell8.png)

*How many blanks each column has. `customer_type` is completely empty and `island`, `city` and `street` are about half empty.*

![chart: Clientes Exploration](images/Clientes_Exploration_cell16.png)

*How many blanks could be rescued by copying from customers who share a postal reference. Most blanks stay blank.*

## To-do list handed to the next notebook

1. Recover `municipality` and `commercial_region` where possible.
2. Remove customers who are still too empty.
3. Remove the empty `customer_type` and the half-empty `street`, `island`, `city`.
4. Remove columns that are almost unique per person (`postal_code`, `address`, `company_name`), since they'd create thousands of tiny groups.
5. Keep `customer_id` only as the matching key.

## Most important findings

1. One column is **100% empty**, and a few are **half empty**.
2. About **132 blank cells** can be rescued by copying from customers with the same postal reference.
3. Geographic columns are **too scattered** to use as they are.

## Words to know

| Word | Plain meaning |
|---|---|
| **Key (`customer_id`)** | The ID that links rows in two tables |
| **Cardinality** | How many different values a column has |
| **Recovery** | Filling a blank from a reliable source |
