# ADR-0003: Action risk tiers enforced by a policy engine, with customer-scoped identity

- **Status:** Accepted
- **Architecture:** [03 Agentic Customer Support](../README.md)

## Context

The agent can move money and change orders. LLMs can be manipulated (prompt injection, social engineering) and can make mistakes (wrong order, wrong amount). Business rules (refund limits, return windows, goodwill rules) change regularly and are owned by customer service and finance, not by engineers writing prompts.

Rules in a system prompt ("never refund more than €100") are guidance, not enforcement. A safe design must hold **even when the model is wrong or compromised**.

## Decision

**1. Every tool action has a risk tier**

| Tier | Definition | Control |
|------|------------|---------|
| 0 · Read | No state change | Customer scope only |
| 1 · Reversible write | State change that can be undone at no cost | Policy check |
| 2 · Financial / hard to undo | Money movement, changes after dispatch, anything costly to reverse | Policy check + dry-run + explicit customer confirmation + amount limits + risk score; above limit → human approval |
| 3 · Not automated | Legal, account closure, disputes, anything without a defined tool | Hand-off only |

**2. A policy engine decides.** Write tools call a policy engine (OPA/Rego or Cedar) with action, customer, session verification level, amount, order state and risk score. Policies are versioned code with unit tests, owned by business ops with engineering review. The policy engine **fails closed**.

**3. The agent acts with the customer's identity.** Tool calls carry a token obtained by **OAuth token exchange** for the authenticated customer. Backends enforce that scope. The agent runtime has no credentials that could access another customer's data.

**4. Confirmation is bound to the action.** The dry-run returns a confirmation ID tied to the exact parameters (order, items, amount). Execution must present that ID; changed parameters need a new confirmation.

**5. Everything is audited.** Each decision is logged with policy version, inputs and outcome.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Risk tiers + policy engine + scoped identity** | Holds even if the model is manipulated; business owns rules; testable and auditable | Policy engine to run; token exchange needs IdP and backend support |
| Rules in the system prompt | No extra components | Not enforcement; bypassable through injection or model error |
| Hard-coded checks inside each tool | Enforced in code | Rules scattered across services; business can't own or review them; inconsistent |
| Human approval for every write | Safest | Removes most of the automation value; reviewer fatigue |
| Agent uses a privileged service account | Easy integration | One injection can access any customer's data. Unacceptable |

## Consequences

- **Positive:** Security and finance can review and test exactly what the agent may do; limits change without prompt changes or redeployments; a compromised conversation can't exceed one customer's scope and the configured limits.
- **Negative:** Backends without on-behalf-of support need an adapter that enforces customer scope; policy authoring needs tooling and training for business owners.
- **Revisit when:** limits and tiers have proven stable and fraud data supports raising automation limits for low-risk customer segments.
