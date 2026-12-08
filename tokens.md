# Token cost: direct read vs. knowledge graphs

| method | cost per question | answer (full / partial) |
|---|---|---|
| Direct read of both Excel files (row 9) | 8.3k | full: all 5 numbers, identical to the graph route |
| `graphify query` only | not measured separately | partial: names, no numbers |
| `graphify query` + reading both graph.json files (row 10) | 12.7k | full: all 5 numbers |

## Build cost (one time)

| graph | tokens in cost.json |
|---|---|
| kg-a (countries) | 0 input + 0 output |
| kg-b (nobel) | 0 input + 0 output |
| **Both** | **0** |

Both cost.json files exist, so this is not an estimate from GRAPH_REPORT.md (which also says 0).
The nobel graph was built by a script with 0 extraction tokens.
cost.json counts only extraction tokens. The tokens the agent spent running the builds were not measured, so the true build cost is above 0.

## Break-even

**There is no break-even.**

- Direct read, N questions: 8.3k × N
- Graphs, N questions: 0 + 12.7k × N

The graph route costs 4.4k (53%) more per question, so the gap grows with every question, even with a free build.

Why:
1. The queries returned only names, so they used tokens without answering the question.
2. The numbers are attributes inside graph.json, so the agent needed extra steps to find the fields and join the two files.
3. The sources are small (about 5,400 and 5,600 words). Both graph reports say the corpus "fits in a single context window. You may not need a graph."

Limit: this is one question and one run per method. A question about relationships could give a different result.

## When would you build a graph?

I would build a graph when the sources are too large to fit in one context window and I expect to ask many questions about them. The questions should be about connections, such as who is linked to what and by which path, because that is what a graph query returns. For small tables and numeric questions like this one, I would read the files directly or compute the answer with a script.
