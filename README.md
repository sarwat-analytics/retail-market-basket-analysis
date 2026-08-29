# Retail Market Basket Analysis (Apriori Algorithm)

Unsupervised learning project using **Association Rule Mining** (Apriori algorithm) to uncover which products are frequently purchased together in retail transaction data, supporting product placement and cross-selling strategy.

## Research Question
What are the most frequently purchased items by customers, and how can this information be used to improve product placement and promotional strategies?

## Dataset
8,234 retail transaction records across 14 variables (order ID, product name, quantity, country, region, segment, payment method, order priority, customer satisfaction, expedited shipping, etc.), no missing values.

## Approach
- **Encoding:** one-hot encoding for nominal variables (payment method, expedited shipping); ordinal encoding for ordinal variables (order priority, customer satisfaction)
- **Transactionalization:** grouped by Order ID × Product Name, aggregated quantities, pivoted into a basket matrix, then hot-encoded to boolean (True = item present in that order)
- **Frequent itemsets:** generated via the **Apriori algorithm** (`mlxtend`), minimum support = 0.05
- **Association rules:** generated using **lift** as the association metric (minimum threshold = 1), yielding 53 total rules

## Results — Top Rules
| Rule | Confidence | Lift |
|---|---|---|
| Children's Cutlery (Dolly Girl → Spaceboy) | 86% | 14.08 |
| Children's Cutlery (Spaceboy → Dolly Girl) | 92% | 14.08 |
| Alarm Clock Bakelike (Green → Red) | 86% | 10.27 |

Other notable rules:
- Red Spotty Paper Plates/Cups/Napkins set — confidence 72-78%, lift ~8.0-8.6
- Plasters in Tin (Spaceboy ↔ Woodland Animals) — high support (9.3%), confidence 74%

**Metric interpretation:**
- **Support** — how frequently the itemset appears across all transactions (e.g., 5.7% of orders contain the top rule's items)
- **Confidence** — the likelihood of buying the consequent item given the antecedent was purchased
- **Lift** — how much more likely the two items are bought together vs. random chance (lift > 1 = positive association; the top rules here show lift of 10-14, indicating strong, non-coincidental associations)

## Recommendations
- **High-lift rules** (children's cutlery sets, alarm clocks) reveal non-obvious cross-selling opportunities — pair these items in product placement, bundle promotions, or "frequently bought together" recommendations
- **High-support, high-confidence rules** (e.g., Plasters in Tin sets) are reliable candidates for inventory planning and consistent promotional bundling
- Findings support data-driven product placement and targeted marketing rather than intuition-based merchandising

## Files
- `D599_task3.ipynb` — full notebook (data prep, encoding, transactionalization, Apriori, association rules, results)
- `data/Megastore_Dataset_Task_3.csv` — raw transaction dataset

## Tools
Python · pandas · mlxtend (Apriori, Association Rules) · Association Rule Mining · Unsupervised Learning

---
*Built as part of a Master of Science in Data Science program (Western Governors University), using an AI-augmented workflow (Claude Code) for accelerated development and analysis under full analytical oversight.*
