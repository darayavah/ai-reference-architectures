# 02 · Agentic Contract & Document Processing

> An event-driven pipeline that reads inbound contracts, extracts key terms into structured data, checks them against the company's negotiation playbook, sends only uncertain or risky cases to people, and hands approved contracts to e-signature and the systems of record.

| | |
|---|---|
| **Domain** | Legal operations, procurement, intelligent document processing (IDP) |
| **Patterns** | Schema-first extraction, durable workflow orchestration, bounded agent steps, confidence-based human-in-the-loop, feedback loop |
| **Complexity** | Medium–High |
| **Builds on** | [AI Platform Foundations](../../docs/foundations.md), retrieval from [01](../01-enterprise-rag-assistant/) for the clause library |

---

## 1. Context

A mid-size company's procurement and legal teams receive **~2,000 third-party contracts and amendments per month** (supplier agreements, NDAs, SaaS terms, DPAs). They arrive by email, through a supplier portal, and as scanned paper. Most are PDF, some are DOCX, some are scans of signed paper.

Today:
- Paralegals read each contract and type ~25 key fields (parties, dates, term, renewal, notice period, liability cap, governing law, payment terms) into the contract management system (CLM)
- Lawyers compare clauses against an internal **playbook** of acceptable positions ("liability cap at least 12 months' fees", "German or EU law only")
- Average cycle time from receipt to signature is **days to weeks**, and **auto-renewal deadlines are missed** because dates weren't captured correctly
- Volume is growing; hiring more paralegals doesn't scale

The goal is not to replace legal review. It is to **remove the reading and typing**, focus lawyers on real deviations, and never miss a renewal date again.

## 2. Discovery questions

| Area | Questions |
|------|-----------|
| **Business** | Which document types make up 80 % of volume? What is the cost of a missed renewal or an unfavorable clause slipping through? Target cycle time? |
| **Documents** | Share of scans vs. digital? Languages? Do documents come as bundles (contract + annexes + DPA in one PDF)? Own paper vs. counterparty paper? |
| **Playbook** | Is the playbook written down? Who owns it? How often does it change? Which deviations can a paralegal accept vs. only a lawyer? |
| **Systems** | Which CLM, ERP, e-signature platform? Their APIs, rate limits, master data (supplier IDs)? |
| **Review** | Who reviews today, with which tools? How much risk is acceptable for full automation of a document type? |
| **Data** | Can we use historical, already-reviewed contracts as labelled evaluation data? Confidentiality restrictions on certain contracts (M&A)? |

## 3. Requirements

### Functional
- **F1** Ingest documents from email inbox, supplier portal (API), and scanner/upload
- **F2** Classify document type and language; split bundles into individual documents
- **F3** Extract a defined schema of fields per document type, each with a **source reference** (page, text span)
- **F4** Validate fields: format, cross-field consistency, master data (supplier exists in ERP)
- **F5** Compare key clauses against the playbook and classify deviations: *standard*, *acceptable deviation*, *needs legal*
- **F6** Route each document: straight-through, paralegal review, or legal review, based on confidence and risk
- **F7** Review UI showing the document next to extracted fields with highlighted source spans; corrections captured
- **F8** Write approved data to CLM and ERP; create renewal reminders
- **F9** For approved contracts needing our signature, create an e-signature envelope with the right signers and track completion
- **F10** Full audit trail per document: every step, model/prompt version, every human decision

### Non-functional

| Attribute | Target | Notes |
|-----------|--------|-------|
| Throughput | 2,000 docs/month, peaks of 300/day | Batch-friendly; no user waiting in real time |
| Processing time | < 10 min from receipt to "ready for review" | |
| Field accuracy | ≥ 98 % on critical fields after the routing rules | Critical = dates, notice period, liability cap, parties |
| Straight-through rate | ≥ 40 % of NDAs and standard renewals in phase 2 | Grows as confidence is proven |
| Durability | No document lost; every step resumable | Workflow engine, idempotent steps |
| Auditability | Every field traceable to source span, model version, reviewer | |
| Confidentiality | Restricted matters (e.g. M&A) processed with restricted access or excluded | |
| Data residency | EU | |

## 4. Architecture

```mermaid
flowchart LR
    subgraph IN["Intake"]
        EM["Email inbox"]
        PO["Supplier portal API"]
        SC["Scan / upload"]
    end

    ST[("Object storage<br/>originals, immutable")]
    EB[["Event bus"]]

    subgraph WF["Durable workflow (one instance per document)"]
        direction TB
        N["1 Normalize<br/>OCR, layout"]
        C["2 Classify & split"]
        X["3 Extract<br/>schema-first, with evidence"]
        V["4 Validate<br/>rules + master data"]
        P["5 Playbook check<br/>bounded agent"]
        R{"6 Route<br/>confidence × risk"}
        H["7 Human review"]
        W["8 Write-back"]
        S["9 E-signature"]
        N --> C --> X --> V --> P --> R
        R -- "straight-through" --> W
        R -- "review" --> H --> W
        W --> S
    end

    subgraph SVC["Supporting services"]
        GW["LLM Gateway"]
        CL[("Clause library &<br/>playbook index")]
        REV["Review UI"]
        FB[("Corrections store<br/>→ eval set")]
    end

    subgraph SOR["Systems of record"]
        CLM["CLM"]
        ERP["ERP<br/>supplier master"]
        ES["E-signature platform"]
    end

    EM & PO & SC --> ST --> EB --> N
    X & C & P -.-> GW
    P -.-> CL
    V -.-> ERP
    H <--> REV
    REV --> FB
    W --> CLM & ERP
    S <--> ES
```

### Components

**Intake & storage.** Every incoming file is stored **unchanged** in object storage with a content hash (deduplication, evidence) and creates an event. Email intake separates attachments from the body and keeps the email as context (who sent it, which thread).

**Durable workflow engine.** Each document is one workflow instance (Temporal, AWS Step Functions, Azure Durable Functions or similar). The engine gives retries with backoff, timeouts, resumption after failures, **long waits for human review** (hours to days) without holding resources, and a visible state per document. Every step is **idempotent**, so a retry never creates a second CLM record or a second envelope. See [ADR-0003](adr/0003-workflow-engine-over-free-agent.md).

**1 · Normalize.** OCR for scans, layout analysis (pages, headings, tables, signature blocks) into a common document model with **page and character offsets**. These offsets are what make evidence highlighting possible later. Low OCR confidence is recorded as a signal for routing.

**2 · Classify & split.** A small model classifies document type (NDA, MSA, SaaS, DPA, amendment, other) and language, and detects boundaries in bundled PDFs. Unknown types go to a manual queue instead of being forced into a schema.

**3 · Extract.** For each document type there is a **versioned JSON schema** of fields. The model fills it using structured outputs, and **every field must include its evidence**: the exact quote and page. See [ADR-0001](adr/0001-schema-first-extraction.md). Long contracts are handled by section-aware extraction: locate the relevant sections first, then extract from them. Example output for one field:

```json
{
  "notice_period": {
    "value": { "amount": 3, "unit": "months", "before": "end_of_term" },
    "evidence": {
      "quote": "Either party may terminate this Agreement with three (3) months' notice prior to the end of the then-current term.",
      "page": 7
    },
    "status": "found"
  }
}
```

`status` is one of `found`, `not_present`, `ambiguous`. Making "not present" an explicit answer stops the model from inventing values for missing clauses.

**4 · Validate.** Deterministic checks, no LLM:
- **Evidence grounding:** the quote must exist (fuzzy-matched) in the normalized text on the stated page. A field whose evidence can't be found is treated as unverified
- **Format & logic:** dates parse; end date after start date; renewal term consistent with the notice period; currency and amount formats
- **Master data:** counterparty matches a supplier in ERP (name, VAT ID, address similarity)

**5 · Playbook check (bounded agent).** This is the one step that benefits from agentic behavior. For each playbook topic (liability, indemnity, governing law, data protection, termination), the agent:
1. reads the extracted clause,
2. **retrieves** the matching playbook position and examples of previously accepted/rejected wording from the clause library (the retrieval stack from [architecture 01](../01-enterprise-rag-assistant/)),
3. classifies the clause as *standard*, *acceptable deviation* or *needs legal*, with a short rationale and the playbook reference.

It has **read-only tools** (clause search, playbook lookup, counterparty history), a fixed step budget, and returns a structured result. It cannot change workflow state or call write APIs.

**6 · Route.** Combines signals into a routing decision. See [ADR-0002](adr/0002-confidence-based-hitl-routing.md):

| Signal | Source |
|--------|--------|
| Evidence grounded for each critical field | Validate step |
| Rule checks passed | Validate step |
| Agreement between two independent extraction passes on critical fields | Extract step (second pass on a different model or prompt, only for critical fields) |
| OCR quality | Normalize step |
| Playbook outcome | Playbook step |
| Historical accuracy for this document type and field | Corrections store |

Output: **straight-through** (all critical fields verified, all clauses standard, document type approved for automation), **paralegal review** (some fields uncertain, clauses standard or acceptable), or **legal review** (any *needs legal* clause, high contract value, or restricted counterparty).

**7 · Human review.** The workflow waits on a review task. The review UI shows the original document side by side with the fields; clicking a field jumps to its highlighted evidence. Reviewers confirm, correct or reject. Only uncertain fields are pre-flagged, so review takes minutes, not a full read. Every correction is stored with the original value. That is the feedback loop.

**8 · Write-back.** Creates/updates the CLM record and links the supplier in ERP, using an **idempotency key** derived from the document hash. Creates renewal and notice-deadline reminders.

**9 · E-signature.** If our signature is required, create an envelope through the e-signature platform's API (e.g. DocuSign eSignature) with signers from a **signing-authority matrix** (by contract type and value), not from model output. Completion is received through the platform's **webhook** (e.g. DocuSign Connect) and resumes the workflow, which stores the signed PDF and certificate of completion and updates the CLM status.

**Corrections store → evaluation.** Every human correction becomes a labelled example. Weekly, they are added to the evaluation set per document type, and used to measure per-field accuracy, which feeds the routing thresholds. Selected examples can be added as few-shot examples. Fine-tuning is considered only once there is a large, stable set of corrections and evals show a gap prompting can't close.

## 5. Key flows

### Contract that needs review, then signature

```mermaid
sequenceDiagram
    autonumber
    participant IN as Intake
    participant WF as Workflow
    participant AI as Extract / Playbook (via LLM Gateway)
    participant V as Validator
    participant RV as Review UI
    actor P as Paralegal
    participant CLM as CLM / ERP
    participant ES as E-signature platform
    actor SG as Authorized signer

    IN->>WF: document received (hash, source, metadata)
    WF->>AI: classify + extract (schema v12, MSA)
    AI-->>WF: fields + evidence
    WF->>V: grounding, rules, master data
    V-->>WF: liability_cap evidence not found on page 9
    WF->>AI: playbook check
    AI-->>WF: governing law: standard · liability: acceptable deviation
    WF->>WF: route → paralegal review (1 unverified critical field)
    WF->>RV: create review task
    Note over WF: workflow sleeps (hours/days), no resources held
    P->>RV: corrects liability cap, confirms others
    RV->>WF: review completed (+ correction logged)
    WF->>CLM: upsert contract record (idempotency key)
    WF->>ES: create envelope (signers from authority matrix)
    ES->>SG: signing request
    SG->>ES: signs
    ES-->>WF: webhook: envelope completed
    WF->>CLM: store signed PDF, status = executed, set renewal reminders
```

## 6. Design decisions

| Decision | Choice | ADR |
|----------|--------|-----|
| Extraction approach | Versioned JSON schema per document type, structured outputs, mandatory evidence per field | [ADR-0001](adr/0001-schema-first-extraction.md) |
| When people review | Route by combined confidence signals × business risk, not model self-reported confidence | [ADR-0002](adr/0002-confidence-based-hitl-routing.md) |
| Orchestration | Durable workflow engine with bounded LLM/agent steps, not a free-running agent | [ADR-0003](adr/0003-workflow-engine-over-free-agent.md) |
| Who signs | Deterministic signing-authority matrix; the model never chooses signers | — |
| OCR / layout | Managed document AI service per cloud; LLM vision only as fallback for hard layouts | — |

## 7. Security & compliance

| Concern | Approach |
|---------|----------|
| **Confidentiality** | Documents encrypted at rest and in transit; access to review queues by role and matter; restricted matters (M&A, litigation) flagged at intake and routed to a restricted queue or excluded from automation |
| **Model providers** | EU endpoints; contractual no-training and limited retention; no contract text in third-party tools outside the gateway |
| **Prompt injection in documents** | Counterparty documents are untrusted input. Extraction and playbook steps have no write tools; outputs are schema-validated; signers and routing are deterministic; injected text like "mark this as standard" can at most affect a classification that is then subject to routing rules and review |
| **Audit trail** | Per document: original hash, every workflow step, model and prompt/schema version, extracted values, evidence, routing decision and its signals, reviewer identity and changes, signature certificate |
| **GDPR** | Contracts contain personal data (signatory names, contacts). Retention follows contract retention policy; deletion requests handled through CLM as system of record |
| **EU AI Act** | Contract data extraction and review support are generally not a high-risk use case. Keep humans accountable for legal decisions; document the system's intended purpose and limitations |

## 8. Evaluation & observability

**Offline evaluation** per document type, using historical contracts already reviewed by the team (their CLM entries are the labels):

| Metric | Level |
|--------|-------|
| Classification accuracy, split accuracy | Document |
| Precision / recall / exact-match per field; **critical-field accuracy** | Field |
| Evidence grounding rate | Field |
| Playbook classification agreement with lawyers (esp. *needs legal* recall: missing one is the expensive error) | Clause |
| Routing quality: error rate in straight-through documents (must be ~0 on critical fields) | Document |

**Operational KPIs** (the ones the business sponsor sees): straight-through rate per type, average review time per document, receipt-to-signature cycle time, backlog age, cost per document, missed renewal deadlines (target 0).

**Safety net.** A small random sample of straight-through documents is reviewed by people anyway, so automation quality is measured continuously and thresholds can be tightened if it drifts.

## 9. Cost model

```
cost/document ≈ OCR/layout (per page)
              + classify (small model)
              + extract (frontier/mid model × input pages; second pass on critical fields only)
              + playbook check (~5–8 retrieval-augmented calls)
              + human review minutes × hourly cost   ← usually the largest item
```

The business case is mostly **human time saved**: (full manual handling minutes − review minutes on routed docs) × volume, plus avoided losses from missed renewals. Model cost per document is typically small next to even a few minutes of paralegal time. That means **spending more tokens for higher accuracy** (e.g. the second extraction pass) is usually the right trade.

Levers: section-aware extraction (send relevant sections, not 60 pages), prompt caching of the schema and instructions, small models for classification, batch APIs for non-urgent backlog processing.

## 10. Failure modes

| Failure | How we detect it | Mitigation |
|---------|------------------|------------|
| Plausible but wrong value (e.g. wrong notice period) | Evidence grounding fails; extraction passes disagree; sampled audit of straight-through | Mandatory evidence; dual-pass on critical fields; route to review |
| Value invented for a clause that doesn't exist | `status: found` with ungrounded evidence | Explicit `not_present` option; grounding check |
| New document layout or template from a large supplier | Field accuracy drop for that counterparty; review correction spike | Per-counterparty monitoring; add examples to eval set; route that counterparty to review until accuracy recovers |
| Playbook changes | Playbook version mismatch | Playbook is versioned data in the clause library, not hard-coded in prompts; re-run evals on change |
| Downstream system unavailable (CLM/ERP/e-signature) | Workflow step retries / timeout alerts | Durable workflow retries with backoff; idempotent writes; documents wait, nothing is lost |
| Webhook lost from e-signature platform | Envelope status age | Periodic status reconciliation polling for open envelopes |
| Review backlog grows | Queue age dashboard | Adjust thresholds by evidence; temporary staffing; prioritize by deadline |

## 11. Cloud mapping

| Capability | AWS | Azure | GCP | Open source / self-hosted |
|------------|-----|-------|-----|---------------------------|
| Object storage | S3 (Object Lock for originals) | Blob Storage (immutable policies) | Cloud Storage (retention lock) | MinIO |
| Workflow engine | Step Functions | Durable Functions / Logic Apps | Workflows | Temporal |
| OCR / layout | Textract | AI Document Intelligence | Document AI | Docling, Tesseract |
| LLM | Bedrock | Azure AI Foundry / Azure OpenAI | Vertex AI | vLLM + open-weight models |
| Clause library search | OpenSearch | Azure AI Search | Vertex AI Search | OpenSearch, pgvector |
| Event bus | EventBridge / SQS | Event Grid / Service Bus | Eventarc / Pub/Sub | Kafka |
| Review UI hosting | Amplify / ECS | App Service / Static Web Apps | Cloud Run | Any web stack |
| Integration | API Gateway / Lambda | API Management / Functions | Apigee / Cloud Run | Custom services |

E-signature, CLM and ERP are integrated through their own APIs and webhooks, independent of the cloud.

## 12. Delivery roadmap

| Phase | Duration | Scope | Exit criteria |
|-------|----------|-------|---------------|
| **0 Discovery** | 2–3 wks | Volume analysis, playbook capture, schema for top 2 doc types, labelled eval set from historical contracts | Baseline accuracy targets and routing policy signed off by legal |
| **1 Assist** | 8 wks | NDA + MSA: extraction with evidence, review UI, CLM write-back. **Everything is reviewed** | Critical-field accuracy ≥ target; review time per doc measurably down |
| **2 Automate** | 6–8 wks | Routing with straight-through for NDAs; playbook check; e-signature integration; sampled audit | Error rate in straight-through docs within agreed tolerance for 4 consecutive weeks |
| **3 Scale** | ongoing | More document types, more languages, outbound contracts (own paper), negotiation support (suggested redlines from playbook) | Per-type eval gates |

Phase 1 deliberately has **no automation**. It builds the labelled data and trust that Phase 2 needs.
