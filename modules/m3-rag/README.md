# M3 · Production RAG — flagship (BUILD deep, 2 days)

**Add deps:** `uv add langchain sentence-transformers pgvector ragas`
(or skip torch: use OpenAI `text-embedding-3-small` instead of sentence-transformers).

**Learn:** ingestion/loaders · chunking · embeddings · **pgvector** indexing ·
semantic + hybrid retrieval · re-ranking · **evaluation** (Ragas / hit-rate).

**Artifact:** a RAG service that ingests docs and answers questions, with a
**measured retrieval-quality number** (e.g. hit-rate@5) printed by an eval script.

**Done when:** you can state "retrieval hit-rate = X%" and show the eval that produced it.
