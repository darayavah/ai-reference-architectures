# 01 · Enterprise Knowledge Assistant (RAG)

> A conversational assistant that answers employee questions from internal knowledge sources, **with citations**, and only from documents the user is allowed to see. It cuts the time employees spend searching for information.

| | |
|---|---|
| **Domain** | Internal knowledge management, employee productivity |
| **Patterns** | Retrieval-augmented generation, hybrid search, reranking, permission-aware retrieval, evaluation gates |
| **Complexity** | Medium |
| **Builds on** | [AI Platform Foundations](../../docs/foundations.md) |

---

## 1. Context

A European manufacturer with ~5,000 employees keeps its knowledge across **SharePoint** (policies, HR, quality manuals), **Confluence** (engineering), **Jira** (support history) and **network file shares** (legacy specs, many of them scanned PDFs). Content is in German and English.

Symptoms:
- Employees spend a large part of their week searching for information, and often ask colleagues instead
- The intranet keyword search returns documents, not answers, and ranks outdated versions highly
- Subject-matter experts (HR, quality, IT) answer the same questions over and over
- A previous "chat with your documents" pilot was stopped because it **showed content from restricted HR documents** to users who had no access

The last point is the real design constraint. The assistant is only useful if people trust its answers, and it can only go live if the security team trusts that it respects permissions.

## 2. Discovery questions

| Area | Questions |
|------|-----------|
| **Business** | Which user groups and questions matter most? How is "time lost searching" measured today? What is the target, e.g. fewer tickets to HR/IT? |
| **Content** | Which sources, how many documents, how often do they change? How much is scanned or table-heavy? Are there duplicates and outdated versions? Who owns content quality? |
| **Permissions** | How are ACLs modeled per source (groups, sites, item-level)? Is there a central IdP? How fast must a revoked permission take effect? |
| **Users** | Where do people work: Teams, intranet, browser? Which languages? Mobile? |
| **Constraints** | Data residency? Approved model providers? Works council (Betriebsrat) involvement for anything that logs employee behavior? |
| **Success** | What would make this a failure in the eyes of the sponsor? |

## 3. Requirements

### Functional
- **F1** Answer natural-language questions in German and English using indexed sources
- **F2** Every factual statement links to the source passage (document, section, page)
- **F3** Results respect source permissions at document level, or item level where the source supports it
- **F4** Say "I couldn't find this" rather than guess when sources don't support an answer
- **F5** Multi-turn conversation with follow-up questions
- **F6** Users give feedback (helpful / not helpful + reason) on each answer
- **F7** Admins onboard new sources and see indexing health

### Non-functional

| Attribute | Target | Notes |
|-----------|--------|-------|
| Time to first token | p95 < 2 s | Streaming response |
| Full answer latency | p95 < 8 s | |
| Content freshness | < 15 min | From change in source to searchable |
| Permission revocation | < 5 min, or checked at query time | Driven by security review |
| Availability | 99.5 % business hours | Degrades to search-only if LLM unavailable |
| Groundedness | ≥ 95 % of answers fully supported by cited sources | On golden set, LLM-judge calibrated to human labels |
| Data residency | EU only | Model endpoints, index, logs |
| Scale | 5k users, ~1M chunks, ~20k queries/day peak | |

## 4. Architecture

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        SP["SharePoint"]
        CF["Confluence"]
        JI["Jira"]
        FS["File shares"]
    end

    subgraph ING["Ingestion pipeline (async)"]
        CON["Connectors<br/>change feeds + scheduled crawl"]
        Q1[["Ingestion queue"]]
        PAR["Parse & OCR<br/>layout-aware"]
        CHK["Chunk & enrich<br/>structure-aware, metadata"]
        EMB["Embed"]
        ACL["ACL sync<br/>principals per document"]
    end

    subgraph IDX["Retrieval store"]
        HS[("Hybrid index<br/>vector + BM25<br/>+ ACL metadata")]
        DS[("Document store<br/>full docs, versions")]
    end

    subgraph QRY["Query path (sync)"]
        UI["Teams app / Web UI"]
        API["Assistant API<br/>OIDC auth"]
        ORC["RAG orchestrator"]
        GRP["Group resolver<br/>IdP, cached"]
        RR["Reranker"]
    end

    subgraph PLAT["Platform"]
        GW["LLM Gateway"]
        GR["Guardrails"]
        OBS["Tracing & evals"]
    end

    IDP["Identity provider<br/>Entra ID / Okta"]

    SP & CF & JI & FS --> CON --> Q1 --> PAR --> CHK --> EMB --> HS
    CHK --> DS
    CON --> ACL --> HS

    UI --> API --> ORC
    API -.-> IDP
    ORC --> GRP -.-> IDP
    ORC -- "query + ACL filter" --> HS
    HS --> RR --> ORC
    ORC --> GR --> GW
    ORC -.-> OBS
```

### Components

**Connectors.** One per source type. They use incremental change APIs where available (Microsoft Graph delta queries, Confluence/Jira webhooks and CQL/JQL `lastModified` queries), plus a nightly reconciliation crawl to catch missed deletes. Each connector emits two kinds of event: **content changed** and **permissions changed**. These are handled separately so a permission change never waits behind a slow re-parse.

**Parse & OCR.** Layout-aware parsing keeps headings, lists and **tables**, because a naive text dump destroys meaning in quality manuals and specs. Scanned PDFs go through OCR. Output is a normalized document model (sections, tables, page numbers) that is independent of the source format.

**Chunk & enrich.** Chunking follows document structure (sections, list items, table rows grouped with their header), not fixed character counts. Target is ~300–600 tokens per chunk, with a **parent/child** link so retrieval can match a small precise chunk and then expand to its parent section for context. Each chunk is enriched with the document title, heading breadcrumb, source, language, last-modified date and owner. These fields feed filtering, ranking and the citation display.

**Embed.** A multilingual embedding model, chosen by retrieval metrics on a sample of *this* corpus in German and English. The embedding model version is stored on every chunk (see [Failure modes](#10-failure-modes): re-embedding).

**ACL sync.** Each chunk carries the list of principals (users/groups) allowed to read its source document, written as index metadata. Groups are stored as IDs, not expanded to users, so a group membership change doesn't force re-indexing. See [ADR-0002](adr/0002-enforce-permissions-at-retrieval.md).

**Hybrid index.** Vector search (semantic similarity) **combined with** BM25 keyword search. Keyword search catches part numbers, error codes, acronyms and names, which embeddings handle poorly. Results are merged with reciprocal rank fusion. See [ADR-0001](adr/0001-hybrid-retrieval-with-reranking.md).

**RAG orchestrator.** A stateless service that runs the query pipeline:
1. **Condense:** rewrite the follow-up question into a standalone query using the conversation history (small, fast model)
2. **Route:** decide between knowledge question, chit-chat, or out of scope. Out-of-scope requests get a fixed answer without retrieval
3. **Resolve identity:** get the user's transitive group memberships (cached for a few minutes)
4. **Retrieve:** hybrid search with the ACL filter applied **inside** the search query (pre-filter), top ~50 candidates
5. **Rerank:** cross-encoder reranker reorders the candidates, keeps the top ~8
6. **Assemble context:** de-duplicate, expand to parent sections within a token budget, attach stable citation IDs
7. **Generate:** frontier model with instructions to answer only from context, cite by ID, and say when the answer isn't there
8. **Verify:** check that every cited ID exists in the context; optionally run a groundedness check on high-stakes topics (HR, safety)
9. **Stream** the answer with rendered citations, and log the trace

**Group resolver.** Calls the IdP (e.g. Microsoft Graph `transitiveMemberOf`) and caches results per user for a short TTL. It is a security-critical component and has its own tests.

**Teams app / Web UI.** Meets users where they already work. Citations open the source document at the right section. Feedback buttons capture a reason code that feeds the evaluation set.

## 5. Key flows

### Answering a question

```mermaid
sequenceDiagram
    autonumber
    actor U as Employee
    participant API as Assistant API
    participant O as RAG Orchestrator
    participant IdP as Identity Provider
    participant S as Hybrid Index
    participant R as Reranker
    participant G as LLM Gateway

    U->>API: "How many days of parental leave do I get?" (OIDC token)
    API->>O: question + user id + conversation id
    O->>G: condense question with history (small model)
    G-->>O: standalone query
    O->>IdP: get transitive groups (cached)
    IdP-->>O: [g-all-staff, g-de-employees, ...]
    O->>S: hybrid search(query, filter: acl ∈ user principals)
    S-->>O: 50 candidate chunks (only permitted ones)
    O->>R: rerank(query, candidates)
    R-->>O: top 8 chunks
    O->>G: generate(system prompt, context with citation ids, question)
    G-->>O: streamed answer with [c3][c7] citations
    O->>O: verify citations exist in context
    O-->>U: streamed answer + citation links
    O--)O: async trace → observability & online eval sample
```

### Permission revoked

```mermaid
sequenceDiagram
    participant SRC as SharePoint
    participant C as Connector
    participant A as ACL Sync
    participant S as Hybrid Index

    SRC->>C: change notification (permissions on site X changed)
    C->>A: permission-changed event (doc ids)
    A->>SRC: fetch current ACL for affected docs
    A->>S: update acl metadata on all chunks of those docs
    Note over S: Next query is filtered with new ACL.<br/>No re-parse or re-embed needed.
```

## 6. Design decisions

| Decision | Choice | ADR |
|----------|--------|-----|
| Retrieval approach | Hybrid (vector + BM25) with cross-encoder reranking | [ADR-0001](adr/0001-hybrid-retrieval-with-reranking.md) |
| Where permissions are enforced | Pre-filter in the index, using principal IDs synced from sources | [ADR-0002](adr/0002-enforce-permissions-at-retrieval.md) |
| How quality is controlled | Golden set + automated evals as a CI gate on every config change | [ADR-0003](adr/0003-evaluation-gates-in-ci.md) |
| RAG vs. fine-tuning | RAG. Knowledge changes daily, needs citations and per-user permissions, none of which fine-tuning provides | — |
| Framework | Thin orchestration code over SDKs; frameworks used for parts (connectors, parsers) not the core loop | — |

## 7. Security & compliance

**Threat model highlights**

| Threat | Mitigation |
|--------|------------|
| User sees content they lack access to | ACL pre-filter in index; permission-change events processed with priority; nightly ACL reconciliation; automated tests with "canary" restricted documents that must never be retrieved by test users |
| Indirect prompt injection via indexed documents | Retrieved text is wrapped and labelled as untrusted data; **the assistant has no tools and no write access**, so injected instructions can't cause actions; output guardrails check for links/content not in sources |
| Sensitive data in logs | PII redaction before traces are stored; trace access restricted to platform team; retention aligned to policy (e.g. 30 days) |
| Data leaves the EU | EU-region model endpoints with no-training and zero/limited data retention terms; index and logs in EU |
| Over-trust in answers | Citations on every answer; UI states that the assistant can make mistakes; high-stakes domains (HR, safety) link to the owning team |

**GDPR.** Purpose limitation (answering work questions). A DPIA because employee data is processed. Deletion in a source propagates to the index within the freshness SLA; the nightly reconciliation catches missed deletes. Conversation logs are personal data and get a defined retention period and access controls.

**Works council.** Query logs could be used to monitor employees. Agree on a works agreement (Betriebsvereinbarung) that rules out performance monitoring and allows only aggregated or pseudonymized analytics.

**EU AI Act.** An internal knowledge assistant is generally not a high-risk use case. The transparency obligation applies: users must know they are interacting with an AI system. If the use extends into high-risk areas (e.g. HR decisions about individuals), the classification must be reassessed.

## 8. Evaluation & observability

**Golden set.** 300–500 questions built with SMEs from each domain. Each has the expected source document(s) and a reference answer. It includes:
- questions with **no answer** in the corpus (tests refusal)
- questions only answerable from **restricted** documents, run as users with and without access (tests permissions)
- German, English and mixed-language questions
- questions that depend on **tables** and **part numbers**

Synthetic questions generated from documents add coverage, but are reviewed before they are added.

**Offline metrics** (per [ADR-0003](adr/0003-evaluation-gates-in-ci.md))

| Stage | Metric |
|-------|--------|
| Retrieval | Recall@k, MRR / nDCG on expected sources |
| Generation | Groundedness (claims supported by context), answer relevance, citation precision |
| Behavior | Correct refusal rate, permission-leak count (must be 0) |
| Ops | Latency per stage, tokens and cost per query |

**Online signals.** Feedback rate and reason codes, citation click-through, "no answer" rate per topic (reveals **content gaps**, which go back to content owners), reformulation rate (user asks again in different words), and sampled LLM-judge scores on live traffic.

**Dashboards for the business.** Top unanswered topics, questions deflected from HR/IT tickets, adoption by department.

## 9. Cost model

Per query:

```
cost/query ≈ condense call (small model, ~1k tokens)
           + generation (frontier model: ~4–8k input tokens context, ~400 output tokens)
           + rerank (50 candidates)
           + search (amortized index cost)
```

Monthly cost ≈ queries/month × cost/query + index hosting + ingestion (parsing/OCR/embedding, mostly one-off + deltas).

Generation input tokens usually dominate. **Levers**, in order of impact:
1. **Tighter context:** good reranking lets you send 5–8 chunks instead of 20
2. **Prompt caching** for the static system prompt and instructions
3. **Model routing:** small model for condense/route, frontier only for generation; try a mid-tier model for generation and keep it if evals hold
4. **Answer caching** for very frequent questions. The cache key **must include the user's permission scope**, otherwise the cache becomes a permission bypass
5. **Ingestion:** run OCR only on documents that need it; re-embed only changed chunks

## 10. Failure modes

| Failure | How we detect it | Mitigation |
|---------|------------------|------------|
| Retrieval misses the right document | Low recall@k in evals; "not helpful – wrong source" feedback | Hybrid search, reranking, chunking review for affected doc types, query rewriting |
| Answer not supported by sources | Groundedness judge on sampled traffic | Stricter prompt, smaller context, groundedness check before release on high-stakes topics |
| Stale ACLs | Canary documents; ACL reconciliation diff report | Priority queue for permission events; nightly full reconciliation; alert on sync lag |
| Outdated document version wins | Feedback; duplicate detection report | Version-aware indexing (latest only by default); boost recency; flag duplicates to content owners |
| LLM provider outage or throttling | Gateway error/fallback metrics | Gateway fails over to secondary model/region; if all fail, UI shows search results without a generated answer |
| Embedding model changed / deprecated | Version mismatch check | Versioned indexes; re-embed into a new index, run evals, switch the alias (blue/green) |
| Cost spike | Cost per query and per user dashboards; budget alerts | Gateway quotas; rate limiting per user; investigate prompt/context growth |

## 11. Cloud mapping

| Capability | AWS | Azure | GCP | Open source / self-hosted |
|------------|-----|-------|-----|---------------------------|
| LLM | Amazon Bedrock | Azure AI Foundry / Azure OpenAI | Vertex AI | vLLM + open-weight models |
| Embeddings | Bedrock embedding models | Azure OpenAI embeddings | Vertex AI embeddings | Multilingual models via TEI |
| Hybrid search | Amazon OpenSearch Service | Azure AI Search | Vertex AI Search / AlloyDB (pgvector) | OpenSearch, Qdrant, Weaviate, Postgres + pgvector |
| Reranking | Bedrock rerank models | Azure AI Search semantic ranker | Vertex AI ranking API | Cross-encoder rerankers |
| Parsing / OCR | Amazon Textract | Azure AI Document Intelligence | Document AI | Docling, Unstructured, Tesseract |
| Connectors | Amazon Q Business connectors / custom | Graph connectors / custom | Vertex AI Search connectors / custom | Custom on source APIs |
| Queue | SQS | Service Bus | Pub/Sub | Kafka, RabbitMQ |
| Compute | ECS / Lambda | Container Apps / Functions | Cloud Run | Kubernetes |
| Identity | IAM Identity Center + external IdP | Entra ID | Cloud Identity + external IdP | Keycloak |
| Observability | CloudWatch, X-Ray | Application Insights | Cloud Trace / Logging | Langfuse, Phoenix, OpenTelemetry |

**Packaged alternative.** Microsoft 365 Copilot, Amazon Q Business, Google Agentspace and Glean cover a large part of this out of the box. They are the right answer when sources are mostly within one ecosystem and customization needs are low. This custom architecture is justified when you need control over retrieval quality, mixed or legacy sources, specific UX/integration, model choice, or cost at scale. **I'd evaluate the packaged option first in discovery.**

## 12. Delivery roadmap

| Phase | Duration | Scope | Exit criteria |
|-------|----------|-------|---------------|
| **0 Discovery** | 2–3 wks | Use-case ranking, source and ACL analysis, build-vs-buy, golden set v0 (100 Qs) | Signed-off scope, success metrics, security approach agreed |
| **1 MVP** | 6–8 wks | 1–2 sources (e.g. HR SharePoint + IT Confluence), web UI, full ACL enforcement, evals in CI | Groundedness and recall targets met; 0 permission leaks; pilot group of ~100 users |
| **2 Production** | 8–10 wks | All sources, Teams app, observability dashboards, feedback loop to content owners | Pilot KPIs met; security and works council sign-off; runbooks |
| **3 Extend** | ongoing | Multi-hop / agentic retrieval, structured data (text-to-SQL over reporting DBs), exposed as a tool to other agents ([architecture 03](../03-agentic-customer-support/)) | Per-feature eval gates |
