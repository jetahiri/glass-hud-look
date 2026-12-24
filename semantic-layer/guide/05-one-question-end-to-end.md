# 5. One question, end to end

**Guide page 5 of 13** · [Contents](../README.md) · [Back](04-semantic-layer.md) · [Next: Truthful, faithful and deterministic](06-truthful-faithful-deterministic.md)

## 5.1 The six steps

**“How did business A’s revenue do in Q3, and where does that number come from?”** needs both layers.

1. **Understand the request.** The AI identifies a metric (revenue), a business (A), a period (Q3 2026) and a request for the source.
2. **Check the meaning.** It looks up “revenue” in the context layer. The entry says business A’s official metric is `net_revenue_business_a`, owned by A’s finance lead.
3. **Ask for the number.** It sends the semantic layer the metric name and the period. It does not send a formula.
4. **Calculate.** The engine reads the definition, writes the SQL and the database runs it. The result is 1,450.
5. **Trace the source.** The AI asks the context layer what feeds that metric: `sales_txn`, which is fed by the order system.
6. **Answer with evidence.**

> Business A’s net revenue for Q3 2026 (July to September) was $1,450. That is completed sales minus refunds, with pending sales left out. It comes from the sales_txn table, which is loaded from the order system.

The answer states the metric, the business, the period, the rule and the source. A reader who meant something else can spot it straight away.

## 5.2 Which layer answers which question

| Question | Where the answer comes from | Must it repeat exactly? |
| --- | --- | --- |
| Where does customer sales data live? | Context layer | The facts, yes. The wording can vary. |
| How is quarterly revenue calculated? | The definition held in the semantic layer | The rule, yes. The wording can vary. |
| What was Q3 revenue for business A? | Semantic layer engine | **Yes, the number** |
| What breaks if we change `sales_txn`? | Lineage in the context layer | The list, yes |
| Why did revenue fall? | Both, plus analysis | The numbers, yes. The explanation is a judgment. |
| What will revenue be next year? | Neither | No. It needs a forecast, and the AI should say so. |
