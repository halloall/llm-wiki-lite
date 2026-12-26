Example source, a short summary of https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

# The LLM wiki pattern

Andrej Karpathy describes a way to build a personal knowledge base with a language model.

Most tools use retrieval-augmented generation (RAG). They find relevant chunks of your documents each time you ask, so nothing accumulates. A question that needs five documents has to be pieced together from scratch every time.

The alternative is a persistent wiki. The model reads each new source once and works it into a set of linked Markdown pages: it updates pages, notes contradictions and revises the synthesis. Knowledge is compiled once and kept current.

There are three layers: raw sources, which never change; the wiki, which the model writes; and the schema, a file such as CLAUDE.md or AGENTS.md that tells the model how to work.

There are three operations. Ingest works a new source into the wiki, often touching 10 to 15 pages. Query answers a question from the wiki, and good answers can be saved as new pages. Lint checks for contradictions, stale claims, orphan pages and missing links.

An index file listing every page works well at moderate scale, around 100 sources and hundreds of pages, without embedding-based search.

People abandon wikis because upkeep grows faster than value. A model does the upkeep at close to no cost. The idea is related to Vannevar Bush's Memex (1945), a private knowledge store with trails between documents. Bush could not solve who does the maintenance.
