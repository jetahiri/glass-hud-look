# 7. What a proper setup looks like

**Guide page 7 of 13** · [Contents](../README.md) · [Back](06-truthful-faithful-deterministic.md) · [Next: A sensible order of work](08-order-of-work.md)

This is guidance for a team whose goal is an AI that answers truthfully, faithfully and, where it matters, deterministically. None of it depends on one vendor.

## 7.1 The scenario

Five businesses share a set of tables, and staff want to ask questions in plain English. In a healthy setup:

- **Each important field has a meaning on record**, including where that meaning differs by business.
- **Each official number has one definition, one owner and one place it is calculated.** Business A and business B may define revenue differently, and both versions are written down and named.
- **The AI reads the context layer to understand, and calls the semantic layer to calculate.** It does not write its own formula for an official number.
- **Access follows the person asking.** Someone in business A cannot reach B’s rows by wording a question cleverly.
- **Every numeric answer shows its working:** metric, business, period, rule and how fresh the data is.
- **The AI stops when it should.** If no approved metric exists, it says so. If “revenue” or “last quarter” could mean two things, it asks.

## 7.2 Guardrails worth having

| Risk | Guardrail |
| --- | --- |
| Right math, wrong question | The answer repeats back the metric, business and period used |
| The AI makes up a formula | Official numbers come only from named metrics |
| One business sees another’s data | The database applies the filter from the person’s sign-in, not from the AI’s request |
| The AI changes data | Read-only access |
| Definitions drift | Changes to a definition are reviewed, dated and approved by its owner |
| The AI misquotes a correct number | The number is shown directly from the tool result, beside the AI’s sentence |
| Nobody notices errors | A fixed set of test questions with approved answers, rerun after every change |

On the third risk, SQL Server has **row-level security**, which filters rows inside the database every time they are read ([documentation](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security?view=sql-server-ver17)). It only helps if the database knows who is really asking. If the AI connects through one shared account that can see everything, the filter has nothing to work with.
