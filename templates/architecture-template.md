# <Architecture name>

> One-sentence summary: what it does, for whom, and the business metric it moves.

| | |
|---|---|
| **Domain** | |
| **Patterns** | |
| **Complexity** | Low / Medium / High |
| **Builds on** | |

## 1. Context

The business problem, who has it, and what it costs today (time, money, risk). Keep it concrete.

## 2. Discovery questions

What I would ask before designing anything. Group by business, data, users, constraints.

## 3. Requirements

### Functional
- ...

### Non-functional

| Attribute | Target | Notes |
|-----------|--------|-------|
| Latency | | |
| Availability | | |
| Quality | | |
| Data residency | | |
| Cost | | |

## 4. Architecture

```mermaid
flowchart LR
    A["Component"] --> B["Component"]
```

### Components
Short walk through each component: responsibility, key design choices, technology options.

## 5. Key flows

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    U->>S: request
    S-->>U: response
```

## 6. Design decisions

| Decision | Choice | ADR |
|----------|--------|-----|
| | | [ADR-0001](adr/0001-...md) |

## 7. Security & compliance

- Threat model highlights
- Data protection (GDPR)
- EU AI Act classification and obligations
- Audit

## 8. Evaluation & observability

- Offline: datasets, metrics, CI gates
- Online: production signals, dashboards, alerts

## 9. Cost model

Cost drivers, a per-unit formula, and the levers to reduce it.

## 10. Failure modes

| Failure | How we detect it | Mitigation |
|---------|------------------|------------|
| | | |

## 11. Cloud mapping

| Capability | AWS | Azure | GCP | Open source |
|------------|-----|-------|-----|-------------|
| | | | | |

## 12. Delivery roadmap

| Phase | Scope | Exit criteria |
|-------|-------|---------------|
| MVP | | |
| Production | | |
| Scale | | |
