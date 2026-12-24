# 4. The semantic layer

**Guide page 4 of 13** · [Contents](../README.md) · [Back](03-metadata-context-layer.md) · [Next: One question, end to end](05-one-question-end-to-end.md)

## 4.1 Two parts: a recipe and a cook

A semantic layer has two parts, and mixing them up causes most of the confusion:

1. **The definition** is the recipe. It is often a text file in YAML, a plain format of names and values that both people and software can read.
2. **The engine** is the cook. It is software that reads the recipe, writes the database query, runs it or hands it on to be run, and returns the result.

The file does not calculate anything, and it does not contain the sales figures. The numbers stay in the database.

## 4.2 An example definition file

This is simplified to show the idea. Each real tool has its own exact syntax.

```yaml
# Invented example, not paste-ready for any product
table: sales_txn

dimensions:            # ways the number may be split
  - name: business
    column: business_cd
  - name: quarter
    column: txn_dt
    grain: quarter     # calendar quarters
```

## 4.3 The same file, continued

```yaml
metrics:
  - name: net_revenue_business_a
    description: Completed sales minus refunds. Pending sales are left out.
    owner: Business A finance lead
    calculation: sum(amt)          # refunds are stored as negatives
    filter: business_cd = 'A' and status in ('C', 'R')

  - name: net_revenue_business_b
    description: Completed and paid sales minus refunds.
    owner: Business B finance lead
    calculation: sum(amt)
    filter: business_cd = 'B' and status in ('C', 'P', 'R')
```

## 4.4 What the engine does with it

When asked for `net_revenue_business_a` in Q3 2026, the engine would write something like this:

```sql
SELECT SUM(amt) AS net_revenue
FROM sales_txn
WHERE business_cd = 'A'
  AND status IN ('C', 'R')
  AND txn_dt >= '2026-07-01'
  AND txn_dt < '2026-10-01';
-- 1000 - 150 + 600 = 1450
```

The AI did not write that query or choose the formula. It chose the metric, the business and the period.
