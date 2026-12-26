Example source, a short summary of https://github.com/nashsu/llm_wiki

# LLM Wiki, the desktop app

LLM Wiki by nash_su is a cross-platform desktop app that implements Andrej Karpathy's LLM wiki pattern.

It ingests in two steps: the model first analyses a source, then writes pages that record which source they came from.

It builds a knowledge graph. The relevance of two pages combines four signals: direct links (weight 3), shared sources (weight 4), shared neighbours using the Adamic-Adar measure (weight 1.5) and page type (weight 1). Louvain community detection groups the pages into clusters. The graph then points out surprising connections and knowledge gaps.

It adds optional vector search, so retrieval can go beyond the index file. It also has a review queue for items that need human judgement.
