# 8. A sensible order of work

**Guide page 8 of 13** · [Contents](../README.md) · [Back](07-proper-setup.md) · [Next: How an AI reaches the two layers](09-how-ai-reaches-the-layers.md)

## 8.1 Seven steps, in order

1. **Collect about ten real questions** from one business, and have the owner approve the answers.
2. **Write the dictionary** for only the fields those questions touch.
3. **Move one metric** into a semantic layer and match it to known past results.
4. **Add lineage** for that metric, from the source system to the report.
5. **Connect the AI** to both layers, read-only.
6. **Test for repeatability.** Ask each question many times in different words. Check which metric it chose as well as the number.
7. **Add a second business** with a different rule for the same term. This is the real test of the design.

## 8.2 Moving a calculation out of Excel

Logic hidden in a spreadsheet is hard for an AI, or a new colleague, to find and trust. A careful move looks like this:

1. Find the cells that hold the actual rule, including manual overrides and hidden tabs.
2. Write the rule in one plain sentence, and have the owner agree to it.
3. Turn that sentence into a metric definition.
4. Run both versions for several past quarters and compare.
5. Explain every difference. Often the spreadsheet holds an exception nobody wrote down.
6. Make the semantic layer the official source, and have the spreadsheet read from it.
