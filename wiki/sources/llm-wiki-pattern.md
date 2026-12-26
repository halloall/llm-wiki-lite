---
title: The LLM wiki pattern
summary: Karpathy's note proposing a model-written wiki in place of searching documents every time.
sources: [example-llm-wiki-pattern.md]
tags: [source]
---

**Main claim:** a model should compile what it reads into a [[persistent-wiki|persistent wiki]] and keep it current. [[retrieval-augmented-generation|Retrieval-augmented generation]] starts over with each question.

**Operations:** [[ingest]], query, and lint (called [[wiki-maintenance|maintenance]] here).

**Limits:** it is an idea, not a tested system. It says an index file works well at around 100 sources, but gives no measurements. See [[when-is-an-index-not-enough]].

The note is by [[andrej-karpathy]] and mentions the [[memex]].
