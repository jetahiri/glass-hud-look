# 3. The metadata context layer

**Guide page 3 of 13** · [Contents](../README.md) · [Back](02-why-ai-guesses.md) · [Next: The semantic layer](04-semantic-layer.md)

**Metadata** is data about data. This layer collects it in a place both people and an AI can look up. It usually grows in three steps, and each step is useful by itself.

## 3.1 Step 1: a data dictionary

A data dictionary lists each field with a plain definition. It is the cheapest fix and often the best first one.

| Field | Meaning | Business A | Business B |
| --- | --- | --- | --- |
| `amt` | Sale amount in US dollars, with refunds stored as negatives | Same | Same |
| `status`&nbsp;=&nbsp;C | Completed | Counts as revenue | Counts as revenue |
| `status`&nbsp;=&nbsp;P | Depends on the business | Pending, not revenue | Paid, counts as revenue |
| `status`&nbsp;=&nbsp;R | Refund | Reduces revenue | Reduces revenue |

Good entries also name an owner, a refresh schedule and any known problem with the field.

## 3.2 Step 2: lineage, usually as a graph

**Data lineage** is the record of where data started, how it moved and what changed it along the way. Teams use it to trace errors back and to see what a change would affect ([Microsoft’s description](https://learn.microsoft.com/en-us/purview/concept-data-lineage)).

Lineage suits a **graph** because a graph stores things and the links between them. The things are called **nodes** and the links are called **edges**. For example:

`Order system` → feeds → `sales_txn` → feeds → `Net revenue, business A` → appears in → `Quarterly report`

## 3.3 Lineage in SQL Server: an example

In SQL Server, a small proof of concept can use graph tables, available since SQL Server 2017 ([documentation](https://learn.microsoft.com/en-us/sql/relational-databases/graphs/sql-graph-architecture?view=sql-server-ver17)). An illustrative version:

```sql
-- Invented example: things and links
CREATE TABLE data_asset (
  asset_id INT PRIMARY KEY,
  name VARCHAR(100),
  asset_type VARCHAR(50),
  meaning VARCHAR(400)
) AS NODE;

CREATE TABLE feeds AS EDGE;

-- What does sales_txn feed directly?
SELECT target.name
FROM data_asset AS source, feeds, data_asset AS target
WHERE MATCH(source-(feeds)->target)
  AND source.name = 'sales_txn';
```

This query follows one link. Following a chain of several links uses `SHORTEST_PATH`, which needs SQL Server 2019 or later ([MATCH reference](https://learn.microsoft.com/en-us/sql/t-sql/queries/match-sql-graph?view=sql-server-ver17)).

## 3.4 Step 3: an ontology, if you need one

An **ontology** is a formal map of business concepts, their properties and their relationships, such as “Customer places Order”. Lineage describes how data moves. An ontology describes how the business itself fits together.

So meaning can live in a graph. The graph can also hold a node for each metric that points to its official definition. That gives the metric lineage too, without copying the formula into a second place where it can drift.
