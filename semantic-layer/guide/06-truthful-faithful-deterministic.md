# 6. Truthful, faithful and deterministic

**Guide page 6 of 13** · [Contents](../README.md) · [Back](05-one-question-end-to-end.md) · [Next: What a proper setup looks like](07-proper-setup.md)

## 6.1 Three different goals

These are three different goals. A setup can meet one and miss another.

| Goal | Plain meaning | What supports it | How it still fails |
| --- | --- | --- | --- |
| **Truthful** | The answer matches reality | Good source data, correct definitions, and permission to say “I don’t know” | The data is late or wrong, so the answer is wrong too |
| **Faithful** | The answer matches the evidence the AI retrieved | Answers built only from tool results, with the source shown | The AI adds a reason or detail that no source gave |
| **Deterministic** | The same request gives the same result every time | A fixed definition run by an engine | The AI sends a different request the second time |

## 6.2 What “the same answer every time” depends on

The calculation repeats when three things stay the same: the request, the definition and the data. A late refund changes the data, so the number should change. An approved new rule changes the definition, so the number should change again.

**The AI part is not deterministic.** It can still pick the wrong metric, quarter or business. You then get the right math for the wrong question. One study ran five AI models on settings meant to be deterministic, and none of them repeated its output consistently ([Atil et al.](https://arxiv.org/pdf/2408.04667v5)).

A practical rule is to require exact repeatability for numbers, definitions and permissions, and to let the wording vary.

## 6.3 What the evidence says

- **Graph context helped.** In a 2023 test, GPT-4 answered 16% of business questions correctly straight from a SQL database, and 54% when the same data was presented as a knowledge graph ([paper](https://arxiv.org/abs/2311.07509v1)).
- **A semantic layer helped, within its coverage.** In a 2026 test on well-modeled data, two AI models scored 98.2% and 100% with a semantic layer, against 90.0% and 84.1% when they wrote their own SQL ([dbt Labs](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)).
- **Coverage is the limit.** On the original data design in that same test, the semantic layer scored 0% on questions it had not been modeled to reach.

Read these as direction, not proof. The 2026 test used 11 questions, and dbt Labs sells a semantic layer.
