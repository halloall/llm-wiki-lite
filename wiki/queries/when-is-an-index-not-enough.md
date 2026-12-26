---
title: When is an index not enough?
summary: "Open question: at what size does a wiki need search beyond its index file?"
sources: [example-llm-wiki-pattern.md, example-llm-wiki-app.md]
tags: [retrieval, open]
---

[[llm-wiki-pattern]] says a plain index works well at around 100 sources and hundreds of pages. The [[llm-wiki-app|LLM Wiki app]] adds optional vector search, which suggests that larger wikis need more. Neither source gives measurements.

**Would settle it:** a test that asks the same questions of one wiki as it grows, with and without search.
