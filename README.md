# 🛒 Market Basket Analysis using Apriori Algorithm

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat&logo=pandas)
![Apyori](https://img.shields.io/badge/Apyori-Association%20Rules-green?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=flat)

A market basket analysis project that discovers **frequent itemsets** and **association rules** from grocery transaction data using the **Apriori Algorithm**. The goal is to find product combinations that customers frequently buy together — helping retailers with product placement, promotions, and cross-selling strategies.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Transaction Preparation](#-transaction-preparation)
- [Apriori — Experiment 1](#-apriori--experiment-1-high-lift-rules)
- [Apriori — Experiment 2](#-apriori--experiment-2-broader-rules)
- [Key Association Rules](#-key-association-rules)
- [Technologies Used](#-technologies-used)
- [How to Run](#-how-to-run)
- [Key Takeaways](#-key-takeaways)

---

## 🔍 Overview

The **Apriori Algorithm** is an unsupervised association rule mining technique. It scans transaction data to identify items that frequently appear together, then generates rules of the form:

> **IF {item A} is bought → THEN {item B} is also likely bought**

Three key metrics drive the rules:
- **Support** — How often the itemset appears across all transactions
- **Confidence** — How often the rule is correct
- **Lift** — How much more likely B is bought with A compared to buying B alone (lift > 1 means positive correlation)

---

## 📊 Dataset

**File:** `Market_Basket_Optimisation.csv`

| Property | Value |
|----------|-------|
| Rows (Transactions) | 7,501 |
| Columns (Max items/transaction) | 20 |
| Unique products | ~117 |
| Most frequent item | mineral water (577 times in column 0) |

**Structure:** Each row is one transaction. Columns hold item names; missing values (NaN) indicate fewer items in that transaction.

**Most Frequently Purchased Items:**
- mineral water
- eggs
- chocolate
- french fries
- spaghetti
- ground beef
- green tea

---

## 🔄 Project Workflow

```
Data Loading → EDA → Transaction Formatting → Apriori Run 1 (High Lift) → Apriori Run 2 (Broader) → Rules DataFrame
```

1. **Data Loading** — Loaded CSV with `header=None` (no column names)
2. **EDA** — `df.info()`, `df.describe()`, `df.isnull().sum()` to understand sparsity
3. **Single-list format** (`trans`) — All items flattened into one list (exploratory)
4. **Transaction-list format** (`trans1`) — Each row becomes a list of items (required for Apriori)
5. **Apriori Run 1** — High lift rules (min_lift=3)
6. **Apriori Run 2** — Broader rules (min_lift=2, min_confidence=0.4)
7. **DataFrame export** — Rules parsed into structured `df_rules` and `df1` tables

---

## 🧾 Transaction Preparation

Two formats were prepared from the raw data:

**Format 1 — Single flat list (`trans`):**
```python
trans = []
for i in range(0, len(df)):
    for j in range(0, 20):
        if str(df.values[i, j]) != 'nan':
            trans.append(str(df.values[i, j]))
```
Used for initial exploration of all item names.

**Format 2 — List of transaction lists (`trans1`):**
```python
trans1 = []
for i in range(0, len(df)):
    trans1.append([str(df.values[i, j]) for j in range(0, 20)
                   if str(df.values[i, j]) != 'nan'])
```
This is the format required by the `apyori` library.

---

## 🔬 Apriori — Experiment 1 (High Lift Rules)

```python
rules = apriori(transactions=trans1, min_support=0.004, min_confidence=0.2,
                min_lift=3, max_length=4, min_length=2)
```

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `min_support` | 0.004 | Item pair must appear in at least 0.4% of transactions |
| `min_confidence` | 0.2 | Rule must be correct at least 20% of the time |
| `min_lift` | 3 | Items must be 3x more likely to co-occur than by chance |
| `min_length` | 2 | At least 2 items in a rule |
| `max_length` | 4 | At most 4 items in a rule |

**Total rules found: 29**

**Top rules (Experiment 1):**

| If Bought | Also Bought | Support | Confidence | Lift |
|-----------|-------------|---------|------------|------|
| light cream | chicken | 0.0045 | 0.291 | 4.84 |
| pasta | escalope | 0.0059 | 0.373 | 4.70 |
| mushroom cream sauce | escalope | 0.0057 | 0.301 | 3.79 |
| herb & pepper | ground beef | 0.0160 | 0.323 | 3.29 |
| whole wheat pasta | olive oil | 0.0080 | 0.271 | 4.12 |
| pasta | shrimp | 0.0051 | 0.322 | 4.51 |

---

## 🔬 Apriori — Experiment 2 (Broader Rules)

```python
ress = apriori(transactions=trans1, min_support=0.005, min_confidence=0.4,
               min_lift=2, min_length=2, max_length=13)
```

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `min_support` | 0.005 | Item pair in at least 0.5% of transactions |
| `min_confidence` | 0.4 | Rule correct at least 40% of the time |
| `min_lift` | 2 | Items 2x more likely to co-occur than by chance |
| `min_length` | 2 | At least 2 items |
| `max_length` | 13 | Up to 13-item combinations |

**Total rules found: 43**

**Top rules by Lift (Experiment 2):**

| If Bought | Also Bought | Support | Confidence | Lift |
|-----------|-------------|---------|------------|------|
| ground beef + shrimp | spaghetti | 0.0060 | 0.523 | 3.005 |
| frozen vegetables + soup | mineral water | 0.0051 | 0.633 | 2.657 |
| frozen vegetables + olive oil | spaghetti | 0.0057 | 0.506 | 2.906 |
| ground beef + spaghetti + mineral water | spaghetti | 0.0171 | 0.417 | 2.395 |
| tomato sauce | spaghetti | 0.0063 | 0.443 | 2.547 |

---

## 📋 Key Association Rules

Rules were parsed into a structured DataFrame using:

```python
rows = []
for i in ress:
    for stat in i.ordered_statistics:
        rows.append({
            'item1': ', '.join(list(stat.items_base)),
            'item2': ','.join(list(stat.items_add)),
            'support': i.support,
            'Confidence': stat.confidence,
            'Lift': stat.lift
        })
df1 = pd.DataFrame(rows)
```

**Strong repeated patterns found:**
- `ground beef` frequently appears with `spaghetti` and `mineral water`
- `olive oil` pairs strongly with `spaghetti`, `milk`, and `mineral water`
- `frozen vegetables` commonly bought with `ground beef`, `spaghetti`, and `olive oil`
- `mineral water` is the most universally associated item across rules
- Classic Italian combo: `tomato sauce → spaghetti`

---

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas** — Data loading, EDA, and DataFrame construction
- **apyori** — Apriori algorithm implementation (`pip install apyori`)
- **Matplotlib** — Visualization support

---

## 📁 Project Structure

```
market-basket-analysis/
│
├── Market_Basket_Optimisation.csv      # Transaction dataset
├── Market_Basket_Analysis.ipynb       # Jupyter Notebook
└── README.md                           # Project documentation
```

---

## 💡 Key Takeaways

- Market basket analysis finds **what products are bought together**, not what individual customers prefer
- **Lift > 1** means positive association — the higher, the stronger the relationship
- `mineral water`, `spaghetti`, and `ground beef` are the most cross-associated products in this dataset
- Experiment 1 (lift ≥ 3) found niche but very strong rules (e.g., pasta → escalope, lift = 4.70)
- Experiment 2 (lift ≥ 2) revealed broader patterns useful for shelf placement and bundle promotions
- The next step would be sorting the final `df1` by **lift** or **confidence** for business decision-making

---
