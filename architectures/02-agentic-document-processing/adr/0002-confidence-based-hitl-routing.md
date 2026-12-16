# ADR-0002: Route to human review by combined confidence signals and business risk

- **Status:** Accepted
- **Architecture:** [02 Agentic Contract & Document Processing](../README.md)

## Context

Reviewing everything removes most of the benefit. Reviewing nothing is unacceptable for legal documents. We need to decide **per document** whether a person must look at it, and which person.

LLM self-reported confidence ("confidence: 0.95") is poorly calibrated and can't be the basis of this decision. Token log-probabilities are not available from every provider and don't map cleanly to field correctness.

## Decision

Routing is a **deterministic policy** over measurable signals, not a model judgment:

**Confidence signals (per critical field)**
- Evidence grounded in document text (yes/no)
- Validation rules passed (yes/no)
- Two independent extraction passes agree (yes/no). The second pass uses a different model or prompt, and runs only for critical fields
- OCR quality above threshold for the evidence pages
- Historical accuracy of this field for this document type ≥ threshold (from the corrections store)

**Risk signals (per document)**
- Playbook result: any *needs legal* clause
- Contract value / annual spend above threshold
- Counterparty flagged (new, restricted, sanctioned list hit)
- Document type approved for automation (yes/no, decided by legal)

**Policy**
- **Straight-through:** type approved for automation AND all critical fields verified by all confidence signals AND no risk signal
- **Legal review:** any risk signal
- **Paralegal review:** everything else, with the uncertain fields highlighted

Thresholds and the list of automation-approved types are **configuration owned by legal ops**, changed only with eval evidence. A random sample of straight-through documents is still reviewed so automation quality is measured, not assumed.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| **Deterministic policy over combined signals** | Explainable to legal and auditors; each signal is measurable; tunable per type | More components; dual extraction adds cost on critical fields |
| Model self-reported confidence | Trivial to implement | Poorly calibrated; not auditable |
| Review everything | Lowest risk | Small efficiency gain; reviewers get "approval fatigue" and catch fewer errors |
| Random sampling only | Simple | Errors in unsampled documents go straight to systems of record |
| Separately trained confidence model | Potentially better calibrated | Needs a lot of labelled data; a later optimization, not a start |

## Consequences

- **Positive:** Every routing decision can be explained ("routed to review because liability cap evidence was not found"); legal stays in control of automation scope; automation grows as evidence accumulates.
- **Negative:** Straight-through rate starts low and grows over time, which has to be explained in the business case; the dual-pass increases model cost for critical fields.
- **Revisit when:** enough correction data exists to train and validate a calibrated confidence model that outperforms the rule-based policy.
