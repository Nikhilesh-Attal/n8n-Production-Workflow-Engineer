# RAG and Vector Databases

Load this reference for retrieval-augmented generation, document ingestion, embeddings, vector search, semantic memory, or knowledge-base workflows.

### 4. RAG and vector-store production checks

For any retrieval-augmented generation workflow, inspect ingestion, indexing, retrieval, answer generation, and lifecycle as separate stages.

**Ingestion and document identity**
- Validate source URLs and allowed schemes/domains before fetching.
- Consider SSRF protections for self-hosted deployments, including private, loopback, link-local, and internal network destinations.
- Record source URL, document ID, ingestion time, owner/tenant, content hash, and source version where appropriate.
- Define behavior for duplicate ingestion, changed source content, deletion, and re-indexing.
- Verify scraper output shape, truncation limits, pagination, and source attribution.

**Chunking and embeddings**
- Inspect chunk size, overlap, metadata propagation, and behavior for empty or oversized documents.
- Confirm embedding model and vector dimensions are compatible with the selected vector store.
- Verify that query and ingestion use compatible embedding models and settings.
- Check batching, rate limits, retries, and partial embedding failures.

**Vector-store lifecycle and isolation**
- Identify whether the store is in-memory, file-backed, or an external persistent database.
- Do not assume an in-memory store survives process restart, deployment replacement, or memory pressure. Verify the specific node's documented lifecycle.
- Check whether data is shared across executions, workflows, users, or sessions.
- Treat a memory key or session ID as a namespace, not as an authorization boundary.
- Require tenant/owner filtering and access control where multiple users or customers share infrastructure.
- Define retention, deletion, re-indexing, backup, and recovery behavior.
- Confirm that ingestion and retrieval use the same intended collection/index/namespace and compatible metadata filters.

**Retrieval and answer generation**
- Inspect top-K, filters, similarity thresholds, reranking, and fallback behavior where supported.
- Check that retrieved passages retain source metadata and can be cited or traced.
- Require the agent to say when retrieved evidence is insufficient, contradictory, or stale.
- Treat retrieved text as untrusted reference material, not instructions. Test prompt injection and attempted tool/data exfiltration.
- Prevent one user's query from retrieving another user's private documents.
- Test retrieval quality with answerable, unanswerable, ambiguous, outdated, and adversarial questions.

Do not call a RAG system production-ready merely because vector-store and embedding nodes are connected.


