---
title: Persistent wiki
summary: Linked pages that a language model writes once and keeps current, so knowledge accumulates.
sources: [example-llm-wiki-pattern.md]
tags: [knowledge-base]
---

A persistent wiki sits between you and your sources. A model reads each source during [[ingest|ingest]] and updates the pages it affects. Later questions start from what is already worked out.

It has three layers:

```mermaid
flowchart LR
  S[Raw sources<br>never change] --> W[Wiki<br>written by the model]
  R[Schema<br>how to work] --> W
  W --> Q[Answers]
  Q -.worth keeping.-> W
```

The hard part of any wiki is upkeep, which is why [[wiki-maintenance|maintenance]] matters so much. The idea is related to the [[memex]].
