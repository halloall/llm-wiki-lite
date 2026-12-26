---
title: Knowledge graph
summary: A map of pages and links that shows clusters, hubs and gaps.
sources: [example-llm-wiki-app.md]
tags: [graph]
---

A knowledge graph draws each page as a dot and each link as a line. The [[llm-wiki-app|LLM Wiki app]] uses it to find surprising connections and gaps, which helps with [[wiki-maintenance|maintenance]].

Lines are weighted by [[page-relevance|relevance]]. Louvain community detection then groups closely related pages into clusters.
