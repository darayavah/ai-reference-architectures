# ADR-0001: Hybrid retrieval with cross-encoder reranking

- **Status:** Accepted
- **Architecture:** [01 Enterprise Knowledge Assistant](../README.md)

## Context

The corpus mixes prose (policies, how-tos) with highly specific identifiers: part numbers, error codes, product names, internal acronyms, Jira keys. It is in German and English.

Pure vector search handles paraphrase and cross-language matching well, but often misses exact tokens like `ERR-4471` or `PN 3304-B`, because embeddings blur them. Pure keyword search handles those well but fails on paraphrased questions ("how much time off when I have a baby" vs. "parental leave entitlement").

Answer quality depends on what ends up in the context window. Sending more chunks to make up for weak ranking raises cost and latency, and lowers groundedness.

## Decision

1. Run **vector and BM25 search in parallel** in the same index, both with the ACL pre-filter.
2. Merge the results with **reciprocal rank fusion (RRF)**, taking ~50 candidates.
3. **Rerank** the candidates with a multilingual cross-encoder and keep the top ~8 for the context.
4. Tune k-values and the final context size against the golden set, not by intuition.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Hybrid + rerank** | Handles both semantic and exact-match queries; small, precise context | Extra reranking latency (~100–300 ms) and cost; more parts to tune |
| Vector only | Simplest; good on paraphrase | Misses identifiers and rare terms. This is a known failure on technical corpora |
| Keyword only | Cheap, predictable, explainable | Poor on natural-language and cross-language questions |
| Vector + large context (no rerank) | No reranker to run | More tokens per query, slower, more distraction for the model, lower groundedness |
| LLM-based reranking | Highest flexibility | Much slower and more expensive than a cross-encoder at this volume |

## Consequences

- **Positive:** Better recall on identifier-heavy queries; smaller context lowers generation cost and latency; retrieval quality can be measured and tuned per stage.
- **Negative:** Two scoring systems and a reranker to monitor; RRF and k-values need tuning per corpus.
- **Revisit when:** evals show reranking adds no measurable recall/groundedness, or latency budgets tighten so much that a single-stage approach is needed.
