# ADR-0003: Golden-set evaluation as a CI gate for every configuration change

- **Status:** Accepted
- **Architecture:** [01 Enterprise Knowledge Assistant](../README.md)

## Context

Answer quality depends on many settings that change often: prompts, chunking, embedding model, retrieval k-values, reranker, generation model, model version updates from the provider. A change that improves one type of question can quietly break another. Without systematic evaluation, quality is judged by the last few questions someone tried by hand.

## Decision

1. Maintain a **versioned golden set** (300–500 questions) with expected sources and reference answers, built with SMEs, covering languages, tables, identifiers, no-answer questions, and permission scenarios.
2. Treat the whole pipeline as one **configuration** (prompts + models + retrieval parameters), versioned in the prompt/config registry.
3. On every configuration change, CI runs the golden set and computes retrieval metrics (recall@k, MRR), generation metrics (groundedness, relevance, citation precision via LLM-judge), behavior metrics (refusal correctness, **permission leaks**), latency and cost.
4. **Gate:** the change merges only if no metric falls below threshold and none regresses beyond tolerance against the current production configuration. Any permission leak fails the build.
5. The LLM judge is **calibrated** against ~100 human-labelled answers and recalibrated when the judge model changes.
6. Production feedback marked "not helpful" is triaged weekly; real failure cases are added to the golden set.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Automated golden-set gate in CI** | Catches regressions before users do; makes model upgrades safe and fast | Building and maintaining the set takes SME time; judge cost per run |
| Manual spot checks before release | Cheap to start | Not repeatable; misses regressions; doesn't scale with change frequency |
| Online A/B tests only | Real user signal | Users see regressions first; slow; feedback is sparse |
| Reference-free metrics only | No labelling effort | Can't measure retrieval recall or catch wrong-but-fluent answers |

## Consequences

- **Positive:** Teams can change prompts and models confidently; provider model updates become routine; quality discussions use data.
- **Negative:** SME time for the golden set is a real project cost and must be planned in Phase 0; eval runs add CI time and token cost.
- **Revisit when:** the golden set stops reflecting real traffic (check coverage against production topic clusters quarterly).
