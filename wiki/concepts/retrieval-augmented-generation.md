---
title: Retrieval-augmented generation
summary: Finding relevant chunks of documents for each question, without building anything lasting.
sources: [example-llm-wiki-pattern.md]
tags: [retrieval]
---

Retrieval-augmented generation (RAG) searches your documents each time you ask, and gives the best-matching chunks to the model.

It works, but nothing accumulates. A question that needs five documents is pieced together from scratch every time. [[wiki-vs-rag]] compares it with a [[persistent-wiki|persistent wiki]].
