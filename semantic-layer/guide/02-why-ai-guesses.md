# 2. Why an AI guesses without them

**Guide page 2 of 13** · [Contents](../README.md) · [Back](01-two-layers.md) · [Next: The metadata context layer](03-metadata-context-layer.md)

## 2.1 One table, two businesses

Take one table, `sales_txn`, shared by business A and business B:

| txn_id | business_cd | txn_dt | amt | status |
| --- | --- | --- | --- | --- |
| 1 | A | 2026-07-14 | 1000 | C |
| 2 | A | 2026-08-03 | 400 | P |
| 3 | A | 2026-08-20 | -150 | R |
| 4 | A | 2026-09-28 | 600 | C |
| 5 | B | 2026-07-09 | 800 | C |
| 6 | B | 2026-08-11 | 500 | P |
| 7 | B | 2026-09-15 | -100 | R |
| 8 | B | 2026-10-02 | 300 | C |

Nothing in the table says that `P` means **pending** in business A but **paid** in business B. Nothing says that refunds are stored as negative amounts, or that business A leaves pending sales out of revenue.

## 2.2 Five answers to one question

Ask “what was Q3 revenue?” (July to September) and several answers look reasonable:

| What the AI did | Result | Verdict |
| --- | --- | --- |
| Added every Q3 row for both businesses | 3,050 | Wrong: mixes two businesses |
| Added every Q3 row for business A | 1,850 | Wrong: counts a pending sale |
| Used A’s agreed rule for A | **1,450** | Right |
| Used A’s rule for B | 700 | Wrong: drops B’s paid sale |
| Used B’s agreed rule for B | **1,200** | Right |

Every wrong answer comes from a query that runs without an error. That is the danger: the result looks finished.
