# Example wiki

This small example explains the idea behind the wiki you are looking at. Your agent deletes it on the first run.

A [[persistent-wiki|persistent wiki]] is a set of linked pages that a language model writes and keeps current. Each source is read once, during [[ingest|ingest]], and what it says is worked into the pages. That differs from [[retrieval-augmented-generation|retrieval-augmented generation]], which starts from the documents again for every question. See [[wiki-vs-rag]] for a side-by-side comparison.

The idea comes from [[andrej-karpathy]]. The [[llm-wiki-app|LLM Wiki app]] turned it into a desktop app and added a [[knowledge-graph|knowledge graph]]. This repository is a lighter version of that app.

One question is still open: [[when-is-an-index-not-enough|when does a plain index stop being enough?]]
