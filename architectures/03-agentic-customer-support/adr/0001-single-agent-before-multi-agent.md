# ADR-0001: Start with a single agent and scoped tool sets; add specialist agents only on evidence

- **Status:** Accepted
- **Architecture:** [03 Agentic Customer Support](../README.md)

## Context

Multi-agent designs (a supervisor routing to an "orders agent", "billing agent", "returns agent", and so on) are popular and map nicely onto org charts. But each extra agent adds model calls (latency and cost), hand-offs between agents where context gets lost, more prompts to maintain and evaluate, and harder debugging, because a failure can sit in the routing, the sub-agent, or the hand-off between them.

The tier-1 intents in scope are related (an order question often turns into a return, then a refund) and share most of their context.

## Decision

1. Build **one support agent** with a clear system prompt and a tool-use loop.
2. A lightweight **triage step** (small model) selects the **tool set** for the conversation based on intent, so the agent only sees relevant tools (typically 5–10, not 40).
3. If the conversation changes topic, the tool set can be widened within the same agent.
4. Split out a **specialist agent** only when evaluation shows that a domain:
   - needs substantially different instructions that hurt other intents when combined, or
   - needs a different model (e.g. stronger reasoning for billing disputes), or
   - is owned and changed by a separate team at a different pace.
5. If specialists are added, they are called **as tools** by the main agent (agent-as-tool), returning structured results, so the conversation and responsibility stay with one agent.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Single agent + scoped tools** | Lowest latency and cost; one context, no hand-off loss; easiest to evaluate and debug | Prompt can grow as intents are added; needs discipline on tool design |
| Supervisor + specialist agents from day one | Clear separation; parallel team ownership | More calls per turn; context loss at hand-offs; more to evaluate; complexity before it's needed |
| Peer-to-peer agent network | Flexible | Hard to predict, test and audit; unclear accountability per conversation |
| Deterministic intent router to separate bots | Simple and predictable | Breaks on multi-intent conversations; customer gets "transferred" between bots |

## Consequences

- **Positive:** Faster to build and evaluate; better customer experience on multi-intent conversations; lower cost per turn.
- **Negative:** Requires monitoring prompt size and per-intent quality as scope grows.
- **Revisit when:** per-intent evals show interference between intents, a domain needs a different model, or team ownership demands separate deployment.
