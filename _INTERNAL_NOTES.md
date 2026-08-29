# Internal Notes — status as of 29 Aug 2026

**Status: Report found. Code file + cleaned dataset still missing — waiting on transfer from other laptop.**

## What this project is
Market Basket Analysis (WGU D599, "Data Preparation and Exploration," Task 3) — retail transaction data for a fictional "Allias Megastore," using the Apriori algorithm to find association rules between frequently co-purchased items.

**Research question:** What are the most frequently purchased items by customers of Allias Megastore, and how can this information be used to improve product placement and promotional strategies?

## Method summary
- Dataset: 8,234 records, 14 variables, no missing values
- Encoding: one-hot encoding for nominal variables (payment method, expedited shipping); ordinal encoding for ordinal variables (order priority, customer satisfaction)
- Transactionalized the data (each row = one order, each column = one product, quantities as values, NaN → 0), then hot-encoded to True/False for Apriori (1,562 product columns)
- Applied the Apriori algorithm to find frequent itemsets, then generated association rules using **lift** as the association metric (min threshold = 1)
- 53 total association rules generated

## Results — top rules
1. Children's cutlery (Dollygirl → Spaceboy): confidence 86%, lift 14.08
2. Children's cutlery (Spaceboy → Dollygirl, reverse direction): confidence 92%, lift 14.08
3. Alarm clocks (green light → red light): confidence 86%, lift 10.27
- Also notable: red spotty paper plates/cups/napkins set (confidence 72-78%, lift ~8-8.6); PLASTERS IN TIN (Spaceboy/Woodland Animals) — high support (9.3%) + confidence (74%)

## What's here
- `D599-task3.docx` — full written report (research question, methodology, encoding justification, Apriori results, top rules, practical recommendations)
- `reference_Market_Basket_Analysis.pdf` — instructor/course reference material on the technique (not the student's own work — background reading only)

## Still needed
- The actual Jupyter notebook / Python script that generated the encoding, Apriori results, and association rules table
- The cleaned dataset CSV (mentioned in the report as submitted alongside the task)
- Both were on the other laptop; user is working on transferring them via USB — most USB-copied course folders are missing their `.ipynb` files so far

## Note on publishing (once code is found)
No "do not distribute" notice has been found for this D599 course specifically (unlike the D602 deployment tasks) — but worth doing the same quick check on the course's official repo/README (if one exists) before publishing, just to be safe. The docx itself contains Student ID (012413367) and instructor name — same treatment as the other projects: keep locally, exclude from the public GitHub repo, `*.docx` in `.gitignore`.
