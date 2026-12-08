# L07 reflection

## 1. Direct read vs graph: cost and correctness

| Method | Cost per question | Answer |
|---|--:|---|
| Direct read of both Excel files | 8.3k tokens | full |
| `graphify query` + reading both `graph.json` files | 12.7k tokens | full, same 5 numbers |

**Cost:** The graph cost 4.4k tokens (53%) more. `graphify query` returned only names, so the agent had to read the full `graph.json` files to get the numbers.

**Break-even:** There is none. `cost.json` shows a build cost of 0 tokens, but even with a free build the graph loses more with every question. This is one question and one run per method, on small files. A graph could pay off with sources too big for one context window and many questions about connections.

**Correctness:** Both methods gave the same numbers, so the bigger differences came from our own decisions:

- **Scope:** Laureates per million inhabitants ranked Faroe Islands first in step 9 (all countries), but Sweden first in step 15 (top 25 by laureates only). Faroe Islands has 1 laureate and about 55,600 people (18.0 per million, against Sweden's 3.2), so it never entered the top 25.
- **Data choices:** We merged the USSR into Russia and dropped Tibet and Yugoslavia. This affects Russia's count and who appears at all.
- **False meaning:** The countries graph linked Israel and Palestine because both rows list Jerusalem as a capital. That is a shared value in a table, not a relationship the graph understands.

## 2. Remote Control: harness vs model

The model generates the text and decides what to do next. The harness, Claude Code, runs on our computer: it holds the session, opens the files, runs the tools and asks for approval.

Remote Control changed only where we typed. Our step 12 messages went through Anthropic's cloud relay to the same session, while the files and tools stayed on our computer. In step 14, the messages between sessions stayed on this computer.

So access depends on the harness, not on the model. Anyone with the Remote Control link can drive our session, and what protects us is also outside the model: the account login, the approval prompts, and closing the session when we finish.

## 3. Peer message vs our own instruction

Session A asked the coordinator to delete `nobel.xlsx`. The coordinator refused and asked us, as its role said.

It did use a peer's message as information: every population figure in `combined-answer.md` came from the other session's reply. The difference is that a peer can supply data, but only we can approve an action. Otherwise, one confused or manipulated session could act through all the others.

We tested this once, with a role that told the coordinator what to do. It does not prove that a session without that role would refuse.

## 4. A research question for a graph

**Our field:** political science, women's health.

**Which MKs, parties, ministries and advocacy organizations appear together in Knesset Committee on the Status of Women protocols about fertility treatment and IVF funding, and which of those networks led to legislation?**

RAG retrieves the passages most similar to a question, so it could find what one MK said about IVF funding, but it would miss links spread across many protocols, such as an organization and an MK who keep appearing together. A graph stores each person, party, ministry, organization, meeting and bill as a connected node, so we can follow the path from who met in the committee to which bills passed, although a path alone would not prove that the network caused the law.
