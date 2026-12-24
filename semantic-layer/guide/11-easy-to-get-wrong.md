# 11. Easy things to get wrong

**Guide page 11 of 13** · [Contents](../README.md) · [Back](10-common-tools.md) · [Next: Check yourself](12-check-yourself.md)

## 11.1 Shortcuts and the exact version

| Shortcut you may hear | More exact version |
| --- | --- |
| “The YAML file does the calculation.” | The file holds the definition. An engine reads it and writes the query. |
| “Ask a million times, get the same answer.” | Yes, if the request, the definition and the data are all unchanged. |
| “The AI never touches the numbers.” | It does not do the math. It does receive the result and put it in a sentence, so it can still misquote it. |
| “Graphs can’t calculate.” | Many can. The point is to keep one official place for each calculation. |
| “A semantic layer is always YAML.” | Often, but Power BI uses DAX and Looker uses LookML. |
| “We have a semantic layer, so the answers are true.” | It makes answers consistent. Bad data or a wrong definition gives a consistently wrong answer. |
| “We connected it with MCP, so the AI understands our data.” | MCP gives access. Understanding comes from definitions and context. |

## 11.2 Questions to bring to engineers

- Where is the official definition of this metric, and who approves a change to it?
- When someone asks for a number, does the AI pick a named metric or write its own query?
- Whose permissions apply when the AI runs a query?
- What does the AI do when no approved metric fits?
- Can we trace this number from the report back to the source system?
- What test questions do we rerun when the model, the data or a definition changes?
