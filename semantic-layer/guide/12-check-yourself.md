# 12. Check yourself

**Guide page 12 of 13** · [Contents](../README.md) · [Back](11-easy-to-get-wrong.md) · [Next: Glossary and sources](13-glossary-and-sources.md)

## 12.1 Six questions

Try to answer these aloud before reading the answers below.

1. Why can two businesses ask the same question and both be right with different numbers?
2. Where do the actual sales figures live if the YAML file has none?
3. The AI returns the same wrong revenue 20 times. Which of the three goals did it meet, and which did it miss?
4. Someone asks which reports depend on `sales_txn`. Which layer answers?
5. Business A approves a new refund rule. What changes, and where?
6. Using the sample table, what is business B’s Q3 revenue, and why is row 8 left out?

## 12.2 Answers

1. Each has its own approved definition. The answer has to name which one it used.
2. In the database. The engine uses the definition to query them.
3. It was deterministic, but not truthful. It may still have been faithful, if it reported exactly what the tool returned.
4. The context layer, through lineage.
5. The metric’s definition in the semantic layer changes, with the owner’s approval and a date. The context layer still points to it, so the formula is not edited in two places.
6. 800 + 500 - 100 = 1,200. Row 8 is dated October 2, which is in Q4.
