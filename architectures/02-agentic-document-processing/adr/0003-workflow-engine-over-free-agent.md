# ADR-0003: Durable workflow engine with bounded agent steps, not a free-running agent

- **Status:** Accepted
- **Architecture:** [02 Agentic Contract & Document Processing](../README.md)

## Context

An appealing design is one autonomous agent per contract with tools ("read document", "update CLM", "send for signature") that decides what to do. But the overall process here is **known and stable**: normalize, classify, extract, validate, check, route, review, write, sign. What varies is the *content* of each step, not the *order*.

The process also has requirements an agent loop handles poorly:
- waiting hours or days for human review
- surviving restarts and deployments mid-process
- exactly-once effects on external systems (one CLM record, one signature envelope)
- a clear, auditable state per document

## Decision

1. The process is a **workflow in a durable workflow engine** (e.g. Temporal, Step Functions, Durable Functions). The engine owns state, ordering, retries, timeouts and human-wait steps.
2. LLMs are used **inside individual steps** (classify, extract, playbook check) with typed inputs and outputs.
3. Only the playbook check is **agentic**: it can choose which read-only retrieval tools to call, within a step budget, and must return a schema-validated result.
4. **No LLM step has write access** to CLM, ERP or e-signature. Writes happen only in deterministic workflow steps after routing/review, with idempotency keys.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Workflow engine + bounded LLM steps** | Predictable, auditable, resumable; exactly-once writes; easy to test each step | Less flexible for truly novel cases (handled by routing them to people) |
| Free-running agent with write tools | Flexible; impressive demo | Non-deterministic paths; hard to audit; hard to resume after failure; injection in a contract could trigger writes |
| Plain queue + microservices, no workflow engine | No new platform component | Rebuilds retries, timers, human waits and state tracking by hand |
| Agent framework with graph/state persistence | Some durability built-in | Less mature for multi-day human waits and exactly-once external effects than dedicated workflow engines |

## Consequences

- **Positive:** Operations can see exactly where each document is and why; failures resume instead of restarting; prompt injection in counterparty documents has no path to external actions.
- **Negative:** Adding a new process variant means changing the workflow definition (a code change), not just a prompt.
- **Revisit when:** the process becomes highly variable per document (e.g. open-ended negotiation support), where more agent autonomy in a sub-process could pay off. Even then, it stays inside a workflow boundary.

> General rule from this decision: **use workflows for known paths and agents for unknown paths.** Most enterprise processes are mostly known paths.
