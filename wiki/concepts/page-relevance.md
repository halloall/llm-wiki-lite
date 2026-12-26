---
title: Page relevance
summary: A score for how related two pages are, from links, sources, neighbours and type.
sources: [example-llm-wiki-app.md]
tags: [graph]
---

In the [[llm-wiki-app|LLM Wiki app]], the relevance of two pages adds up four signals:

| Signal | Weight |
|---|---|
| Direct links | 3 |
| Shared sources | 4 |
| Shared neighbours (Adamic-Adar) | 1.5 |
| Page types that go together | 1 |

The Adamic-Adar measure counts the neighbours two pages share, and gives less credit to neighbours that link to everything:

$$
\mathrm{AA}(a, b) = \sum_{n \in N(a) \cap N(b)} \frac{1}{\log |N(n)|}
$$

The score sets the weight of each line in the [[knowledge-graph|knowledge graph]].
