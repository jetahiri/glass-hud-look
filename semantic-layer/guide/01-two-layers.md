# 1. The two layers

**Guide page 1 of 13** · [Contents](../README.md) · [Next: Why an AI guesses without them](02-why-ai-guesses.md)

## 1.1 In short

Product facts checked Dec 24, 2026

An AI connected only to raw tables has to guess what the data means. Two layers remove most of the guessing:

- **The metadata context layer explains the data.** It says what each table and field means, where it came from, what it feeds and who owns it.
- **The semantic layer calculates the official numbers.** It holds one agreed definition for each metric, and an engine turns that definition into a query and returns the result.

A useful test: if the question is “what is this, and where does it come from?”, it belongs to the context layer. If it is “what is the number?”, it belongs to the semantic layer.

All sample businesses, tables, rows and definition files in this guide are invented.

## 1.2 The two layers side by side

<img src="../pictures/guide-two-layers.png" width="600" alt="A question goes to the AI assistant, which looks up meaning in the metadata context layer and gets numbers from the semantic layer. The semantic layer queries the database.">

*How a question reaches the two layers*

## 1.3 What each layer does

|  | Metadata context layer | Semantic layer |
| --- | --- | --- |
| Job | Explain and connect | Define and calculate |
| Typical question | Where does customer sales data live? | What was Q3 revenue for business A? |
| What it holds | Field meanings, owners, lineage, relationships | Metric formulas, filters, time rules, allowed breakdowns |
| Common form | Data dictionary, catalog, graph | Definition files or a model, plus an engine that runs them |
| What comes back | A description or a path | A number |
| Without it | The AI misreads fields | The AI invents its own formula |

**The names vary.** “Semantic” means “relating to meaning”, so people use these terms loosely. “Metadata context layer” is not one fixed product category. You will also hear catalog, business glossary, knowledge graph, ontology or context layer. When someone uses one of these words, ask what it holds and whether it calculates anything.
