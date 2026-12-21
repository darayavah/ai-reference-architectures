# ADR-0002: Ground the agent by loading the whole guide into context, not by vector search

- **Status:** Accepted
- **Architecture:** [05 Self-Serve Multi-Tenant Guide SaaS](../README.md)

## Context

Each guide's chat agent must answer only from that guide's content and shared regional content. A guide is small: a few dozen blocks, a handful of recommendations and products. The default pattern for grounding an LLM is retrieval-augmented generation (RAG) with embeddings and a vector index, as in [architecture 01](../../01-enterprise-rag-assistant/).

RAG adds an embedding pipeline that must re-run on every content edit and translation, a vector index per tenant or a tenant filter on a shared one, and retrieval misses: a guest asks about "parking" and the block is titled "Arrival by car".

## Decision

1. On every chat request, load the guide's public content with plain SQL queries, filtered by property.
2. Compress it to fit a fixed budget: one-line summaries of information blocks (the full text is one tap away in the guide), item limits (15 blocks, 7 recommendations, 20 products, 3 regional items each), canonical language only.
3. Put this compact context in the **system prompt**, before the conversation, so the per-guide prefix is stable and cacheable by the provider.
4. Route detail questions to the guide's UI ("full details in the Info tab") instead of putting everything in context.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Context stuffing with summaries and limits** | No index to maintain; always in sync with content; no retrieval misses within the guide; cheap with a small model | Context size grows with the guide; needs limits and summarization |
| Vector search per guide | Scales to large content | Embedding pipeline on every edit and language; retrieval misses on small corpora; more moving parts for a solo operator |
| Fine-tuned model per tenant | None that matter here | Impossible to keep current; cost per tenant |
| Agent with a "search guide" tool | Model decides what to load | Extra round trip per turn; adds tool-use complexity for content that fits in context anyway |

## Consequences

- **Positive:** Edits are visible to the agent immediately; nothing to re-index; simpler to reason about what the agent knows.
- **Negative:** Per-turn input tokens are higher than with precise retrieval; long guides need smarter compression.
- **Revisit when:** typical guides exceed the context budget even after summarization, or tenants with large document collections (hotel groups) appear.
