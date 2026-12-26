---
title: Ingest
summary: Working a new source into the wiki, often touching 10 to 15 pages.
sources: [example-llm-wiki-pattern.md, example-llm-wiki-app.md]
tags: [workflow]
---

To ingest a source is to read it once and work what it says into the [[persistent-wiki|persistent wiki]]. One source often touches 10 to 15 pages: a source page, pages for the ideas and things it covers, and the overview.

The [[llm-wiki-app|LLM Wiki app]] splits this in two. The model analyses the source first, then writes pages that record where each came from. Those records feed the [[knowledge-graph|knowledge graph]], because pages that share a source are probably related.
