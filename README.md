# Benford's Law Analysis of Council Spending

Screening one year of public spending data (London Borough of Havering, April 2024 – March 2025)
for unusual payment patterns using Benford's Law and explaining which flags are false positives.

## Data
- Source: London Borough of Havering, "Spend over £500 2024-25" (12 monthly CSV files, public data)
- 91,094 payments after cleaning; 62,758 payments of £1,000+ used for the Benford analysis

## Tools
Python (pandas, numpy, matplotlib, scipy), SQL (DuckDB)

## Steps
1. **Data loading & cleaning** – combined 12 files; fixed encoding (cp1252), an empty extra column,
   empty rows, a blank amount, inconsistent date formats and inconsistent supplier names
2. **Benford test** – first-digit distribution vs Benford's Law, chi-square test and MAD
3. **Investigation** – identified fixed rates (e.g. £3,520 paid 1,225 times to care homes)
4. **Supplier ranking** – MAD per supplier (181 suppliers with 50+ payments)
5. **Refinement with SQL** – filtered out fixed-rate suppliers to reduce false positives

## Key findings
- The data does not follow Benford's Law (MAD = 0.0417), but the deviation is explained by how the
  council pays: a payment threshold, fixed rates and narrow payment ranges.
- After filtering these patterns, no supplier shows clear signs of manipulation; two non-care
  suppliers are suggested for invoice review.
- Lesson: Benford's Law is a screening tool, not proof – explaining false positives is as important
  as detecting deviations.

![Benford chart](figures/benford_overall.png)

## Limitations
No transaction ID, redacted payee names, £500 reporting threshold, same supplier under several
names, small samples for some suppliers.

## How to run
```
pip install -r requirements.txt
```
Then open `notebooks/benford.ipynb` and run all cells.