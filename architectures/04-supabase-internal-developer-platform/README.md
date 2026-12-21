# 04 · Supabase as an Internal Developer Platform, with Governance

> A self-service platform that lets many teams start Supabase projects in minutes and take the good ones to production, with **ownership, identity, policy, audit and spend controls** built in rather than added later. The aim is governance without walls: the safe path is also the fastest one.

| | |
|---|---|
| **Domain** | Platform engineering, developer experience, cloud governance |
| **Patterns** | Golden-path templates, org-per-tier topology, project registry, policy-as-code drift detection, migrations-only path to production, preview and persistent branches, showback, experiment-to-production graduation |
| **Complexity** | Medium (the technology is simple; the operating model is the work) |
| **Builds on** | Supabase organizations, projects, branching, Management API, CLI, Security Advisor, audit logs |
| **Status** | Concept architecture. It transfers a governance model I have run on an enterprise low-code platform (self-service project registration, environment requests, data-loss-prevention policies, DEV/TEST/PROD pipelines) to Supabase. |

---

## 1. Context

A company with **30-150 product teams** has adopted Supabase bottom-up. It started with a few internal tools and hackathon prototypes. A year later the picture looks like this:

- Dozens of projects spread across personal accounts and three organizations, some paid with personal credit cards
- Nobody can say which projects hold customer data, or who owns a project after its creator leaves
- Some tables are exposed through the API with row-level security (RLS) disabled; a service-role key ended up in a frontend bundle once
- Schema changes are made in the dashboard SQL editor in production and are not in Git
- Spend is one invoice per organization; finance can't attribute it to teams
- Promising prototypes stall because "making it production-ready" is undefined, so they either die or go live without review

Security wants to ban new projects until there is a process. Engineering leadership wants to keep the speed that made Supabase attractive.

**Goal:** keep self-service (a new sandbox in minutes, no ticket), and make every project **owned, classified, policy-checked, audited and attributed**, with a clear path from experiment to production.

## 2. Discovery questions

| Area | Questions |
|------|-----------|
| **Inventory** | How many organizations and projects exist, under which accounts? Which are active, paused, abandoned? |
| **Data** | Which projects hold personal, customer or regulated data? Is there a data classification scheme to reuse? |
| **Identity** | Which identity provider? Are teams and roles already modelled as groups? Is SSO mandatory for production tooling? |
| **Delivery** | Is there a standard Git host and CI? Do teams already use migrations, or the dashboard? |
| **Risk appetite** | What must never happen (production data in a sandbox, public bucket with personal data)? What is acceptable in a sandbox? |
| **Money** | Who pays: central platform budget, chargeback, or showback first? What monthly variance is acceptable before someone is alerted? |
| **Operations** | Who is on call for a production project: the team or a platform group? What is the support model for sandboxes (none)? |

## 3. Requirements

### Functional
- **F1 Self-service request:** a developer requests a project with owner, co-owner, team, cost center, data classification and tier (sandbox, internal, production). Sandboxes are approved automatically.
- **F2 Automated provisioning:** the platform creates the project in the right organization and region, applies naming, baseline settings and a repo from the golden-path template, and invites the owners.
- **F3 Environments:** production-track projects get preview branches per pull request, a persistent staging branch and the production project. Sandboxes are a single project with no production data.
- **F4 Policy gates in CI:** migrations must enable RLS on every table in exposed schemas; Security Advisor findings above a threshold fail the build; secrets scanning blocks service-role keys in client code.
- **F5 Drift detection:** a scheduled job compares every project's live configuration with policy and the registry (RLS off, SSL enforcement off, unknown members, no owner) and opens findings with an owner and a due date.
- **F6 Ownership lifecycle:** every project has two named owners. Leavers trigger re-assignment. Idle sandboxes are paused after a warning and deleted after a retention period.
- **F7 Audit:** platform actions (who created, changed, granted) are traceable; governance decisions (approvals, exceptions) are recorded in the platform's own append-only log.
- **F8 Spend visibility:** usage is attributed to project, team and cost center; budget alerts per team; hard limits where the platform supports them.
- **F9 Graduation:** a sandbox becomes a production service through a defined checklist (classification review, RLS tests, backups, on-call owner, SSO) and a re-provisioned production project.
- **F10 AI and coding agents:** agents can work on branches; production access for agents is read-only and scoped to one project.

### Non-functional

| Attribute | Target | Notes |
|-----------|--------|-------|
| Time to first sandbox | < 10 minutes, no ticket | The metric that keeps teams on the paved road |
| Time to production (graduation) | < 2 weeks from request | Measured from graduation request to first production deploy |
| Projects with two active owners | 100 % of production, ≥ 95 % of sandboxes | Checked daily |
| Exposed tables without RLS in production | 0 | Gate in CI plus daily drift scan |
| Schema changes outside migrations in production | 0 | Detected by schema diff against migration history |
| Spend attributed to a cost center | ≥ 98 % | Unattributed spend is a finding |
| Critical finding time to fix | 5 working days | Escalates to team lead, then platform owner |

## 4. Architecture

```mermaid
flowchart LR
    DEV["Developer"]
    IDP["Identity provider<br/>groups → roles"]

    subgraph PORTAL["Developer portal"]
        UI["Self-service UI<br/>request · own · graduate"]
        REG[("Project registry<br/>Postgres + RLS")]
    end

    subgraph CP["Platform control plane"]
        PROV["Provisioner<br/>Management API"]
        POL["Policy engine<br/>policy-as-code"]
        SCAN["Drift scanner<br/>scheduled"]
        COST["Usage collector<br/>showback · budgets"]
        LOG[("Governance event log<br/>append-only")]
    end

    subgraph GIT["Git host + CI"]
        TPL["Golden-path template<br/>migrations · tests · config"]
        CI["CI gates<br/>lint · RLS tests · advisors · secrets"]
    end

    subgraph SB["Supabase"]
        ORG1["Sandbox org<br/>spend cap on"]
        ORG2["Production org<br/>SSO · project-scoped roles · audit logs"]
        BR["Preview + persistent branches"]
    end

    SIEM["SIEM / log platform"]
    FIN["Finance"]

    DEV --> UI
    IDP -. "SSO, group sync" .-> UI & ORG2
    UI <--> REG
    UI --> PROV
    PROV --> ORG1 & ORG2
    PROV --> TPL
    TPL --> CI --> BR --> ORG2
    POL -.-> CI & SCAN
    SCAN -- "read config, advisors" --> ORG1 & ORG2
    SCAN --> REG
    COST -- "usage" --> ORG1 & ORG2
    COST --> REG
    COST -.-> FIN
    PROV & SCAN & UI --> LOG
    ORG2 -. "log drains" .-> SIEM
    LOG -.-> SIEM
```

### Components

**Developer portal.** The front door. A developer signs in with SSO, requests a project, sees everything they own with its findings, spend and lifecycle state, and requests role changes or graduation. The portal is itself a small Supabase app; the registry is its database. It never holds Supabase credentials in the browser: every platform action goes through the control plane.

**Project registry.** The source of truth for *what should exist*: project ref, organization, tier, data classification, owners, team, cost center, lifecycle state, environments. Supabase knows what exists; the registry knows why it exists and who answers for it. Everything else (drift, spend, audit) is a comparison between the two.

**Organization topology.** Plan, spend cap, SSO and audit-log retention are **organization-level** settings in Supabase, so tiers map to organizations ([ADR-0001](adr/0001-organization-per-tier.md)):

| Organization | Plan | Members | Settings |
|--------------|------|---------|----------|
| **Sandbox** | Pro | Every developer, organization-level Developer role | Spend cap on; no production data by policy; idle projects paused |
| **Production** | Team or Enterprise | Project-scoped roles only; owners Administrator, team Developer, auditors Read-only | SAML SSO, platform audit logs, point-in-time recovery for tier-1 data, log drains |
| **Regulated** (optional) | Enterprise | Named individuals | Compliance settings (for example HIPAA projects), connection logging, stricter network restrictions |

**Provisioner.** A worker that calls the **Supabase Management API** with a platform-owned access token kept in the platform's secret store, never a personal token. It creates projects, applies baseline settings (region, SSL enforcement, network restrictions, auth settings), creates the repository from the golden-path template, connects the GitHub integration for branching, and invites owners with the right role. Every call is written to the governance event log.

**Golden-path template.** A repository template that makes the right thing the default: `supabase/` folder with `config.toml`, migrations, a seed file with synthetic data, pgTAP tests for RLS policies, a CI pipeline, and a README that explains environments. Teams can leave the path, but then they own the extra work.

**CI gates.** Run on every pull request against a **preview branch** (an isolated Supabase instance per PR, created from migrations, no production data):
1. `supabase db lint` and migration replay from zero
2. RLS tests: every table in an exposed schema has RLS enabled and at least one policy test per role (`anon`, `authenticated`, owner, other tenant)
3. Security and performance advisors read through the Management API; findings above the threshold fail the build
4. Secrets scanning for service-role keys and provider keys in client code
5. Policy-as-code checks on `config.toml` (for example, email confirmations on, JWT expiry within bounds)

**Policy engine.** Rules are versioned code (for example Rego with OPA/Conftest, or plain TypeScript), each with an ID, severity, rationale, remediation and owner. The same rules run in CI (pre-merge) and in the drift scanner (post-deploy), so there is one definition of "compliant".

**Drift scanner.** A scheduled job (daily for production, weekly for sandboxes). For each project it reads members, settings and advisor results through the Management API, diffs the live schema against the migration history, and compares the result with policy and the registry. Output: findings in the registry, notifications to owners, escalation when due dates pass. It also finds projects that exist in Supabase but not in the registry (shadow projects) and adopts or flags them.

**Usage collector.** Pulls usage per project, maps it to team and cost center through the registry, and stores daily snapshots. It drives showback reports, budget alerts and the idle-sandbox policy. It is needed because the Supabase spend cap is an on/off switch per organization, not a per-team budget.

**Governance event log.** Supabase platform audit logs record dashboard and API actions by organization members (Team and Enterprise plans). They currently can't be exported or drained, so the platform keeps its own append-only log of governance decisions: requests, approvals, exceptions, provisioning calls, findings and their resolution. That log is drained to the SIEM next to the production projects' log drains.

## 5. Data model

```mermaid
erDiagram
    TEAM ||--o{ PROJECT : owns
    PROJECT ||--|{ PROJECT_OWNER : "has two"
    PROJECT ||--o{ ENVIRONMENT : has
    PROJECT ||--o{ FINDING : has
    PROJECT ||--o{ REQUEST : "subject of"
    PROJECT ||--o{ USAGE_SNAPSHOT : accrues
    TEAM ||--o{ BUDGET : has
    POLICY_RULE ||--o{ FINDING : raises
    REQUEST ||--o{ GOVERNANCE_EVENT : logs

    TEAM {
        uuid id
        text name
        text cost_center
        text idp_group
    }
    PROJECT {
        uuid id
        text supabase_ref
        text org
        text tier
        text data_class
        text state
        timestamptz last_activity
    }
    PROJECT_OWNER {
        uuid project_id
        uuid user_id
        text role
    }
    ENVIRONMENT {
        uuid project_id
        text kind
        text branch_ref
        text git_branch
    }
    POLICY_RULE {
        text id
        text severity
        text scope
        text version
    }
    FINDING {
        uuid id
        uuid project_id
        text rule_id
        text status
        date due_date
    }
    REQUEST {
        uuid id
        text type
        uuid requester
        uuid approver
        text decision
    }
    USAGE_SNAPSHOT {
        uuid project_id
        date day
        text item
        numeric quantity
        numeric est_cost
    }
    BUDGET {
        uuid team_id
        numeric monthly_limit
        numeric alert_at_pct
    }
    GOVERNANCE_EVENT {
        bigint id
        timestamptz at
        uuid actor
        text action
        jsonb detail
    }
```

**Lifecycle states:** `requested → provisioning → active → graduation_requested → production → deprecated → archived`. Sandboxes skip graduation and go `active → idle_warned → paused → deleted`.

The registry protects itself with the same patterns it enforces on others. Owners see their projects, the platform team sees all of them, and the event log can only be appended to:

```sql
alter table registry.project enable row level security;

create policy "owners read their projects" on registry.project
  for select to authenticated
  using (exists (select 1 from registry.project_owner o
                 where o.project_id = project.id and o.user_id = auth.uid())
         or registry.is_platform_admin());

-- Governance events: insert only, through the control plane (service role).
revoke update, delete, truncate on registry.governance_event from authenticated, service_role;
create policy "owners read events of their projects" on registry.governance_event
  for select to authenticated
  using (registry.can_read_project((detail->>'project_id')::uuid));
```

## 6. Key flows

### Sandbox in minutes

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant P as Portal
    participant R as Registry
    participant C as Provisioner
    participant S as Supabase (sandbox org)
    participant G as Git host

    Dev->>P: Request sandbox (owner, co-owner, team, classification = no production data)
    P->>R: Insert request, auto-approve for sandbox tier
    P->>C: Provision
    C->>S: Create project (region, naming, baseline settings)
    C->>G: Create repo from golden-path template, connect integration
    C->>S: Invite owners (Developer role)
    C->>R: Project active, environments recorded
    C->>R: Governance events
    P-->>Dev: Links to project, repo, local setup guide
```

### Change to production

1. A developer opens a pull request with a migration. The GitHub integration creates a **preview branch** and runs migrations and seed against it.
2. CI gates run against the preview branch. Review requires an owner of the project.
3. Merge to `develop` deploys to the **persistent staging branch**; merge to `main` deploys to production through Supabase's branching deployment workflow (migrations, then changed Edge Functions and their secrets).
4. Preview branches are removed when the PR closes.

Nobody changes the production schema in the dashboard. Roles can't fully prevent it (developers have content access to projects), so the drift scanner diffs the live schema against migration history and raises a critical finding on any difference ([ADR-0002](adr/0002-migrations-only-path-to-production.md)).

### Graduation: from experiment to production

| Step | Check | Who |
|------|-------|-----|
| 1 | Data classification confirmed; personal data inventory if any | Owner + data protection |
| 2 | RLS policy tests cover all roles and tenants; advisors clean | CI |
| 3 | Backups and recovery objective set (PITR for tier-1 data) | Platform |
| 4 | On-call owner and runbook | Team |
| 5 | Auth configuration reviewed (providers, MFA for admin users, redirect URLs) | Owner + security |
| 6 | **New production project provisioned from migrations**; the sandbox stays a sandbox | Provisioner |

Re-provisioning rather than promoting the sandbox ([ADR-0003](adr/0003-graduate-by-reprovisioning.md)) means production starts from Git, with no leftover test users, keys or dashboard-made objects.

## 7. Design decisions

| Decision | Summary | ADR |
|----------|---------|-----|
| Organization per tier | Plan, spend cap, SSO and audit settings are org-level, so tiers are organizations, not naming conventions | [0001](adr/0001-organization-per-tier.md) |
| Migrations are the only path to production | Schema lives in Git; preview branches test it; drift is a critical finding | [0002](adr/0002-migrations-only-path-to-production.md) |
| Graduate by re-provisioning | Production projects are created fresh from migrations, never promoted from a sandbox | [0003](adr/0003-graduate-by-reprovisioning.md) |

## 8. Security and identity

- **Human access:** SAML SSO on the production organization; membership derived from identity-provider groups by the portal; **project-scoped roles** (Team and Enterprise plans) so a team sees only its own projects. Owners are Administrators of their project, never Owners of the organization. Two platform engineers are organization Owners, with MFA.
- **Machine access:** one platform token per control-plane function, stored in the secret store, rotated, never personal. CI uses its own credentials. Where the Management API offers fine-grained token permissions, each worker gets only the scopes it needs (the drift scanner reads, the provisioner writes).
- **Application security baseline (enforced by policy):** RLS on every table in exposed schemas; `security definer` functions only with a fixed `search_path` and `EXECUTE` revoked from `anon` unless intended; publishable key only in clients; service-role key only in server code and Edge Function secrets; SSL enforcement on; storage buckets private by default.
- **Secrets:** Edge Function secrets and Vault per environment, set by the deployment pipeline; never in the repo, never copied between branches by hand.
- **Coding agents and MCP:** agents connect through the Supabase MCP server in **read-only mode, scoped to a single project** for production; write access only on preview branches. Schema changes from agents go through the same PR and CI path as human changes.
- **Data protection:** branches start without production data by design; seed files use synthetic data. Copying production data into a sandbox is a policy violation with an exception process.

## 9. Environments and ALM

| Tier | Environments | Data | Deploys |
|------|--------------|------|---------|
| Sandbox | One project | Synthetic only | Anything, any time |
| Internal | Preview branches + production project | Internal data | PR merge, CI gates |
| Production | Preview branches + persistent staging branch + production project | Real data in production only | PR merge, CI gates, owner review, change window for breaking migrations |

Edge Functions and their secrets deploy with the same workflow as migrations. Frontends deploy separately (Vercel, Netlify, containers) with the branch-specific API URL and publishable key injected per environment.

## 10. Observability and audit

| Signal | Source | Used for |
|--------|--------|----------|
| Who did what on the platform | Supabase platform audit logs (Team/Enterprise) + governance event log | Investigations, access reviews |
| Who signed in to an app | Auth audit logs per project | Security monitoring |
| Database and API logs | Log drains from production projects to the SIEM | Incident response, anomaly detection |
| Policy posture | Findings in the registry | Weekly posture report per team; trend of open critical findings |
| Spend | Usage snapshots | Showback, budget alerts, idle detection |
| Platform health | Portal metrics | Time to sandbox, time to production, adoption of the golden path |

The weekly platform review looks at four numbers: time to first sandbox, open critical findings, unattributed spend, and graduation lead time. If the paved road gets slower, teams leave it, and every other number gets worse.

## 11. Cost model

```
platform cost ≈ Σ organization plans
              + Σ project compute (each project is a dedicated instance; paused projects don't accrue compute)
              + branching compute hours (preview and persistent branches)
              + usage beyond plan quotas (egress, storage, MAU, function invocations, …)
              + add-ons (PITR, log drains, IPv4, custom domains)
              + the platform's own running cost (portal, workers: small)
```

| Lever | Effect |
|-------|--------|
| Idle sandbox policy (warn → pause → delete) | Removes the long tail of forgotten projects, the largest avoidable cost |
| Spend cap on the sandbox org | Hard ceiling for covered usage items in experiments |
| Budget alerts per team | The spend cap is on/off per organization and doesn't cover compute or branching, so per-team budgets must come from the usage collector |
| Preview branches removed on PR close; persistent branches reviewed monthly | Branching compute isn't covered by the spend cap |
| Right-sizing compute from usage data | Production projects often start oversized after a load test |
| Showback before chargeback | Visibility changes behaviour without a finance process on day one |

## 12. Failure modes

| Failure | How we detect it | Mitigation |
|---------|------------------|------------|
| Portal is slower than going around it | Time-to-sandbox metric, shadow projects found by the scanner | Treat the portal as a product: weekly review, fix the top friction first |
| Policy fatigue (too many findings, all ignored) | Open findings trend, time to fix | Few rules with clear severity; critical rules block in CI rather than nag later |
| Owner leaves, project orphaned | Identity-provider leaver event, owner without active account | Re-assignment request to the team lead; production projects can't drop below two owners |
| Platform token leaked | Unusual Management API activity in audit logs | Scoped tokens per worker, rotation, alert on calls outside the control plane's network |
| Drift scanner down | Heartbeat on the scheduled job | Alert; CI gates still protect new changes |
| Graduation becomes a bottleneck | Graduation lead time | Self-service checklist with automated evidence; humans only review classification and auth |
| Cost spike from a runaway function or abuse | Daily usage delta per project | Budget alerts, spend cap on sandbox, rate limits in the app, pause as last resort |

## 13. Trade-offs

- **Central registry vs. tags only.** A registry is another system to run. Without it, ownership and classification live in names and spreadsheets and drift silently. The registry is small, and it is what makes drift detection possible.
- **Several organizations vs. one.** More organizations mean more plan fees and membership management, but they are the only boundary where spend caps, SSO and audit settings differ.
- **Re-provisioning on graduation.** Costs a day of setup per graduation. Gives a clean, reproducible production project. Teams that worked migrations-first from the start lose almost nothing.
- **Detect vs. prevent.** Some controls can only detect (dashboard schema edits by developers). The design accepts detection plus fast follow-up, rather than taking SQL access away and pushing teams off the platform.

## 14. How to adapt

| Situation | Keep | Drop or simplify |
|-----------|------|------------------|
| **Startup, one team** | Migrations in Git, preview branches, staging + production, RLS tests, spend cap | Portal and registry: a `projects.yaml` in a repo is enough. One organization. |
| **Scale-up, 5-20 teams** | Registry, two orgs (sandbox, production), drift scanner, owners, budgets | Graduation as a checklist in the PR template instead of a portal flow |
| **Enterprise** | Everything above, SSO, project-scoped roles, SIEM, regulated org | Nothing; add data protection and works-council review of the audit design |
| **Other platforms** | Registry, policy-as-code, org-per-tier, graduation, showback | The same model works for any self-service platform that has an admin API: other backend-as-a-service products, cloud accounts, low-code environments |

## 15. Delivery roadmap

| Phase | Duration | Scope | Exit criteria |
|-------|----------|-------|---------------|
| **0 Inventory** | 2 wks | Find all projects and organizations; owners and classification for each | Every known project has an owner or a deletion date |
| **1 Paved road** | 4 wks | Golden-path template, CI gates, sandbox and production orgs, manual registry | First 3 teams ship through the template |
| **2 Self-service** | 6 wks | Portal, provisioner, idle policy, showback | Time to sandbox < 10 min; no new shadow projects |
| **3 Continuous compliance** | 4 wks | Drift scanner, findings workflow, governance event log to SIEM | 0 critical findings older than due date |
| **4 Graduation** | 4 wks | Graduation flow with automated evidence | Graduation lead time < 2 weeks |
