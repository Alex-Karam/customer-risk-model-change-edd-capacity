# Customer Risk Model Change and EDD Capacity

Would adding one point for an overdue customer review generate more enhanced due diligence (EDD) cases than a review team could complete in 30 days? The analysis uses one snapshot on 31 December 2025 and follows the review-queue and staffing exercise in the original case study. [KYC Review and Capacity Planning](https://alex-karam.github.io/projects/kyc-review-capacity-planning/index.html)

**Pilot the change.** In the scenario, **14 of 1,620 eligible customers** newly trigger EDD. One is already covered by an open review, leaving **13 extra cases against 60 assumed spare slots**. The scenario leaves 47 unused slots and zero extra cases open at day 30. A pilot would measure actual review demand and handling time.

[Executed Jupyter notebook](customer-risk-model-change-edd-capacity.ipynb) · [Two-page decision memo](customer-risk-model-change-edd-capacity-decision-memo.pdf)

## Cohort and posting checks

The 90-day lookback runs from 3 October through 31 December 2025. Each eligible customer held at least one date-consistent GBP account open for the full window. The notebook checks the customer, account and posting keys, converts GBP amounts to integer pence for SQLite, and retains the 245 eligible customers with zero postings.

Among 28,970 GBP postings in the lookback, 2,003 preceded account opening and 1,070 fell on or after closing. After those date checks, a further 3,412 postings belonged to accounts outside the cohort. This leaves 22,485 usable postings. In the full source, 158,889 of 320,000 postings preceded account opening.

## Score change and capacity assumptions

- **V1** awards one point for at least 20 postings and one point for at least £2,500 in debits during the lookback.
- **V2** adds one point for a simulated overdue review. Each customer has a 20% chance of receiving the flag, drawn independently of activity with seed `20251231`.
- **Both versions** use Low (0 points), Medium (1 point), and High (2 or more points). High triggers EDD. The rules and bands were agreed before the migration was calculated.

Each customer also has a separate 10% chance of an open review that can absorb EDD work, drawn with seed `20251230`. The 60 spare slots are after existing commitments. The source lacks observed review due dates, open EDD cases and handling times, so the workload estimate depends on these scenario assumptions.

## Run the notebook

Use the full synthetic CC0 1.0 downloads. Create a `data` folder next to the notebook and save these three files there with their original names. [SQL Shed Banking Transactions](https://sqlshed.com/practice-datasets/banking-transactions/)

| Download | Expected raw rows |
| --- | ---: |
| [customers.parquet](https://sqlshed.com/datasets/banking_transactions/customers.parquet) | 9,000 |
| [accounts.parquet](https://sqlshed.com/datasets/banking_transactions/accounts.parquet) | 14,000 |
| [transactions.parquet](https://sqlshed.com/datasets/banking_transactions/transactions.parquet) | 320,000 |

From the repository root, run the following in a Python environment. The verified run used Python 3.14.6 and SQLite 3.53.2. SQLite comes with Python. [Python requirements](requirements.txt)

```text
python -m pip install -r requirements.txt
python -m notebook
```

Open the notebook in the same Python environment, then restart the kernel and run all cells. The notebook rebuilds the SQLite database in memory and shows the migration and capacity results.

## Project context

This is an AI-assisted portfolio project. Alexandros Karam ran the analysis in Jupyter and checked the source, cohort and capacity results during a guided build with Codex.
