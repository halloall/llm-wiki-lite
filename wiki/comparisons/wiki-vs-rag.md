---
title: Wiki or RAG
summary: How a persistent wiki differs from retrieval-augmented generation.
sources: [example-llm-wiki-pattern.md]
tags: [retrieval]
---

| | [[persistent-wiki\|Persistent wiki]] | [[retrieval-augmented-generation\|RAG]] |
|---|---|---|
| When sources are read | Once, at ingest | For every question |
| What builds up | Linked pages | Nothing |
| Contradictions | Noted on the page | Found again each time, or missed |
| Cost of adding a source | Higher | Lower |

The last row is an inference: ingest can touch 10 to 15 pages, while RAG only has to index the document.
