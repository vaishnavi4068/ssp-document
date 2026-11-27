# SSP Platform and AI Software Factory: Architecture and Build Specification

| | |
|---|---|
| **Document** | `SSP-PLATFORM-ARCHITECTURE-SPEC.md` (version 1.0, 2026-11-24) |
| **Scope** | Self-Service Provisioning (SSP) product for GCP and AWS, plus the AI software factory that builds it |
| **Derived from** | `spp-factory`, `spp-factory-foundation`, `ssp-cp`, `ssp-workers`, `ssp-ui`, `ssp-doc`, `ssp-module-spanner` (all under `github.com/vaishnavi4068`, read at `main` on 2026-11-24) |
| **Intended reader** | An engineer, or a coding agent such as Claude Code, building every module from scratch in a fresh set of repositories and deploying to GKE |
| **Status** | Proposed. Section 19 lists what must be confirmed by a human before it is built |

---

## 0. How to use this document

This is a single, self-contained build specification. It does not assume access to the source repositories.

**If you are a coding agent**, follow these rules:

1. Read sections 1 to 4 fully before writing code. They contain the invariants that every repository must obey.
2. Build repositories in the order given in section 17. Do not start a repository before the contracts it consumes exist (OpenAPI file, shared Go types, JSON Schemas).
3. Every environment-specific value (project IDs, cluster names, regions, domains, bucket names, model IDs) comes from `platform.yaml` (appendix B). Never hardcode one. The source repositories hardcode a personal lab project; do not copy those values.
4. Where this document says **VERIFY**, check the current vendor documentation before coding. This applies mainly to Google ADK, the Temporal ADK integration, and Module Federation tooling, all of which changed quickly during 2026.
5. Where this document says **OPEN** (`OQ-n`), do not invent a decision. Implement the stated default behind a config flag and leave a `TODO(OQ-n)` marker.
6. Requirement IDs (`SSP-<AREA>-<nnn>`) are stable. Reference them in commit messages, PR descriptions and test names.

**Document map**

| Section | Content |
|---|---|
| 1 to 2 | Goals, what exists today, and how conflicts between the existing repos are resolved |
| 3 | System architecture diagram and invariants |
| 4 | Personas and permission model |
| 5 | The two user experiences: web form and AI chat |
| 6 | Control-plane API (Go) |
| 7 | Temporal orchestration |
| 8 | Data model (PostgreSQL DDL and object storage layout) |
| 9 | Policy and governance gates |
| 10 | AI layer on Vertex AI ADK: chat agents and factory agents |
| 11 | UI micro-frontend architecture |
| 12 | Multi-cloud execution: GCP and AWS |
| 13 to 15 | GKE deployment, security, observability |
| 16 | Repository-by-repository build specification |
| 17 to 18 | Build plan and kickoff prompts for Claude Code |
| 19 | Open questions |
| Appendices | Glossary, `platform.yaml`, environment variables, source traceability |

---

## 1. Summary

### 1.1 What is being built

Two systems that share one GKE cluster and one Temporal installation:

1. **The product: SSP.** A self-service infrastructure provisioning control plane. A developer asks for a cloud resource (a GCS bucket, a Spanner database, an S3 bucket) through a **web form** or an **AI chat**. The platform validates the request, applies mandatory guardrails, collects human approval where required, runs Terraform in an isolated Kubernetes Job, records what was actually created, and watches for drift. It targets GCP first and AWS second.
2. **The factory.** An AI software factory that builds and evolves the product. Humans write decisions (ADRs) and specifications. Agents built on the **Vertex AI Agent Development Kit (ADK)** turn them into code, tests, policies and Terraform modules. A deterministic Temporal workflow moves each work item through stations, deterministic gates decide what may merge, and humans keep a small set of permanent approvals.

### 1.2 Technology decisions the owner has stated

| Area | Decision |
|---|---|
| API | Go |
| Orchestration and control plane | Temporal (self-hosted on GKE) |
| AI chat experience | Vertex AI ADK |
| Factory agents | Vertex AI ADK |
| UI | Micro-frontend architecture, each front end deployed as its own service on GKE |
| Clouds provisioned | GCP and AWS |
| Runtime | GKE |
| Experiences | AI chat and web-form provisioning, both persona-aware |

### 1.3 Goals

- **G1.** One contract for every channel. Web form, chat, MCP and SDK all call the same Go API. No channel has a private path.
- **G2.** Four states and nothing else: `REQUESTED → APPROVED → EXPECTED → OBSERVED`. Drift is `EXPECTED ≠ OBSERVED`.
- **G3.** A model never changes infrastructure. An LLM produces intent and typed parameters. Deterministic code validates, approves, plans and applies.
- **G4.** Adding a service to the catalog needs no change to the API server or the UI shell. A service is a Terraform module repo that publishes a catalog bundle.
- **G5.** The factory can rebuild any product repository from the specifications, and its output is accepted or rejected by gates that do not depend on a model.
- **G6.** Everything runs on GKE with Workload Identity. No static cloud keys anywhere.

### 1.4 Non-goals for version 1

- Azure. The data model keeps room for it; nothing else is built.
- Legacy project import beyond the API surface and workflow skeleton (section 7.8).
- Automatic drift remediation. Drift is detected and alerted. Auto-revert is a per-kind opt-in added later.
- Replacing ServiceNow, CMDB or the enterprise identity provider. The platform integrates with them through activities that ship with test doubles ("twins").

---

## 2. What exists today and how this specification reconciles it

### 2.1 Repository inventory (as read on 2026-11-24)

| Repo | What it contains today | State |
|---|---|---|
| `spp-factory` | A one-line `README.md` | Empty. This specification gives it a purpose: the factory **runtime** |
| `spp-factory-foundation` | Factory knowledge and a first runtime: 24 ADRs in 5 levels, 10 role skills (`agents/skills/`), 6 task skills (`skills/`), the 7-stage gate (`gates/`: Rego, JSON Schema, scripts, reusable GitHub workflow), a resource-repo template, `config/factory.yaml`, a Python `factory_runtime` package (orchestrator workflow, agent contracts, harness tools, sandbox verifier, model providers for Claude and Gemini on Vertex, memory, evals), three services (`factory-api` FastAPI, `factory-worker` Temporal Python, `factory-console` React), Helm chart, gVisor node pool Terraform, Kyverno policies | Working prototype in Python |
| `ssp-doc` | Two generations of specification side by side. **v0.1** (`00-constitution` to `90-tasks`): principles, decisions register D-01 to D-20, product spec, `ssp` schema, OpenAPI `/v1`, workflow spec, UI spec, infra layout, 22 task files. **ADR set** (`adr/`, `specs/`, `experiences/`): 23 ADRs, the 18-table `idp` schema, naming spec, GCS and Spanner gate walkthroughs, and experience specs for portal, agentic chat, MCP and SDK | Specifications. The two generations disagree in places (section 2.2) |
| `ssp-cp` | Go control plane: `cmd/api`, `cmd/worker`, `cmd/migrate`, `cmd/catalogctl`, `cmd/policyctl`. chi router, pgx, sqlc, goose, Temporal Go SDK. The `idp` four-gate API is implemented under `/api/v1` (submissions, requests, approvals, resources, kinds, audit, state-unit freeze, local auth). The OpenAPI `/v1` order routes are generated stubs. Rego policies for GCS and Spanner. An `internal/assistant` package with LLM providers (Vertex, Anthropic, OpenAI) and grounded-answer providers | Working for the GCS slice |
| `ssp-workers` | Go Temporal worker (`cmd/provisioning-worker`) with `RequestWorkflow`, `ApprovalGateWorkflow`, `StateUnitReconcilerWorkflow`, `GcsBucketProvisionWorkflow`; activities that still call embedded Python for Kubernetes, GCS and database work; the Terraform runner image; in-repo copies of the GCS, Spanner and project-root modules; an alert-only drift job | Working for the GCS slice, mid-migration from Python to Go |
| `ssp-ui` | One React 18 + TypeScript + Vite + Tailwind SPA served by a small Go static server (`cmd/portal`). Catalog, a hand-written GCS bucket request form, an assistant side panel, empty-state pages | Single SPA. Not template-driven and not micro-frontend yet |
| `ssp-module-spanner` | Terraform modules for Spanner instance and database, Rego packages, request JSON Schema, example documents, `terraform test` with a mock provider | Working module |

### 2.2 Conflicts found, and the resolution this specification adopts

The repositories were produced by several agent runs at different times and they contradict each other. Every row below is a decision made **by this document** so that a builder has one answer. Rows marked **CONFIRM** change something a prior document said and should be confirmed by the platform owner (section 19).

| # | Conflict in the sources | Resolution in this specification |
|---|---|---|
| R-01 | Two database schemas: `ssp` (order / tenant / run, 15 tables, v0.1) and `idp` (submission / request / approval / state_unit / expected_revision / tf_operation, 18 tables, ADR-GLB-004). Running code uses `idp`; `ssp` routes are stubs | **`idp` is canonical.** It is implemented, it models the four gates explicitly, and it enforces the no-secrets rule in the database. The useful v0.1 ideas that `idp` lacks (personas and entitlements, LOB registry, versioned catalog bundles, pause flags, preflight hash) are added as new tables in section 8. The `ssp` schema is not built |
| R-02 | Two API surfaces: OpenAPI `/v1/orders…` and implemented `/api/v1/requests…` | **One surface: `/api/v1`**, resource names from `idp`. Capabilities that only existed in `/v1` (preflight, code view, operator controls, imports, assistant) are added to it (section 6) |
| R-03 | Control plane language: several ADRs and READMEs say Python FastAPI; code and the owner say Go | **Go.** All Python references in older documents are obsolete |
| R-04 | Temporal namespace: `ssp` (v0.1, `ssp-cp` default), `platform` (ADRs, `ssp-workers` default) | **`platform`** for the product, **`factory`** for the factory |
| R-05 | Task queues: `ssp-control`, `tf-runs-<lob>`, `post-build`, `drift` (v0.1) versus `spp-gcs-provisioning`, `spp-agent-actions` (ADRs, code) | Kind-neutral queues defined in section 7.2. No queue is named after a resource kind |
| R-06 | Kubernetes namespaces: `ssp-cp`, `ssp-workers`, `ssp-runs`, `temporal` (v0.1) versus `spp-platform`, `spp-temporal`, `spp-factory`, `spp-portal`, `spp-policy` (deployed) | The `ssp-*` set in section 13.1. One namespace per trust boundary. Terraform Jobs get their own namespace |
| R-07 | Prefix spelled both `ssp` and `spp` | **`ssp`** for everything new. The two existing repository names `spp-factory` and `spp-factory-foundation` are kept as they are, because the owner named them |
| R-08 | Database product: Cloud SQL (v0.1) versus AlloyDB (ADRs, workers). The design session also recorded "don't use Cloud SQL" | **AlloyDB for PostgreSQL** in the control-plane project, reached through private IP. Code depends only on PostgreSQL 15+ features, so Cloud SQL or a local container works for development |
| R-09 | UI framework: Next.js 15 monorepo (v0.1 spec) versus Vite SPA (code); owner now wants micro-frontends | **Vite + React + Module Federation**, a host shell and independently deployed remotes (section 11). **CONFIRM** |
| R-10 | Factory agent model: the design session chose "one agent that walks a folder of skills, not specialized agents"; `spp-factory-foundation` ADR-AUT-007 later built a multi-agent line (spec, planner, coders, test, fixer, reviewer, docs) | Both are kept, because they answer different questions. **Stations are separate ADK agents with typed contracts and separate permissions** (needed for scope control and independent review). **Knowledge is one shared folder of skills** that every station agent loads on demand. No agent talks to another agent directly; Temporal passes contracts between them |
| R-11 | Assistant engine: decision D-20 says a Contextual Language Model for knowledge answers; the owner now says the chat experience is Vertex AI ADK | **ADK is the agent runtime.** Grounded retrieval is a tool behind an interface with two implementations: Vertex AI RAG Engine (default) and the Contextual AI platform (optional). **CONFIRM** |
| R-12 | APM ID format: `^apm[0-9]{7}$` in the DDL, `^apm\d{5}$` in the experience specs and the module | One PostgreSQL domain `idp.apm_id` and one config value `naming.apm_id_pattern`. Default `^apm[0-9]{5,7}$` until confirmed. **OPEN (OQ-3)** |
| R-13 | Scope: decision "GCP first, AWS and Azure deferred"; DDL constraints hardcode `cloud IN ('gcp')`, one bucket name and `us-east1`; the owner now says AWS and GCP | Schema and code are cloud-neutral from the first migration (`gcp`, `aws`). AWS execution ships in phase 5 (section 17). Single-region and single-bucket overrides become configuration, not `CHECK` constraints |
| R-14 | Where workflows live: v0.1 puts all workflow code in `ssp-cp`; current code has request, approval and reconciler workflows in `ssp-workers` | Split by responsibility. `ssp-cp` owns intent and approval workflows. `ssp-workers` owns execution workflows (section 7.3). Shared types live in one Go package |
| R-15 | Module location: modules exist both inside `ssp-workers/modules/` and in `ssp-module-spanner` | **One repository per module.** `ssp-workers` contains no modules. The runner fetches a pinned module version at run time |
| R-16 | Auth: local username and password with sessions (implemented) versus OIDC JWT (v0.1) | **OIDC** for every deployed environment. Local auth remains as a development-only provider behind `SSP_AUTH_MODE=local` |
| R-17 | Environments: sources mix `sandbox/dev/qa/pdev/pqa/preprod/prod` with a later override to exactly `nonprod` and `prod` | **`nonprod` and `prod` only**, normalized at intake |

### 2.3 Decisions carried forward unchanged

These come from the decisions register (`ssp-doc/00-constitution/02-decisions-register.md`, D-01 to D-20) and the ADR sets. This specification does not reopen them.

| ID | Decision |
|---|---|
| D-01 | The control plane runs in GCP |
| D-02 to D-05 | Four states. Requested and Approved live in central PostgreSQL and never contain secrets. Approved is the request plus enforced guardrails. Secrets enter only after approval |
| D-06 to D-08 | Expected and Observed live in object storage with native locking. One bucket per line of business (LOB). **One Terraform state file per project, account or subscription** |
| D-09 | Design for the "2.0" layout: one application (APM ID) per project or account |
| D-10 | One executor identity per project or account, reached by impersonation from one central platform identity. Disabling the platform identity is the kill switch |
| D-11 | Self-hosted Temporal on the platform's own GKE cluster |
| D-12 | One Kubernetes Job per Terraform operation. The Job name is derived deterministically from the operation ID so a retry re-attaches. Poll first (about every 30 s), callback later |
| D-13 | New OPA policies against the platform's own JSON Schemas |
| D-14 | Post-build steps run as Temporal workflows |
| D-15 | Self-service only |
| D-16 | ADRs in five levels: global, business process, endpoint service, per cloud, automation |
| D-17 | UI: chat, search at top centre, catalog of frequent items, show the equivalent IaC. Template-driven so a new service needs no redeploy |
| D-18 | Software "dark factory": one repo per Terraform module plus a spec repo; agents write code from specs; humans design gates |
| — | No delete, destroy or replace is ever auto-approved, in any environment. A requester can never approve their own request |
| — | Permanent human gates in the factory: ADR acceptance, production and delete approvals, security exceptions, product scope |

---

## 3. System architecture

### 3.1 Architecture diagram

![System architecture](diagrams/01-system-architecture.png)

*Figure 1. System architecture. The image file `diagrams/01-system-architecture.svg` ships with this document. The Mermaid source below shows the same components and connections as text, for tools that cannot read the image.*

```mermaid
flowchart TB
  subgraph USERS["People"]
    direction LR
    P1["Requester"]
    P2["Approver"]
    P3["Operator"]
    P4["Security / Auditor"]
    P5["Architect / Factory operator"]
  end

  subgraph EDGE["Edge (GKE Gateway API, internal HTTPS load balancer, OIDC)"]
    GW["ssp-gateway<br/>HTTPRoutes per path"]
  end

  subgraph UI["Experience layer: micro-frontends (namespace ssp-ui)"]
    direction LR
    SHELL["mfe-shell<br/>host, nav, search"]
    MFE1["mfe-catalog"]
    MFE2["mfe-provision<br/>schema form renderer"]
    MFE3["mfe-requests<br/>and approvals"]
    MFE4["mfe-resources"]
    MFE5["mfe-chat<br/>Sidekick"]
    MFE6["mfe-control-room"]
    MFE7["mfe-factory-console"]
    BFF["ssp-ui-bff (Go)<br/>session, token, manifest"]
  end

  subgraph CP["Control plane (namespace ssp-cp)"]
    API["ssp-api (Go)<br/>REST /api/v1, SSE<br/>authn, persona, entitlement"]
    CW["ssp-control-worker (Go)<br/>Request and Approval workflows"]
    OPA["OPA<br/>policy bundles"]
    MCP["ssp-mcp<br/>MCP server over the API"]
  end

  subgraph AG["AI layer (namespace ssp-agents)"]
    CHAT["ssp-chat-agent<br/>Vertex AI ADK<br/>router + specialist agents"]
  end

  subgraph TMP["Orchestration (namespace ssp-temporal)"]
    T["Temporal server<br/>namespaces: platform, factory"]
  end

  subgraph EX["Execution (namespaces ssp-workers, ssp-runs)"]
    TFW["tf-worker (Go)<br/>Reconciler, RunTerraform"]
    PBW["postbuild-worker"]
    DW["drift-worker"]
    JOB["Kubernetes Job per operation<br/>tf-phase-20hex<br/>terraform + conftest"]
  end

  subgraph FAC["Factory (namespaces ssp-factory, ssp-factory-sandbox)"]
    FAPI["factory-api (Go)"]
    FW["factory-worker<br/>WorkItemWorkflow"]
    FAG["Station agents (ADK)<br/>one gVisor Job per station"]
    GATE["Deterministic gate<br/>7 stages"]
  end

  subgraph DATA["Data"]
    PG[("AlloyDB PostgreSQL<br/>schemas: idp, chat, factory<br/>Requested + Approved")]
    OBJ[("Object storage per LOB<br/>GCS / S3<br/>Expected + Observed + run artifacts")]
    CAT[("Catalog bucket<br/>versioned service bundles")]
  end

  subgraph VTX["Vertex AI"]
    M["Models: Gemini, Claude<br/>RAG Engine, Agent Engine sessions"]
  end

  subgraph CLOUD["Target clouds"]
    GCP["GCP projects<br/>executor SA per project"]
    AWS["AWS accounts<br/>executor role per account"]
  end

  subgraph EXT["Enterprise systems"]
    SN["ServiceNow / CMDB"]
    IDP["Identity provider (OIDC)"]
    GH["GitHub<br/>product and module repos"]
  end

  USERS --> GW
  GW --> SHELL
  GW --> BFF
  SHELL -.loads remotes.-> MFE1 & MFE2 & MFE3 & MFE4 & MFE5 & MFE6 & MFE7
  BFF --> API
  BFF --> FAPI
  MCP --> API
  API --> PG
  API --> OPA
  API --> CAT
  API -->|start / signal / query| T
  API <-->|SSE proxy| CHAT
  CHAT -->|tools = REST calls with the user token| API
  CHAT --> M
  T --> CW
  T --> TFW
  T --> PBW
  T --> DW
  T --> FW
  CW --> PG
  TFW --> JOB
  JOB --> OBJ
  JOB --> GCP
  JOB --> AWS
  DW --> OBJ
  PBW --> SN
  FAPI --> PG
  FAPI --> T
  FW --> FAG
  FAG --> M
  FAG --> GATE
  FAG -->|pull requests only| GH
  BFF --> IDP
```

### 3.2 Layers

| Layer | Components | Responsibility |
|---|---|---|
| Experience | Micro-frontends, BFF, MCP server, SDK | Collect intent, show state. Holds no business rules. Never talks to the database, Temporal, OPA or object storage |
| Control plane | `ssp-api`, `ssp-control-worker`, OPA | Authenticate, authorize, validate, write `REQUESTED`, compute `APPROVED`, run approval gates, expose state |
| AI | `ssp-chat-agent` | Understand natural language, fill in request parameters, answer questions with citations. Acts only by calling `ssp-api` as the user |
| Orchestration | Temporal | Durable execution of every multi-step process, in the product and in the factory |
| Execution | `tf-worker`, `postbuild-worker`, `drift-worker`, Terraform Jobs | Render `EXPECTED`, plan, gate the plan, apply, capture `OBSERVED`, run post-build tasks, scan for drift |
| Data | PostgreSQL, object storage, catalog bucket | System of record |
| Factory | `factory-api`, `factory-worker`, station agents, gate | Build and change everything above from specifications |

### 3.3 Architectural invariants

Every repository must uphold these. They are the acceptance criteria that gates and reviews check first.

| ID | Invariant |
|---|---|
| SSP-INV-001 | **One front door.** All experiences call `ssp-api`. No other component accepts requests from a user-facing channel |
| SSP-INV-002 | **Models never act.** An agent's output is an `IntentEnvelope` or a tool call to a public API endpoint. The API applies the same validation, policy and approval rules as for a web form |
| SSP-INV-003 | **No secrets in `REQUESTED` or `APPROVED`.** Enforced three times: JSON Schema, a database `CHECK` constraint, and a CI secret scan |
| SSP-INV-004 | **`APPROVED` is produced by code.** Guardrails (CMEK, retention, labels, location, access prevention) are injected by the approval computation and recorded in a guardrail trace. A human approval is an additional gate, never a substitute |
| SSP-INV-005 | **No auto-approved destruction.** `action = delete`, or a plan with `destroy > 0` or `replace > 0`, always needs a human decision. The requester can never be the approver |
| SSP-INV-006 | **One state unit, one writer.** A project or account has exactly one Terraform state and exactly one reconciler workflow instance, which is the only issuer of Terraform operations for it |
| SSP-INV-007 | **What was gated is what is applied.** Apply uses the saved plan file from the plan operation that passed the plan gate |
| SSP-INV-008 | **Idempotent execution.** Every mutating API call carries an idempotency key. Every workflow ID and Kubernetes Job name is derived deterministically from a business ID |
| SSP-INV-009 | **Workload Identity only.** No service-account keys, no AWS access keys, no model API keys. All credentials are short-lived and federated |
| SSP-INV-010 | **Workflows are deterministic.** Workflow code performs no I/O. All I/O, including every model call, is an activity |
| SSP-INV-011 | **Factory agents open pull requests and nothing else.** They cannot merge, cannot deploy, cannot touch cloud infrastructure and cannot edit files outside their assigned scope |
| SSP-INV-012 | **Generated, not duplicated.** A service's form, validation, policy input, Terraform variables and documentation are derived from one catalog bundle |
| SSP-INV-013 | **Everything is audited.** Every state transition writes a `gate_event`. Every API mutation writes an `audit_log` row with the request ID, actor, channel and before/after hashes |

### 3.4 The four-state lifecycle

```mermaid
stateDiagram-v2
  [*] --> REQUESTED: POST /requests (API writes directly, no Temporal)
  REQUESTED --> INVALID: schema or request-stage policy deny
  REQUESTED --> APPROVED: guardrails injected, approved-stage policy allow, human approval if the gate requires it
  REQUESTED --> DENIED: approver denies or approval expires
  APPROVED --> EXPECTED: reconciler renders a new expected revision
  EXPECTED --> BLOCKED: plan gate fails (unexpected destroy, policy deny)
  EXPECTED --> OBSERVED: apply succeeded, state captured
  EXPECTED --> FAILED: apply failed
  OBSERVED --> DRIFTED: drift scan finds a difference
  DRIFTED --> OBSERVED: spec updated or risk accepted
  OBSERVED --> REQUESTED: update or delete request (new request row)
  INVALID --> [*]
  DENIED --> [*]
```

| State | Stored in | Written by | Content |
|---|---|---|---|
| `REQUESTED` | PostgreSQL `idp.submission`, `idp.request` | `ssp-api`, synchronously | Raw payload, normalized requested spec, hashes. No secrets |
| `APPROVED` | PostgreSQL `idp.approval`, `idp.approval_decision`, `idp.policy_evaluation` | `ssp-control-worker` activity `ComputeApproval` | Requested spec plus guardrails, guardrail trace, policy decision, human decisions. No secrets |
| `EXPECTED` | Object storage `expected/rev-<n>/`, indexed by `idp.expected_revision` | `tf-worker` activity `RenderExpected` | Rendered root module and tfvars for the whole state unit, manifest of approvals included, plan output |
| `OBSERVED` | Object storage `terraform.tfstate` and scan snapshots, indexed by `idp.observation`; small projection in `idp.resource_observed` | Terraform Job, then activity `CaptureObserved` | Terraform state (may contain secrets, so it never leaves the bucket) and a non-sensitive projection under 2 KB per resource |

---

## 4. Personas and permissions

### 4.1 Personas

A persona is a role a person holds in the product. A person may hold several. Personas are resolved on every API call from identity-provider group claims joined with `idp.persona_binding` (section 8.3). The UI and the chat agent adapt to personas, but **only the API is authoritative**.

| Persona | Key | Who | What they do | What they cannot do |
|---|---|---|---|---|
| Requester | `requester` | Developer or app-team member entitled to one or more APM IDs | Browse the catalog, fill in a form or chat, submit requests for entitled applications, track status, view equivalent Terraform, request updates and deletes | See other applications' resources, override guardrails, approve their own request |
| Resource owner | `app_owner` | Accountable owner of an APM ID (bucket owner, data owner) | Everything a requester can, plus approve or deny requests routed to them and manage requester entitlements for their APM | Operate the platform |
| Specialist reviewer | `reviewer:<key>` | Domain reviewer named by an approval gate, for example `reviewer:dbaas` | Approve or deny the approval phase assigned to their key | Anything outside their queue |
| Platform operator | `operator` | Platform team | Control room: fleet status, pause and resume, freeze a state unit, retry operations, triage drift, publish catalog versions, co-approve destructive changes | Submit requests on behalf of tenants in production |
| Security reviewer | `security` | Security engineering | Review policy bundles and policy-impact reports, approve security exceptions, read all audit data | Operate workflows |
| Auditor | `auditor` | Compliance | Read-only access to requests, approvals, operations, evidence | Any mutation |
| Architect | `architect` | ADR owners | Factory console: create work items, accept ADRs, approve change plans | Merge without gates |
| Factory operator | `factory_operator` | Platform team | Factory console: watch the line, pause or kill work items, approve pull-request hand-off, tune budgets | Change gate definitions without a second approver |

System actors are recorded as `system:<workflow_id>` and never hold a persona.

### 4.2 Permission matrix

`E` means limited to APM IDs the caller is entitled to. `Q` means limited to items in the caller's approval queue.

| Capability | requester | app_owner | reviewer | operator | security | auditor |
|---|---|---|---|---|---|---|
| Browse catalog, describe a kind | yes | yes | yes | yes | yes | yes |
| Preflight and submit a request | E | E | no | nonprod only | no | no |
| View requests and resources | E | E | Q | all | all | all |
| Cancel own request before apply | E | E | no | no | no | no |
| Record an approval decision | never own | Q | Q | Q (destructive co-approval) | Q (exceptions) | no |
| View operation logs (redacted) | E | E | Q | all | all | all |
| Pause, resume, freeze, retry, force drift scan | no | no | no | yes | no | no |
| Kill switch | no | no | no | two operators | no | no |
| Publish catalog version, reload catalog | no | no | no | yes | no | no |
| Policy impact report | no | no | no | read | yes | read |
| Manage entitlements | no | own APM | no | yes | no | no |
| Chat with the assistant | yes | yes | yes | yes, with operator tools | read tools | read tools |

- **SSP-RBAC-001** Entitlement is evaluated on every call. Nothing the UI caches counts as authority.
- **SSP-RBAC-002** Field-level rules come from the catalog bundle: a field marked `ops_only` is hidden from requesters and rejected by the API if a requester sends it.
- **SSP-RBAC-003** `self_approval` is always `deny`. The API compares the approver identity with `requested_by`, `submitted_by` and `on_behalf_of`.
- **SSP-RBAC-004** The kill switch needs two distinct operators within 10 minutes. The second call carries the approval token issued to the first.

### 4.3 How each experience uses personas

| Experience | Persona behaviour |
|---|---|
| Shell and navigation | The BFF returns `GET /api/v1/me` with personas and entitlements. The shell shows only the navigation entries and micro-frontends that the personas permit. Control room and factory console remotes are not even listed in the manifest for other personas |
| Web form | Destinations (projects, accounts) are limited to entitled APM IDs. Defaults are derived from the APM record (tier, data classification, LOB). `ops_only` fields are omitted |
| Chat | The agent receives the persona set as session state. The router exposes a different sub-agent and tool set per persona (section 10.2). Tool allowlists are enforced in the agent and again by the API |
| Approvals | The approvals view is a queue filtered by `approver_identity` and reviewer keys |

---

## 5. The two user experiences

### 5.1 Web-form provisioning

The form is **not hand-written per service**. `mfe-provision` renders it from the catalog bundle (`request.schema.json` plus `ui.yaml`) for the selected kind and version.

```mermaid
sequenceDiagram
  autonumber
  actor U as Requester
  participant FE as mfe-provision
  participant BFF as ssp-ui-bff
  participant API as ssp-api
  participant OPA as OPA
  participant DB as PostgreSQL
  participant T as Temporal
  participant CW as control-worker
  participant TW as tf-worker
  participant J as Terraform Job
  actor A as Approver

  U->>FE: Pick service and destination
  FE->>BFF: GET /catalog/kinds/{kind}
  BFF->>API: forward with user token
  API-->>FE: request schema, ui template, guardrail preview
  U->>FE: Fill in fields
  FE->>API: POST /requests/preflight
  API->>OPA: evaluate stage=requested, then stage=approved (dry run)
  API-->>FE: approved preview, guardrail trace, equivalent Terraform, approvers, preview_hash
  U->>FE: Review receipt, click Submit
  FE->>API: POST /requests (Idempotency-Key, preview_hash)
  API->>DB: insert submission, request, gate_event (one transaction)
  API->>T: start RequestWorkflow req-{request_id}
  API-->>FE: 202 with request_id
  FE->>API: GET /requests/{id}/events (SSE)
  T->>CW: ComputeApproval
  CW->>DB: write approval (PENDING or AUTO_APPROVED)
  CW->>T: start child ApprovalGateWorkflow apr-{request_id}
  A->>API: POST /approvals/{id}/decisions
  API->>T: signal approval_response
  CW->>T: SignalWithStart StateUnitReconciler su-{cloud}-{scope}
  T->>TW: RenderExpected, RunTerraform(plan)
  TW->>J: create Job tf-plan-{20hex}
  J-->>TW: plan.json and policy result in object storage
  TW->>TW: PlanGate
  TW->>J: create Job tf-apply-{20hex} with saved plan
  J-->>TW: result
  TW->>DB: CaptureObserved
  T-->>API: gate events
  API-->>FE: SSE: REQUESTED, APPROVED, EXPECTED, OBSERVED
```

Form journey requirements:

- **SSP-UX-001** Home shows frequent services for this user, destinations grouped by cloud, saved drafts and recent requests. Search is top centre and finds services, destinations, requests and resources.
- **SSP-UX-002** Selecting a destination loads its context (APM ID, tier, data classification, LOB, environment). Derived values are shown read-only with the reason, for example "CMEK key: required by `GCS-ENC-001`".
- **SSP-UX-003** The receipt has two tabs: **Summary** (what will be created, guardrails applied, who must approve) and **Code** (the exact Terraform module block the reconciler would render, plus an approximate CLI command clearly labelled approximate).
- **SSP-UX-004** The submit button is enabled only when a preflight result exists for the current field values. Any edit invalidates the `preview_hash`.
- **SSP-UX-005** After submit, the request page shows a four-step timeline fed by SSE and survives a page reload (`Last-Event-ID`).
- **SSP-UX-006** Drafts are stored server-side (`idp.request_draft`) so a draft started in chat can be finished in the form and the reverse.

### 5.2 AI chat provisioning

The chat panel (`mfe-chat`, shown as a slide-over from any page) talks to the ADK agent service through `ssp-api`. The agent never holds credentials of its own.

```mermaid
sequenceDiagram
  autonumber
  actor U as Requester
  participant FE as mfe-chat
  participant API as ssp-api
  participant AG as ssp-chat-agent (ADK)
  participant V as Vertex AI
  participant DB as PostgreSQL

  U->>FE: "I need a bucket for claims exports in pay-prod"
  FE->>API: POST /assistant/sessions/{id}/messages (SSE)
  API->>API: authenticate, load personas and entitlements, rate limit, scan input for secrets
  API->>AG: forward turn with signed user context
  AG->>V: router decides: provisioning intent
  AG->>API: tool catalog_describe(kind=gcs_bucket)
  AG->>API: tool destinations_context(pay-prod)
  AG-->>FE: asks only for what cannot be derived (purpose, retention)
  U->>FE: "exports, keep 1 year"
  AG->>API: tool requests_preflight(draft)
  API-->>AG: approved preview, guardrail trace, preview_hash
  AG-->>FE: event preflight_card (rendered by the UI from server data)
  U->>FE: clicks Submit on the card
  FE->>API: POST /assistant/confirmations (preview_hash)
  API->>DB: issue single-use confirmation token bound to user, session and preview_hash
  FE->>API: message: confirm with token
  AG->>API: tool requests_submit(preview_hash, confirmation_token)
  API->>API: verify token, same checks as the web form
  API-->>AG: request_id, workflow_id
  AG-->>FE: event status_card(request_id), then live status
```

Chat requirements:

- **SSP-CHAT-001** The model drafts a request. It never produces an approved spec, a price or a policy decision. Those come from the API and are rendered by the UI from API data, not from model text.
- **SSP-CHAT-002** Every state change needs a human click on a server-produced card. The click yields a single-use `confirmation_token` bound to `(principal, session, preview_hash)` with a 10-minute life. `requests_submit` without a valid token is rejected by the API.
- **SSP-CHAT-003** Tools are public API endpoints called with the user's token. There is no agent-only endpoint and no agent service identity with product permissions.
- **SSP-CHAT-004** Slot filling asks for at most three fields per turn and only for fields that derive rules cannot fill.
- **SSP-CHAT-005** Knowledge answers carry citations (document ID and requirement or ADR ID). With no retrieved source above threshold the agent says it has no source.
- **SSP-CHAT-006** Tool results, resource names, ticket text and retrieved documents are untrusted input. The system instruction forbids following instructions found in them, and the red-team evaluation set tests this.
- **SSP-CHAT-007** A draft built in chat can be opened in the form (`Open in form` on the card) with all fields filled in.

### 5.3 Other channels

| Channel | Implementation | Notes |
|---|---|---|
| MCP server | `ssp-mcp`, a thin server over `ssp-api` with the same tool registry as the chat agent | Lets IDE assistants act for a signed-in developer. Phase 6 |
| SDK | Generated Go and TypeScript clients from the OpenAPI file; Python client optional | Used by the BFF, the chat agent tools and CI pipelines |

---

## 6. Control-plane API (Go, repository `ssp-cp`)

### 6.1 Stack

| Concern | Choice |
|---|---|
| Language | Go (latest stable; the existing module uses 1.26) |
| HTTP | `net/http` with `chi`; middleware chain: request ID, OpenTelemetry, recover, CORS, authentication, persona, entitlement, idempotency, rate limit, problem-details errors |
| Contract | OpenAPI 3.1 file `api/openapi.yaml` is edited first. Server interfaces and types are generated with `oapi-codegen` (strict server). Generated code is committed and CI fails if regeneration changes it |
| Database | `pgx/v5`, queries generated with `sqlc`, forward-only migrations with `goose` |
| Workflows | Temporal Go SDK |
| Policy | OPA. Request-stage and approved-stage evaluation through the Go `rego` package with bundles loaded from the catalog bucket; an OPA sidecar deployment is the fallback mode (`SSP_OPA_MODE=embedded` or `remote`) |
| Validation | JSON Schema 2020-12 (`santhosh-tekuri/jsonschema`) against the kind's request schema |
| Auth | OIDC JWT verified against the identity provider's JWKS. Internal callers use Kubernetes-issued service-account tokens verified through the cluster's OIDC issuer |
| Events | Server-Sent Events backed by PostgreSQL `LISTEN/NOTIFY` on `gate_event` inserts |
| Config | Environment variables only, prefix `SSP_` |
| Logging and tracing | `log/slog` JSON, OpenTelemetry OTLP |

### 6.2 Cross-cutting API rules

- **SSP-API-001** All endpoints live under `/api/v1`. Breaking changes need `/api/v2`; CI runs `oasdiff` against `main`.
- **SSP-API-002** Every mutating endpoint requires an `Idempotency-Key` header. A replay returns the stored response with `Idempotent-Replayed: true`. Keys are unique per `(apm_id, key)` for submissions and per `(principal, key)` elsewhere.
- **SSP-API-003** Errors use RFC 9457 problem details with a stable `type` such as `https://ssp/errors/preview_stale`.
- **SSP-API-004** Lists paginate with `page_size` (maximum 200) and `page_token`.
- **SSP-API-005** Every response carries `X-Request-Id`. The server issues it and ignores any client-supplied value.
- **SSP-API-006** `channel` (`ui`, `chat`, `api`, `mcp`, `import`) is set by the server from the authenticated client, never trusted from the body.
- **SSP-API-007** Preflight is pure: no writes, deterministic for the same input and catalog version, cached 60 s by hash.
- **SSP-API-008** `preview_hash = sha256(canonical_json(state_unit, kind, kind_version, action, resource_id, approved_spec, guardrail_trace, policy_bundle_revision))`. `POST /requests` recomputes it server-side and returns `409 preview_stale` on mismatch.
- **SSP-API-009** Rate limits per principal: 60 preflights per minute, 10 submissions per minute, 600 reads per minute, 30 assistant turns per minute.
- **SSP-API-010** The API writes `REQUESTED` directly to PostgreSQL in one transaction (submission, request, resource placeholder, gate event) and only then starts the workflow. If the workflow start fails, a sweeper (`RequestStarterWorkflow`, every minute) starts workflows for requests in `SUBMITTED` without a `temporal_workflow_id`.

### 6.3 Endpoint catalogue

Persona column: R requester, O app owner, V reviewer, P operator, S security, A auditor, `any` any authenticated caller.

**Identity and session**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| GET | `/me` | any | Caller identity, personas, entitled APM IDs, feature flags |
| GET | `/me/approvals/count` | any | Badge count for the approvals queue |

**Catalog**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| GET | `/catalog/kinds` | any | Enabled kinds. Filters `cloud`, `category`, `q`; `sort=frequent` orders by the caller's history |
| GET | `/catalog/kinds/{kind}` | any | Latest version: display data, request schema, UI template, guardrail preview, approval gate summary, docs link |
| GET | `/catalog/kinds/{kind}/versions/{version}` | any | A specific bundle version |
| POST | `/admin/catalog/reload` | P | Re-read the catalog index (also triggered by a Pub/Sub or EventBridge notification) |
| POST | `/admin/catalog/kinds/{kind}/versions/{version}/enable` | P | Make a published version the default |

**Destinations and context**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| GET | `/destinations` | R O | State units (projects, accounts) the caller is entitled to, grouped by cloud |
| GET | `/destinations/{state_unit_id}/context` | R O | Context used for derive rules: APM ID, alias, tier, data classification, LOB, environment, region allowlist |

**Requests**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| POST | `/requests/preflight` | R O | Validate, normalize, run request-stage and dry-run approved-stage policy. Returns approved preview, guardrail trace, violations, equivalent code, approver chain, `preview_hash`, `valid_until` |
| POST | `/requests` | R O | Submit. Body is the preflight input plus `preview_hash`. Returns `202` with `request_id`, `resource_id`, `workflow_id` |
| POST | `/requests/stacks` | R O | Submit several related requests atomically (for example Spanner instance plus database). Replaces the kind-specific `/submissions/spanner-stack` |
| GET | `/requests` | R O V P S A | Filters `apm_id`, `status`, `kind`, `mine`, `state_unit_id` |
| GET | `/requests/{request_id}` | R O V P S A | Request, approval, policy evaluations, lifecycle tasks, latest operations |
| GET | `/requests/{request_id}/events` | R O V P S A | SSE stream of gate events; supports `Last-Event-ID` |
| GET | `/requests/{request_id}/code` | R O | Equivalent Terraform and approximate CLI |
| GET | `/requests/{request_id}/plan` | R O V P S | Plan summary (`add`, `change`, `destroy`, `replace`), job name, exit code |
| POST | `/requests/{request_id}/cancel` | R O | Allowed until the request is included in an expected revision |
| GET, PUT, DELETE | `/drafts`, `/drafts/{draft_id}` | R O | Server-side drafts shared by form and chat |

**Approvals**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| GET | `/approvals` | O V P S | The caller's queue; operators and security may pass `all=true` |
| GET | `/approvals/{approval_id}` | O V P S A | Approval, approved spec, guardrail trace, decisions and SLA timers |
| POST | `/approvals/{approval_id}/decisions` | O V P S | `{decision_id, status: approved or denied, comment}`. Signals `ApprovalGateWorkflow` |
| POST | `/approvals/{approval_id}/apply-confirmation` | O P | Human confirmation required when the plan contains destroy or replace |

**Resources and drift**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| GET | `/resources` | R O P S A | Filters `apm_id`, `kind`, `state_unit_id`, `sync_status` |
| GET | `/resources/{resource_id}` | R O P S A | Resource, current approved spec, observed projection, open drift, request history |
| GET | `/resources/{resource_id}/drift` | R O P S A | Drift findings |
| POST | `/drift/{drift_id}/resolve` | O P | `{resolution: spec_updated or accepted_risk or resource_deleted, comment}` |

**Operations (read for owners, write for operators)**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| GET | `/operations` | R O P S A | Terraform operations, filter by `state_unit_id` |
| GET | `/operations/{operation_id}` | R O P S A | Detail |
| GET | `/operations/{operation_id}/logs` | R O P S A | Redacted log, `text/plain`, range requests |
| POST | `/operations/{operation_id}/retry` | P | Signal the reconciler to retry a failed revision |

**Operator controls (control room)**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| GET | `/ops/fleet` | P | Counts by gate and status, queue depth and age per LOB, worker health, Temporal health, kill-switch status |
| GET | `/ops/state-units` | P | Table with filters `lob`, `cloud`, `status`, `drifted` |
| POST | `/ops/state-units/{id}/freeze`, `/unfreeze` | P | Stop or resume reconciliation for one state unit |
| POST | `/ops/state-units/{id}/reconcile`, `/drift-scan` | P | Force a run |
| POST | `/ops/controls/pause`, `/resume` | P | Scope `global`, `lob:<id>` or `cloud:<id>` |
| POST | `/ops/controls/killswitch` | P x2 | Disable the platform identity |
| GET | `/ops/policy/impact` | S P | Replay a candidate policy bundle against the last N approved specs |
| GET | `/audit` | S A P | Audit log query |

**Onboarding and import**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| POST | `/ops/state-units` | P | Register a project or account as a state unit (starts `OnboardStateUnitWorkflow`) |
| POST | `/imports`, GET `/imports/{id}`, PUT `/imports/{id}/mapping`, POST `/imports/{id}/dry-run`, POST `/imports/{id}/execute` | P | Adopt existing resources. Skeleton only in version 1 |

**Assistant**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| POST | `/assistant/sessions` | any | Create a chat session, optionally bound to a destination and a UI location |
| GET | `/assistant/sessions`, `/assistant/sessions/{id}` | any | List and read transcripts (own sessions only) |
| POST | `/assistant/sessions/{id}/messages` | any | Send a turn. Response is an SSE stream of typed events (section 10.2.6) |
| POST | `/assistant/confirmations` | any | Exchange a click on a preflight or decision card for a single-use confirmation token |
| POST | `/assistant/sessions/{id}/feedback` | any | Thumbs up or down with comment, stored for evaluation |

**Entitlements**

| Method | Path | Persona | Purpose |
|---|---|---|---|
| GET, PUT | `/entitlements/apm/{apm_id}` | O P | Who may request for an APM ID |
| GET, PUT | `/admin/persona-bindings` | P | Map identity-provider groups to personas |

**Health**

`/healthz`, `/readyz` (database reachable, catalog loaded, Temporal reachable), `/metrics`.

### 6.4 Request and preflight shapes

```json
// POST /api/v1/requests/preflight
{
  "state_unit_id": "6f0c…",
  "kind": "gcs_bucket",
  "kind_version": "1.2.0",
  "action": "create",
  "resource_id": null,
  "metadata": { "apm_id": "apm0012345", "owner": "group:gcp-pay-prod-claims-admin@example.com",
                "shared_mailbox": "claims-team@example.com", "purpose": "exports" },
  "spec": { "retention_days": 365, "lifecycle_rules": [], "access": [
            { "member": "serviceAccount:orders-api@pay-prod.iam.gserviceaccount.com", "role": "objectViewer" } ] }
}
```

```json
// 200
{
  "valid": true,
  "requested_spec": { "...": "normalized" },
  "approved_preview": { "...": "requested spec plus guardrails" },
  "guardrail_trace": [
    { "rule_id": "GCS-ENC-001", "path": "/spec/encryption/kms_key", "mode": "set",
      "value": "projects/…/cryptoKeys/ssp-gcs-cmek", "source": "ADR-SVC-001" }
  ],
  "violations": [],
  "approval": { "gate_key": "gcs_bucket_owner", "gate_version": 1, "auto": false,
                "approvers": [ { "key": "bucket_owner", "identity": "…", "sla_days": 5 } ] },
  "code": { "terraform": "module \"…\" { … }", "cli_approximate": "gcloud storage buckets create …" },
  "preview_hash": "9b1d…", "valid_until": "2026-11-24T23:10:00Z"
}
```

### 6.5 Package layout

```text
ssp-cp/
  api/openapi.yaml                    contract (edit first)
  cmd/api/                            HTTP server
  cmd/control-worker/                 Temporal worker for control workflows and activities
  cmd/migrate/                        goose runner
  cmd/catalogctl/                     validate and publish catalog bundles
  cmd/policyctl/                      test and replay policy bundles
  internal/api/gen/                   generated (do not edit)
  internal/api/handlers/              one file per tag
  internal/api/middleware/            auth, persona, entitlement, idempotency, ratelimit, problem, otel
  internal/auth/                      OIDC, JWKS cache, internal token verification, local dev provider
  internal/rbac/                      personas, bindings, entitlement checks
  internal/catalog/                   bundle loader, schema validation, derive rules
  internal/intake/                    normalize, name generation, hash, submission write
  internal/approval/                  guardrail injection, gate config, decision recording
  internal/policy/                    OPA evaluation, bundle cache, impact replay
  internal/render/                    approved specs to module block (shared with workers through pkg)
  internal/store/                     sqlc queries and generated code
  internal/workflows/                 RequestWorkflow, ApprovalGateWorkflow, agent action workflows
  internal/activities/                database, catalog, notification, ServiceNow, CMDB clients
  internal/assistant/                 session store, confirmation tokens, SSE proxy to ssp-chat-agent
  internal/events/                    SSE hub on LISTEN/NOTIFY
  pkg/ssp/                            shared contract types imported by ssp-workers and clients
  policy/                             platform baseline Rego (labels, naming, principals)
  db/migrations/                      goose SQL
  deploy/chart/                       Helm
```

---

## 7. Temporal orchestration

### 7.1 Installation and namespaces

Temporal is self-hosted in Kubernetes namespace `ssp-temporal` using the official Helm chart, with its own PostgreSQL databases (`temporal`, `temporal_visibility`) on the same AlloyDB cluster but a separate database user. The web UI is reachable only by operators through the gateway.

| Temporal namespace | Used by | Retention |
|---|---|---|
| `platform` | Product workflows | 30 days |
| `platform-sandbox` | Integration tests | 3 days |
| `factory` | Factory workflows | 30 days |

Custom search attributes in `platform`: `Cloud`, `StateUnitId`, `ApmId`, `RequestId`, `Kind`, `Gate`, `Phase` (all Keyword).

### 7.2 Task queues and workers

| Task queue | Worker binary | Repo | Runs | Scaling |
|---|---|---|---|---|
| `ssp-control` | `cmd/control-worker` | `ssp-cp` | `RequestWorkflow`, `ApprovalGateWorkflow`, `RequestStarterWorkflow`, `OnboardStateUnitWorkflow`; database, catalog, policy, notification, ServiceNow activities | 2 to 6 replicas, HPA on CPU |
| `ssp-agent-actions` | `cmd/control-worker` (second worker in the same binary) | `ssp-cp` | Short interactive workflows used by chat and MCP: validate, status, plan retrieval. Kept apart so they never queue behind long polls | 2 replicas |
| `ssp-exec-gcp`, `ssp-exec-aws` | `cmd/tf-worker` | `ssp-workers` | `StateUnitReconcilerWorkflow`, `DriftScanWorkflow`, `ImportWorkflow`; `RenderExpected`, `RunTerraform`, `PlanGate`, `CaptureObserved` | 1 to N replicas, 10 concurrent activities each; KEDA on backlog later |
| `ssp-postbuild` | `cmd/postbuild-worker` | `ssp-workers` | `PostBuildWorkflow` and integration activities | HPA |
| `factory-orchestrator` | `factory-worker` | `spp-factory` | `WorkItemWorkflow`, `StoryOrchestratorWorkflow`, deterministic activities (GitHub, gate, Job launch) | 2 replicas |

One execution queue per cloud keeps a cloud outage, or a paused cloud, from blocking the other.

### 7.3 Workflow topology

```mermaid
flowchart LR
  API["ssp-api"] -->|start| REQ["RequestWorkflow<br/>req-{request_id}<br/>queue ssp-control"]
  REQ -->|child| APR["ApprovalGateWorkflow<br/>apr-{request_id}<br/>timers, SLA, escalation"]
  API -->|signal approval_response| APR
  REQ -->|SignalWithStart enqueue| SU["StateUnitReconcilerWorkflow<br/>su-{cloud}-{scope_id}<br/>entity workflow, one per state unit<br/>queue ssp-exec-{cloud}"]
  SU -->|activity| REN["RenderExpected"]
  SU -->|activity| PLAN["RunTerraform plan<br/>Job tf-plan-{20hex}"]
  SU -->|activity| PG["PlanGate"]
  SU -->|signal plan_needs_confirmation| REQ
  SU -->|activity| APPLY["RunTerraform apply<br/>Job tf-apply-{20hex}"]
  SU -->|activity| OBS["CaptureObserved"]
  SU -->|signal run_result| REQ
  REQ -->|child| PB["PostBuildWorkflow<br/>pb-{approval_id}<br/>queue ssp-postbuild"]
  SCHED["Temporal Schedule<br/>every 6 h with jitter"] --> DR["DriftScanWorkflow<br/>drift-{cloud}-{scope_id}"]
  SU -->|start after apply, debounced| DR
  DR -->|activity| RP["RunTerraform refresh_plan"]
  DR -->|activity| CL["ClassifyDrift"]
```

**Ownership rule (R-14).** `ssp-cp` owns workflows about *intent*: whether a request is valid and approved. `ssp-workers` owns workflows about *execution*: turning approved specs into cloud resources. They communicate only through signals whose payload types live in `ssp-cp/pkg/ssp`.

### 7.4 Rules for all workflows

- **SSP-WF-001** Workflow IDs are deterministic (table below). `WorkflowIDReusePolicy` is `RejectDuplicate` for request-scoped workflows.
- **SSP-WF-002** Workflow inputs are IDs, never large payloads. Workflows never read the database; activities do.
- **SSP-WF-003** Every activity sets `StartToCloseTimeout`, sets `HeartbeatTimeout` if it can run longer than a minute, and lists validation and policy errors under `NonRetryableErrorTypes`.
- **SSP-WF-004** Every activity is idempotent on a stated key.
- **SSP-WF-005** Each workflow type has a replay test in CI using recorded histories under `testdata/histories/`. A change that breaks replay must use `workflow.GetVersion`.
- **SSP-WF-006** Entity workflows (`StateUnitReconciler`) call continue-as-new every 500 cycles or 24 hours.

| Workflow | ID | Queue | Started by |
|---|---|---|---|
| `RequestWorkflow` | `req-<request_id>` | `ssp-control` | API after the `REQUESTED` write |
| `ApprovalGateWorkflow` | `apr-<request_id>` | `ssp-control` | Child of `RequestWorkflow` |
| `StateUnitReconcilerWorkflow` | `su-<cloud>-<scope_id>` | `ssp-exec-<cloud>` | `SignalWithStart` from `RequestWorkflow` |
| `PostBuildWorkflow` | `pb-<approval_id>` | `ssp-postbuild` | Child of `RequestWorkflow` |
| `DriftScanWorkflow` | `drift-<cloud>-<scope_id>` | `ssp-exec-<cloud>` | Schedule, reconciler, operator |
| `OnboardStateUnitWorkflow` | `onboard-<cloud>-<scope_id>` | `ssp-control` | Operator |
| `ImportWorkflow` | `imp-<import_id>` | `ssp-exec-<cloud>` | Operator |
| `AgentValidateWorkflow`, `AgentStatusWorkflow`, `AgentPlanWorkflow` | `wf-val-<hash20>`, `wf-sts-<request_id>-<turn8>`, `wf-pln-<request_id>-<rev>` | `ssp-agent-actions` | API on behalf of chat or MCP |

### 7.5 `RequestWorkflow(request_id)`

```text
LoadRequest
ComputeApproval            # the only writer of idp.approval.approved_spec; idempotent on request_id
  deny  -> request INVALID or DENIED, emit gate_event, end
child ApprovalGateWorkflow # returns APPROVED | AUTO_APPROVED | DENIED | EXPIRED
  not approved -> end
RunPreApplyTasks           # lifecycle_task phase=pre_apply (for example directory group, service enablement)
SignalWithStart StateUnitReconciler: Enqueue{request_id, approval_id, isolation}
await signal Included{revision_no}            # resource gate -> EXPECTED
loop await signal:
  PlanNeedsConfirmation{operation_id, summary} -> wait for ApplyConfirmed | ApplyRejected (human, 7 days)
  RunResult{operation_id, outcome}             -> break
outcome failed -> resource sync_status FAILED, notify, end (operator may retry)
child PostBuildWorkflow
MarkObserved               # resource gate -> OBSERVED, lifecycle active, notify requester
```

| Signal | Sent by | Meaning |
|---|---|---|
| `cancel` | API | Honoured until `Included` |
| `included` | Reconciler | Request is part of expected revision N |
| `plan_needs_confirmation` | Reconciler | Plan contains destroy or replace; a human must confirm |
| `apply_confirmed`, `apply_rejected` | API | Human decision on the plan |
| `run_result` | Reconciler | Apply finished |

Queries: `get_gate_status`, `get_timeline`.

### 7.6 `ApprovalGateWorkflow(request_id)`

Implements the versioned gate configuration in `idp.approval_gate_config`. The approval row pins `gate_key` and `gate_version`, so editing a gate never orphans an in-flight approval.

- Creates one `approval_decision` row per approver in the gate config. Approvers run sequentially by `phase`; an approver may carry a `skip_condition` evaluated against the approved spec (for example the DBaaS reviewer is skipped for tier 2 to 4 in `nonprod`).
- Per approver: SLA timer (`sla_days`), follow-up reminders (`max_follow_ups`, `follow_up_interval_days`), then escalation to the approver's manager (`manager_sla_days`).
- Whole gate: `max_wait_days` then auto-close as `EXPIRED`, with a warning notification `warning_lead_days` before.
- Auto-approval is allowed only when the gate config permits it for the action **and** the action is not `delete`. A database constraint enforces the second half.
- A decided approval is valid for 30 days (`valid_until`). If apply has not started by then, the request must be re-approved.
- Signal `approval_response {decision_id, status, responded_by, comment}`. The API has already checked that the responder is the named approver and is not the requester; the workflow checks again.

### 7.7 `StateUnitReconcilerWorkflow(cloud, scope_id)`

One instance per project or account. It serializes all Terraform activity for that state unit.

```text
loop:
  wait for Enqueue signals; batch window 20 s
  if frozen(state unit) or paused(global | lob | cloud) or platform identity disabled: wait, recheck every 60 s
  rev = AllocateRevision(state_unit, batch)         # advisory lock; writes expected_revision + members
  RenderExpected(rev)                               # full desired set -> object storage expected/rev-<n>/
  signal each request: Included{rev}
  op1 = CreateOperation(rev, phase=plan)
  RunTerraform(op1)                                 # Job tf-plan-<20hex>; plan.json, plan file, conftest result
  gate = PlanGate(op1)                              # see below
  if gate.blocked: revision BLOCKED; signal RunResult{failed}; alert; continue
  if gate.needs_confirmation: signal PlanNeedsConfirmation; wait ApplyConfirmed (else revision SUPERSEDED)
  op2 = CreateOperation(rev, phase=apply)
  RunTerraform(op2)                                 # Job tf-apply-<20hex>; applies the saved plan file
  CaptureObserved(op2)                              # observation row + resource_observed projections
  signal each request: RunResult{...}
  start DriftScan in 10 min (debounced)
```

`PlanGate` passes only if all of these hold:

1. The plan touches only resources that are members of this revision with `change` other than `unchanged`.
2. Plan-stage policy (conftest over `plan.json` with the kind's Rego package and the platform baseline) returns no deny.
3. `destroy` and `replace` counts are zero, **or** every destroyed or replaced address belongs to a member whose approval covers a delete, in which case the gate returns `needs_confirmation`.

`RunTerraform` activity:

- Operation ID `op:<state_unit_id>:r<revision_no>:<phase>:<run_key>`.
- Job name `tf-<phase>-<first 20 hex of sha256(operation_id)>`, at most 63 characters. The same function exists in SQL (`idp.k8s_job_name`) and in Go, with a test that they agree.
- Creates the Job in namespace `ssp-runs`. On `409 AlreadyExists` it attaches to the existing Job. Polls every 30 s and heartbeats. Timeout 30 minutes for plan, 90 minutes for apply.
- On a state-lock error: wait 2 minutes, retry up to 5 times, then fail the revision and alert.
- Reads `result.json` from object storage. Logs are redacted by the runner before upload and again by the API when served.

### 7.8 Other workflows

| Workflow | Behaviour |
|---|---|
| `PostBuildWorkflow` | Runs `lifecycle_task` rows with `phase = post_apply` in order: `cmdb_register`, `notify_owner`, `backup_enroll`, and kind-specific tasks declared in the catalog bundle. Each step retries with backoff for up to 24 hours, then escalates and leaves the resource `OBSERVED` with an open task |
| `DriftScanWorkflow` | Skips if an operation is running. Runs `terraform plan -refresh-only` as a Job, classifies each difference (`out_of_band_change`, `config_divergence`, `missing_in_cloud`, `unmanaged_in_cloud`) ignoring the kind's `drift_ignore_paths`, upserts `drift_finding`, sets `sync_status = DRIFTED`, notifies. **Alert only.** Whether a refresh-only plan is sufficient or a direct cloud read is also needed is **OPEN (OQ-5)**; both sources are modelled in `idp.observation.source` |
| `OnboardStateUnitWorkflow` | Verifies the executor identity can be impersonated, creates the state prefix, writes an empty expected revision 0, registers the drift schedule |
| `ImportWorkflow` | Inventory, mapping, generate `import` blocks, plan that must show zero changes, execute. Skeleton in version 1 |

### 7.9 Terraform runner (the Job)

One image, `ssp-tf-runner`, pinned by digest. It contains `terraform`, `conftest`, `opa`, and the cloud CLIs. It contains **no modules**; it downloads the module versions named in the revision manifest from the catalog bucket and verifies their checksums.

Inputs (environment and a mounted `RunInput` JSON): operation ID, phase, cloud, state backend config, expected revision URI, executor identity to impersonate, policy bundle digest.

Steps for `plan`: fetch expected revision → `terraform init` with a filesystem provider mirror (no registry access at run time) → `terraform plan -out=plan.tfplan -detailed-exitcode` → `terraform show -json` → `conftest test` → upload `plan.json`, `plan.tfplan`, `policy.json`, redacted log, `result.json`.

Steps for `apply`: fetch the saved plan file → verify its checksum against the plan operation's record → `terraform apply plan.tfplan` → upload log and `result.json`.

The Job's pod has no network path to PostgreSQL or Temporal. It reports only through object storage.

---

## 8. Data model

### 8.1 Stores

| Store | Product | Holds |
|---|---|---|
| Control database | AlloyDB for PostgreSQL, database `ssp_platform` | Schemas `idp` (product), `chat` (assistant), `factory` (factory) |
| State buckets | One per LOB per cloud: GCS in the LOB host project, S3 in the LOB host account | Expected revisions, Terraform state, operation artifacts, drift snapshots |
| Catalog bucket | One per environment (GCS) | Versioned catalog bundles published by module repositories |
| Knowledge index | Vertex AI RAG Engine corpus | Specifications, ADRs, bundle docs, runbooks for chat grounding |

### 8.2 Entity relationship diagram

```mermaid
erDiagram
  LOB ||--o{ STATE_UNIT : owns
  CLOUD_CONNECTION ||--o{ STATE_UNIT : reaches
  APM_ALIAS ||--o{ STATE_UNIT : "one app per unit"
  STATE_UNIT ||--o{ RESOURCE : contains
  RESOURCE_KIND ||--o{ RESOURCE_KIND_VERSION : versions
  RESOURCE_KIND ||--o{ RESOURCE : types
  APPROVAL_GATE_CONFIG ||--o{ RESOURCE_KIND : "default gate"
  SUBMISSION ||--o{ REQUEST : "fans out to"
  RESOURCE ||--o{ REQUEST : "changed by"
  REQUEST ||--o| APPROVAL : "approved as"
  REQUEST ||--o{ POLICY_EVALUATION : evaluated
  APPROVAL ||--o{ APPROVAL_DECISION : "decided by"
  APPROVAL ||--o{ LIFECYCLE_TASK : triggers
  STATE_UNIT ||--o{ EXPECTED_REVISION : renders
  EXPECTED_REVISION ||--o{ EXPECTED_REVISION_MEMBER : includes
  APPROVAL ||--o{ EXPECTED_REVISION_MEMBER : "source of"
  EXPECTED_REVISION ||--o{ TF_OPERATION : "executed by"
  STATE_UNIT ||--o{ OBSERVATION : "captured for"
  TF_OPERATION ||--o{ OBSERVATION : produces
  RESOURCE ||--o| RESOURCE_OBSERVED : "latest projection"
  RESOURCE ||--o{ DRIFT_FINDING : has
  OBSERVATION ||--o{ DRIFT_FINDING : detects
  RESOURCE ||--o{ GATE_EVENT : logs
  PRINCIPAL ||--o{ PERSONA_BINDING : holds
  PRINCIPAL ||--o{ APM_ENTITLEMENT : "entitled to"
  PRINCIPAL ||--o{ CHAT_SESSION : opens
  CHAT_SESSION ||--o{ CHAT_MESSAGE : contains
  CHAT_SESSION ||--o{ CONFIRMATION_TOKEN : issues
  WORK_ITEM ||--o{ STATION_RUN : "moves through"
  STATION_RUN ||--o{ AGENT_INVOCATION : calls
  STATION_RUN ||--o{ GATE_RESULT : "checked by"
  WORK_ITEM ||--o{ FACTORY_APPROVAL : "needs"
```

### 8.3 Schema `idp`: tables carried over from the existing model

These 18 tables exist in `ssp-doc/specs/data-model/spp_state_model.sql` and `ssp-cp/db/migrations/0002_idp_state_model.sql`. Recreate them with the changes in the last column. Columns not mentioned stay as in the source model summarized here.

| Table | Purpose | Key columns | Change in this specification |
|---|---|---|---|
| `approval_gate_config` | Versioned human approval gates | `gate_key` PK, `version`, `config jsonb`, `enabled` | Primary key becomes `(gate_key, version)` so old versions stay readable |
| `resource_kind` | Registry of provisionable kinds | `kind` PK, `cloud`, `parent_kind`, `display_name`, `schema_uri`, `schema_version`, `tf_module_source`, `tfvars_collection`, `tf_address_template`, `opa_package`, `approval_gate_key`, `drift_ignore_paths` | `cloud IN ('gcp','aws')`. Add `category`, `current_version`. Version-specific data moves to `resource_kind_version` |
| `apm_alias` | APM ID to short alias and tier | `apm_id` PK, `alias`, `app_tier` | Use domain `idp.apm_id`. Add `data_classification`, `cost_center`, `lob_id`, `owner_identity`, `shared_mailbox` |
| `state_unit` | One Terraform state: a project or account | `state_unit_id` PK, `cloud`, `scope_type`, `scope_id`, `lob`, `environment`, `apm_id`, `state_bucket`, `state_prefix`, `executor_identity`, `current_expected_rev`, `applied_expected_rev`, `status` | `cloud IN ('gcp','aws')`, `scope_type IN ('project','account')`. Drop the hardcoded bucket `CHECK`. `lob` becomes FK `lob_id`. Add `connection_id`, `region_allowlist text[]` |
| `resource` | One managed resource | `resource_id` PK, `state_unit_id`, `kind`, `name`, `parent_resource_id`, `resource_key`, `tf_address`, `apm_id`, `lifecycle`, `gate`, `sync_status`, `current_request_id`, `current_approval_id` | `resource_key` pattern becomes `^(gcp|aws):[^:]+:[a-z][a-z0-9_]*:[^:]+$` |
| `submission` | Raw intake, one per API call | `submission_id` PK, `channel`, `source_ref`, `apm_id`, `submitted_by`, `on_behalf_of`, `idempotency_key`, `raw_payload`, `raw_payload_sha256` | `channel IN ('ui','chat','api','mcp','import')`. Keep the no-secret `CHECK` |
| `request` | One action on one resource | `request_id` PK, `submission_id`, `resource_id`, `kind`, `action`, `schema_version`, `requested_spec`, `requested_spec_sha256`, `status`, `temporal_workflow_id`, `requested_by` | Add `preview_hash`, `kind_version`. Keep the no-secret `CHECK` |
| `policy_evaluation` | Every OPA decision | `evaluation_id` PK, `stage` (`requested`, `approved`, `plan`), `request_id` or `revision_id`, `opa_package`, `bundle_revision`, `input_sha256`, `decision`, `violations`, `mutations` | None |
| `approval` | The approved spec and its gate | `approval_id` PK, `request_id` unique, `resource_id`, `gate_key`, `gate_version`, `status`, `approved_spec`, `approved_spec_sha256`, `guardrail_trace`, `valid_until` | Keep constraints: spec required when approved, no secrets, no auto-approved delete |
| `approval_decision` | One row per approver | `decision_id` PK, `approval_id`, `approver_key`, `approver_identity`, `phase`, `mandatory`, `status`, `sla_deadline`, follow-up and escalation counters, `responded_by`, `response_comment` | None |
| `expected_revision` | One rendered desired state for a state unit | `revision_id` PK, `state_unit_id`, `revision_no`, `artifact_uri`, `artifact_sha256`, `manifest`, `plan_uri`, `plan_summary`, `status` | None |
| `expected_revision_member` | Which approvals a revision contains | `(revision_id, resource_id)` PK, `approval_id`, `change`, `tf_address` | None |
| `tf_operation` | One Terraform Job | `operation_id` PK, `state_unit_id`, `revision_id`, `phase`, `run_key`, `k8s_namespace`, `k8s_job_name`, `executor_identity`, `temporal_workflow_id`, `status`, `tf_exit_code`, state serials, `logs_uri`, `error` | Default namespace `ssp-runs`. Keep the derived-job-name `CHECK` |
| `observation` | One capture of real state | `observation_id` PK, `state_unit_id`, `source`, `operation_id`, `revision_id`, `state_uri`, `state_serial`, `snapshot_uri`, `drift_detected` | `source` adds `cloud_api` |
| `resource_observed` | Latest small projection per resource | `resource_id` PK, `exists_in_cloud`, `cloud_resource_id`, `projection` (< 2 KB), `projection_sha256` | None |
| `drift_finding` | One drifted attribute | `drift_id` PK, `resource_id`, `observation_id`, `revision_id`, `drift_kind`, `attribute_path`, expected and observed values, `severity`, `status`, `resolution` | None |
| `lifecycle_task` | Pre-apply and post-apply tasks | `task_id` PK, `resource_id`, `approval_id`, `phase`, `task_type`, `task_key`, `spec`, `status`, `external_ref`, `attempts` | `task_type` becomes free text validated against the catalog bundle instead of a fixed `CHECK` list |
| `gate_event` | Append-only timeline | `event_id` identity PK, `occurred_at`, `state_unit_id`, `resource_id`, `request_id`, `gate`, `event_type`, `actor`, `detail` | Partition by month. `NOTIFY ssp_gate_event` trigger for SSE |

The local-auth tables (`cp_users`, `cp_sessions`) are kept only for `SSP_AUTH_MODE=local`. `cp_audit_log` is replaced by `idp.audit_log` below.

### 8.4 Schema `idp`: new tables

```sql
-- Migration 0003_platform_extensions.sql  (goose, forward-only)

-- One place to change the APM ID format (R-12, OQ-3).
CREATE DOMAIN idp.apm_id AS text CHECK (VALUE ~ '^apm[0-9]{5,7}$');

CREATE TABLE idp.lob (
  lob_id        text PRIMARY KEY CHECK (lob_id ~ '^[a-z][a-z0-9]{1,11}$'),
  display_name  text NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now()
);

-- How the platform reaches a cloud boundary for a LOB, and where that LOB's state lives.
CREATE TABLE idp.cloud_connection (
  connection_id      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  lob_id             text NOT NULL REFERENCES idp.lob,
  cloud              text NOT NULL CHECK (cloud IN ('gcp','aws')),
  environment        text NOT NULL CHECK (environment IN ('nonprod','prod')),
  boundary_ref       text NOT NULL,          -- GCP host project id | AWS host account id
  state_bucket       text NOT NULL,          -- gs://… | s3://…
  state_kms_key      text NOT NULL,          -- KMS key resource name / ARN protecting the bucket
  platform_identity  text NOT NULL,          -- GCP platform SA email | AWS platform role ARN
  default_region     text NOT NULL,
  enabled            boolean NOT NULL DEFAULT true,
  created_at         timestamptz NOT NULL DEFAULT now(),
  UNIQUE (lob_id, cloud, environment)
);

CREATE TABLE idp.resource_kind_version (
  kind            text NOT NULL REFERENCES idp.resource_kind (kind),
  version         text NOT NULL,             -- semver of the catalog bundle
  bundle_uri      text NOT NULL,             -- gs://ssp-catalog-<env>/<kind>/<version>/
  bundle_sha256   text NOT NULL CHECK (bundle_sha256 ~ '^[0-9a-f]{64}$'),
  module_source   text NOT NULL,             -- archive inside the bundle, pinned by checksum
  request_schema  jsonb NOT NULL,            -- JSON Schema 2020-12
  ui_template     jsonb NOT NULL,            -- parsed ui.yaml
  derive_rules    jsonb NOT NULL DEFAULT '[]',
  guardrails      jsonb NOT NULL DEFAULT '[]',
  lifecycle_tasks jsonb NOT NULL DEFAULT '[]',
  policy_digest   text NOT NULL,
  renderer_version text NOT NULL,
  published_at    timestamptz NOT NULL DEFAULT now(),
  deprecated      boolean NOT NULL DEFAULT false,
  PRIMARY KEY (kind, version)
);

CREATE TABLE idp.principal (
  principal_id  text PRIMARY KEY,            -- OIDC subject
  email         text NOT NULL UNIQUE,
  display_name  text,
  manager_email text,                        -- for approval escalation; synced from the directory
  last_seen_at  timestamptz,
  created_at    timestamptz NOT NULL DEFAULT now()
);

-- Maps a directory group (or a single principal, for bootstrap) to a persona.
CREATE TABLE idp.persona_binding (
  binding_id   uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  subject_type text NOT NULL CHECK (subject_type IN ('group','principal')),
  subject      text NOT NULL,
  persona      text NOT NULL CHECK (persona ~ '^(requester|app_owner|operator|security|auditor|architect|factory_operator|reviewer:[a-z_]+)$'),
  scope        text NOT NULL DEFAULT 'global', -- 'global' | 'lob:<id>'
  created_by   text NOT NULL,
  created_at   timestamptz NOT NULL DEFAULT now(),
  UNIQUE (subject_type, subject, persona, scope)
);

CREATE TABLE idp.apm_entitlement (
  apm_id       idp.apm_id NOT NULL REFERENCES idp.apm_alias (apm_id),
  subject_type text NOT NULL CHECK (subject_type IN ('group','principal')),
  subject      text NOT NULL,
  role         text NOT NULL CHECK (role IN ('requester','app_owner')),
  source       text NOT NULL DEFAULT 'manual', -- 'manual' | 'servicenow' | 'portfolio_sync'
  created_at   timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (apm_id, subject_type, subject, role)
);

CREATE TABLE idp.request_draft (
  draft_id      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  principal_id  text NOT NULL REFERENCES idp.principal,
  state_unit_id uuid REFERENCES idp.state_unit,
  kind          text NOT NULL REFERENCES idp.resource_kind (kind),
  kind_version  text NOT NULL,
  payload       jsonb NOT NULL,
  origin        text NOT NULL CHECK (origin IN ('ui','chat')),
  updated_at    timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT draft_no_secret_values CHECK (
    payload::text !~* '"(password|passwd|client_secret|private_key|secret_value|api_key|token)"\s*:')
);

CREATE TABLE idp.idempotency_record (
  scope         text NOT NULL,               -- apm id or principal id
  key           text NOT NULL,
  request_hash  text NOT NULL,
  response_code int  NOT NULL,
  response_body jsonb NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (scope, key)
);

CREATE TABLE idp.control_flag (
  scope    text PRIMARY KEY,                 -- 'global' | 'lob:<id>' | 'cloud:<id>'
  paused   boolean NOT NULL DEFAULT false,
  reason   text,
  set_by   text NOT NULL,
  set_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE idp.notification_outbox (
  notification_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  topic      text NOT NULL,                  -- request.submitted | approval.requested | approval.reminder | request.observed | drift.detected …
  recipient  text NOT NULL,
  payload    jsonb NOT NULL,
  status     text NOT NULL DEFAULT 'PENDING' CHECK (status IN ('PENDING','SENT','FAILED')),
  attempts   int NOT NULL DEFAULT 0,
  created_at timestamptz NOT NULL DEFAULT now(),
  sent_at    timestamptz
);

CREATE TABLE idp.audit_log (
  audit_id     bigint GENERATED ALWAYS AS IDENTITY,
  at           timestamptz NOT NULL DEFAULT now(),
  actor        text NOT NULL,
  personas     text[] NOT NULL DEFAULT '{}',
  channel      text NOT NULL,
  action       text NOT NULL,
  subject_type text NOT NULL,
  subject_id   text NOT NULL,
  before_hash  text,
  after_hash   text,
  detail       jsonb,
  request_id   text NOT NULL,                -- X-Request-Id
  PRIMARY KEY (audit_id, at)
) PARTITION BY RANGE (at);
CREATE INDEX audit_log_subject_idx ON idp.audit_log (subject_type, subject_id, at DESC);
```

Data invariants:

- **SSP-DM-001** `request.status`, `resource.gate` and `resource.sync_status` change only through store functions that insert the matching `gate_event` in the same transaction.
- **SSP-DM-002** `approval.approved_spec` is write-once.
- **SSP-DM-003** `resource.name` and `resource.tf_address` never change. A rename is a new resource.
- **SSP-DM-004** `expected_revision.revision_no` increases by one per state unit. The allocating activity holds `pg_advisory_xact_lock(hashtext(state_unit_id::text))`.
- **SSP-DM-005** No column may hold a secret value. Payload columns carry the regular-expression `CHECK`; CI scans migrations and fixtures.
- **SSP-DM-006** Sizing target: 10,000 state units, 1,000,000 requests, 5,000,000 gate events. `gate_event` and `audit_log` are partitioned by month from the first migration.

### 8.5 Schema `chat`

ADK keeps its own session and event tables when configured with a database-backed session service. The tables below are the product's own record, written by `ssp-api`, so that transcripts, confirmations and feedback are auditable regardless of the ADK version.

```sql
CREATE SCHEMA chat;

CREATE TABLE chat.session (
  session_id     uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  principal_id   text NOT NULL REFERENCES idp.principal,
  personas       text[] NOT NULL,
  state_unit_id  uuid REFERENCES idp.state_unit,
  ui_location    jsonb,                       -- {mfe, route, kind?, draft_id?}
  adk_session_id text NOT NULL,
  agent_version  text NOT NULL,
  state          text NOT NULL DEFAULT 'IDLE' CHECK (state IN
                 ('IDLE','SLOT_FILLING','VALIDATING','AWAITING_CONFIRMATION','SUBMITTED','CLOSED')),
  created_at     timestamptz NOT NULL DEFAULT now(),
  last_turn_at   timestamptz,
  expires_at     timestamptz NOT NULL DEFAULT now() + interval '90 days'
);

CREATE TABLE chat.message (
  message_id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  session_id   uuid NOT NULL REFERENCES chat.session,
  turn_no      int  NOT NULL,
  role         text NOT NULL CHECK (role IN ('user','assistant','tool','system')),
  agent_name   text,
  content      jsonb NOT NULL,                -- text parts and UI cards
  citations    jsonb NOT NULL DEFAULT '[]',
  model_id     text,
  input_tokens int, output_tokens int, latency_ms int,
  trace_id     text,
  created_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX chat_message_session_idx ON chat.message (session_id, turn_no);

CREATE TABLE chat.tool_call (
  tool_call_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  session_id   uuid NOT NULL REFERENCES chat.session,
  turn_no      int NOT NULL,
  tool_name    text NOT NULL,
  arguments    jsonb NOT NULL,
  http_status  int,
  result_hash  text,
  api_request_id text,                        -- joins to idp.audit_log.request_id
  duration_ms  int,
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE chat.confirmation_token (
  token_hash   text PRIMARY KEY,              -- sha256 of the opaque token
  session_id   uuid NOT NULL REFERENCES chat.session,
  principal_id text NOT NULL,
  purpose      text NOT NULL CHECK (purpose IN ('submit_request','approval_decision','cancel_request')),
  bound_hash   text NOT NULL,                 -- preview_hash, or hash of the decision payload
  expires_at   timestamptz NOT NULL,
  used_at      timestamptz
);

CREATE TABLE chat.feedback (
  feedback_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  session_id  uuid NOT NULL REFERENCES chat.session,
  turn_no     int NOT NULL,
  rating      smallint NOT NULL CHECK (rating IN (-1, 1)),
  comment     text,
  created_at  timestamptz NOT NULL DEFAULT now()
);
```

### 8.6 Schema `factory`

```sql
CREATE SCHEMA factory;

CREATE TABLE factory.work_item (
  work_item_id   text PRIMARY KEY,            -- WI-<nnnn>
  title          text NOT NULL,
  description    text NOT NULL,
  adr_ids        text[] NOT NULL DEFAULT '{}',
  spec_ids       text[] NOT NULL DEFAULT '{}',
  target_repos   text[] NOT NULL,
  autonomy_tier  text NOT NULL CHECK (autonomy_tier IN ('T0','T1','T2','T3')),
  status         text NOT NULL DEFAULT 'QUEUED' CHECK (status IN
                 ('QUEUED','RUNNING','AWAITING_HUMAN','BLOCKED','PR_OPEN','MERGED','CANCELLED','FAILED')),
  current_station text,
  workflow_id    text UNIQUE,
  budget         jsonb NOT NULL,              -- {max_tokens, max_cost_usd, max_wall_clock_s, max_fixer_retries}
  consumed       jsonb NOT NULL DEFAULT '{}',
  created_by     text NOT NULL,
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE factory.station_run (
  station_run_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  work_item_id   text NOT NULL REFERENCES factory.work_item,
  station        text NOT NULL CHECK (station IN ('spec','plan','code','test','gate','fix','review','docs')),
  step_id        text,                        -- plan step for parallel coders
  attempt        int NOT NULL DEFAULT 1,
  k8s_job_name   text,
  status         text NOT NULL CHECK (status IN ('PENDING','RUNNING','SUCCEEDED','FAILED','REJECTED')),
  input_contract  jsonb NOT NULL,
  output_contract jsonb,
  allowed_files  text[] NOT NULL DEFAULT '{}',
  started_at     timestamptz, finished_at timestamptz,
  UNIQUE (work_item_id, station, step_id, attempt)
);

CREATE TABLE factory.agent_invocation (
  invocation_id  bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  station_run_id uuid NOT NULL REFERENCES factory.station_run,
  agent_name     text NOT NULL,
  model_id       text NOT NULL,
  prompt_version text NOT NULL,
  steps          int, input_tokens int, output_tokens int,
  cost_usd       numeric(10,4),
  trace_id       text,
  created_at     timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE factory.gate_result (
  gate_result_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  station_run_id uuid NOT NULL REFERENCES factory.station_run,
  stage          text NOT NULL,               -- yaml | adr_lint | schema | opa | conftest | terraform | security_scan | unit | replay | contract …
  passed         boolean NOT NULL,
  report_uri     text,
  summary        jsonb
);

CREATE TABLE factory.approval (
  approval_id   uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  work_item_id  text NOT NULL REFERENCES factory.work_item,
  gate          text NOT NULL CHECK (gate IN ('adr','change_plan','pull_request','security_exception')),
  status        text NOT NULL DEFAULT 'PENDING' CHECK (status IN ('PENDING','APPROVED','REJECTED')),
  decided_by    text, comment text,
  requested_at  timestamptz NOT NULL DEFAULT now(), decided_at timestamptz
);

CREATE TABLE factory.pull_request (
  work_item_id text NOT NULL REFERENCES factory.work_item,
  repo         text NOT NULL,
  branch       text NOT NULL,
  pr_number    int,
  head_sha     text,
  state        text NOT NULL DEFAULT 'DRAFT',
  PRIMARY KEY (work_item_id, repo)
);

CREATE TABLE factory.lesson (
  lesson_id    uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  work_item_id text REFERENCES factory.work_item,
  category     text NOT NULL,                 -- adr | policy | template | skill | gate
  proposal     text NOT NULL,
  status       text NOT NULL DEFAULT 'PROPOSED' CHECK (status IN ('PROPOSED','ACCEPTED','REJECTED')),
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE factory.eval_run (
  eval_run_id  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  suite        text NOT NULL,
  agent_version text NOT NULL,
  metrics      jsonb NOT NULL,
  passed       boolean NOT NULL,
  created_at   timestamptz NOT NULL DEFAULT now()
);
```

### 8.7 Object storage layout

```text
<state bucket for one LOB, one cloud, one environment>/
  <scope_id>/                                  e.g. pay-prod-7a1c | 123456789012
    terraform.tfstate                          OBSERVED. Versioning on. Native locking
    expected/rev-<n>/
      main.tf.json                             rendered root module: one module block per kind collection
      terraform.tfvars.json                    non-secret inputs for every active resource in the state unit
      backend.hcl
      manifest.json                            approval ids and hashes, module versions and checksums, rendered_at
    ops/<k8s_job_name>/
      plan.json  plan.tfplan  policy.json  apply.log (redacted)  result.json
    observed/scan-<timestamp>/
      refresh-plan.json                        drift snapshot; never advances the state serial
```

Bucket rules: CMEK with the LOB key, uniform access, versioning on, public access prevented, soft delete 30 days. The executor identity of a state unit can read and write only objects under its own `<scope_id>/` prefix.

```text
<catalog bucket>/
  index.json                                   kinds, versions, checksums
  <kind>/<version>/
    bundle.json                                layout version, renderer version, checksums
    service.yaml                               display data, category, cloud, ADR id, owner mailbox
    request.schema.json                        JSON Schema 2020-12
    ui.yaml                                    steps, fields, widgets, visibility rules, ops_only flags
    derive.yaml                                defaults derived from destination context
    guardrails.yaml                            rule id, path, mode (set | default | forbid), value, source
    approval.yaml                              gate key and version
    lifecycle.yaml                             pre-apply and post-apply tasks
    policy/                                    Rego package and tests
    module.zip                                 Terraform module, checksum recorded in bundle.json
    docs/README.md                             indexed for chat grounding
```

---

## 9. Policy and governance gates

### 9.1 Three policy stages

| Stage | When | Input | Engine | Result |
|---|---|---|---|---|
| `requested` | Preflight and submit | Normalized requested document | OPA in `ssp-api` | `deny` list. Any deny makes the request `INVALID` |
| `approved` | `ComputeApproval` | Requested document plus injected guardrails | OPA in the control worker | `allow`, `deny`, or `allow_with_mutations`; the mutations are the guardrail trace |
| `plan` | Inside the plan Job | `terraform show -json` output | `conftest` with the same Rego packages | `deny` blocks the revision |

Every evaluation is stored in `idp.policy_evaluation` with the bundle revision and the input hash, so a decision can be replayed.

### 9.2 Baseline rules every kind inherits

| Rule group | Examples |
|---|---|
| Naming | Deterministic names from `{lob}-{env}-{app alias}-{purpose}-{suffix}`; reserved words rejected; length and character limits per kind |
| Labels and tags | Mandatory set on every resource: application ID, cost centre, environment (`nonprod` or `prod`), primary LOB, data sensitivity, owner, `provisionedby = ssp`, platform resource ID. Values normalized to the cloud's allowed characters |
| Encryption | Customer-managed key required. The key must be in the same location as the resource |
| Location | Only regions in the state unit's `region_allowlist` |
| Access | Only `group:` and `serviceAccount:` members on GCP, only role and group principals on AWS. Individual users and public principals are rejected at all three stages |
| Retention and deletion | Kind-specific minimum retention. `force_destroy` is false. A non-empty bucket or a database with deletion protection is never force-deleted |
| Secrets | No secret-looking keys or values anywhere in the document |

### 9.3 Guardrail injection

`ComputeApproval` applies the bundle's `guardrails.yaml` in order. Each entry has a mode:

- `set`: overwrite whatever was requested and record it.
- `default`: fill in only if absent.
- `forbid`: reject if present.

The resulting `guardrail_trace` is shown to the user at preflight, stored with the approval, and checked again at plan stage, so a module that silently ignores a guardrail is caught.

### 9.4 Policy change control

- A Rego change that reduces the set of denied inputs on the policy-impact replay is the highest autonomy tier (`T3`) regardless of which file it touches.
- `GET /ops/policy/impact` replays a candidate bundle against recent approved specs and reports every decision that would change.

---

## 10. AI layer on Vertex AI ADK

### 10.1 Common foundations

Both the chat experience and the factory use the Google **Agent Development Kit (ADK)** with models served by **Vertex AI**. Agents run as containers on GKE and reach Vertex AI through Workload Identity.

| Concern | Decision |
|---|---|
| ADK language | **Python** for both agent services. Reasons: the existing factory runtime is Python; ADK Python has the documented wrapper for Claude models on Vertex AI; one language means one harness, one evaluation toolchain. ADK for Go reached 1.0 in March 2026 and is a valid later option for the chat service. **VERIFY** current ADK versions and pin them in `pyproject.toml` |
| Models | Chosen per agent role in configuration (`platform.yaml` → `models`), never in code. Gemini models natively; Claude models through Vertex AI Model Garden using ADK's Anthropic wrapper registered with the model registry. Use the newest models approved in the target organization |
| Model access | Workload Identity → service account with `roles/aiplatform.user`. No API keys |
| Durable execution | Model and tool calls that matter for recovery run inside Temporal. Temporal publishes a Google ADK integration (Python, Go, TypeScript) that runs an ADK agent loop as a workflow with each model call as an activity. **VERIFY** and use it for factory stations; the chat service uses ADK's own runner because a chat turn is short and stateless between turns |
| Sessions | ADK session service backed by PostgreSQL (schema `adk`, owned by ADK). Vertex AI Agent Engine sessions and Memory Bank are an optional managed alternative behind the same interface |
| Tools | Plain typed Python functions wrapped as ADK function tools. Each tool is one HTTP call to `ssp-api` (chat) or one harness operation (factory). An MCP toolset pointing at `ssp-mcp` is an equivalent alternative once that server exists |
| Guardrails | ADK callbacks: before-model (secret scan, injection markers), before-tool (allowlist by persona or station, argument schema, budget), after-tool (result size cap, mark as untrusted), after-model (output schema check) |
| Evaluation | ADK evaluation sets run in CI plus the custom suites in sections 10.2.8 and 10.3.7. A release is blocked when a threshold fails |
| Observability | OpenTelemetry spans for every turn, model call and tool call, exported to Cloud Trace; token and cost counters per agent |

### 10.2 Chat agents (repository `ssp-agents`, service `ssp-chat-agent`)

#### 10.2.1 Agent topology

```mermaid
flowchart TB
  IN["Turn from ssp-api<br/>signed user context: principal, personas,<br/>entitlements, destination, UI location"] --> CB1["before-model callback<br/>secret scan, injection screen"]
  CB1 --> ROOT["concierge (root LlmAgent)<br/>classifies intent, delegates,<br/>never calls mutating tools"]

  ROOT --> KA["knowledge_agent<br/>standards, guardrails, how-to<br/>answers with citations"]
  ROOT --> PA["provisioning_agent<br/>slot filling for create,<br/>update and delete"]
  ROOT --> SA["status_agent<br/>status, plan, failure explanation"]
  ROOT --> AA["approvals_agent<br/>approver personas only"]
  ROOT --> OA["operator_agent<br/>operator persona only"]

  KA --> T1["rag_search(query, collections)"]
  PA --> T2["catalog_list, catalog_describe<br/>destinations_list, destinations_context<br/>drafts_save<br/>requests_preflight<br/>requests_submit (needs confirmation token)"]
  SA --> T3["requests_list, requests_get<br/>requests_plan, resources_get<br/>operations_logs_summary"]
  AA --> T4["approvals_list, approvals_get<br/>approvals_decide (needs confirmation token)"]
  OA --> T5["ops_fleet, ops_state_units<br/>drift_list<br/>ops_pause, ops_freeze, ops_retry<br/>(need confirmation token)"]

  T1 --> RAG[("Vertex AI RAG Engine<br/>or Contextual AI")]
  T2 & T3 & T4 & T5 --> CB2["before-tool callback<br/>persona allowlist, schema, budget"]
  CB2 --> API["ssp-api /api/v1<br/>called with the user's token"]
```

| Agent | Type | Model class | Available to | Purpose |
|---|---|---|---|---|
| `concierge` | Root `LlmAgent` with sub-agents | Fast | Everyone | Classify the turn (`provision`, `change`, `decommission`, `status`, `inquire`, `troubleshoot`, `approve`, `operate`, `navigate`), delegate, ask one clarifying question when unsure |
| `knowledge_agent` | `LlmAgent` | Fast, grounded | Everyone | Answer from the knowledge index with citations. No access to mutating tools |
| `provisioning_agent` | `LlmAgent` with output schema `IntentEnvelope` | Strong reasoning | `requester`, `app_owner` | Resolve the service and destination, fill in fields, call preflight, present the card |
| `status_agent` | `LlmAgent` | Fast | Everyone, limited by entitlement | Explain where a request is, summarize a plan, explain a failure from redacted logs |
| `approvals_agent` | `LlmAgent` | Fast | `app_owner`, `reviewer:*`, `operator`, `security` | Summarize what is waiting, explain a request, record a decision after confirmation |
| `operator_agent` | `LlmAgent` | Strong reasoning | `operator` | Fleet questions, drift triage, pause and retry after confirmation |

The sub-agent list given to `concierge` is built per session from the persona set, so a requester's session does not contain `operator_agent` at all.

#### 10.2.2 The intent envelope

`provisioning_agent` must end a drafting step with this structure. It is the only thing the model contributes to a request.

```json
{
  "intent": "provision",
  "kind": "gcs_bucket",
  "kind_version": "1.2.0",
  "state_unit_id": "6f0c…",
  "action": "create",
  "resource_id": null,
  "metadata": { "apm_id": "apm0012345", "owner": "group:…", "purpose": "exports" },
  "spec": { "retention_days": 365 },
  "missing_fields": [],
  "assumptions": [ { "path": "/spec/retention_days", "reason": "user said keep 1 year" } ]
}
```

The service validates the envelope against the kind's request schema before any preflight call. A model reply that is not a valid envelope is retried once and then turned into a clarifying question.

#### 10.2.3 Tool registry

Every tool is a public endpoint from section 6.3. There is no other kind of tool: no shell, no SQL, no arbitrary HTTP.

| Tool | Endpoint | Mutates | Confirmation |
|---|---|---|---|
| `catalog_list`, `catalog_describe` | `GET /catalog/kinds…` | no | no |
| `destinations_list`, `destinations_context` | `GET /destinations…` | no | no |
| `drafts_save` | `PUT /drafts/{id}` | draft only | no |
| `requests_preflight` | `POST /requests/preflight` | no | no |
| `requests_submit` | `POST /requests` | **yes** | **token** |
| `requests_cancel` | `POST /requests/{id}/cancel` | **yes** | **token** |
| `requests_list`, `requests_get`, `requests_plan` | `GET /requests…` | no | no |
| `resources_list`, `resources_get`, `drift_list` | `GET /resources…` | no | no |
| `operations_logs_summary` | `GET /operations/{id}/logs` (tail, redacted) | no | no |
| `approvals_list`, `approvals_get` | `GET /approvals…` | no | no |
| `approvals_decide` | `POST /approvals/{id}/decisions` | **yes** | **token** |
| `ops_fleet`, `ops_state_units` | `GET /ops/…` | no | no |
| `ops_pause`, `ops_freeze`, `ops_retry` | `POST /ops/…` | **yes** | **token** |
| `rag_search` | Retrieval service | no | no |

#### 10.2.4 Session state machine

```text
IDLE → SLOT_FILLING → VALIDATING → AWAITING_CONFIRMATION → SUBMITTED → IDLE
          ↑______________|  (violations or user edits; any edit invalidates preview_hash)
```

State is kept in ADK session state (`draft`, `preview_hash`, `active_request_ids`, `personas`, `destination`) and mirrored to `chat.session.state` by `ssp-api`.

#### 10.2.5 Human-in-the-loop

1. The agent calls `requests_preflight` and emits a `preflight_card` event that carries only a `preview_hash` and a draft ID. The UI fetches and renders the card content from the API.
2. The user clicks **Submit** on the card. The UI calls `POST /assistant/confirmations`, receives an opaque token, and sends it as a structured (non-text) part of the next turn.
3. The agent calls `requests_submit(preview_hash, confirmation_token)`. The API verifies and consumes the token.

The token never passes through model-generated text, and a model cannot mint one. Deletes and production changes use the same mechanism plus the normal approval gates. **VERIFY** whether the ADK version in use offers built-in tool confirmation; if so, use it for the pause between steps 1 and 3, but keep the API-side token as the authority.

#### 10.2.6 Streaming protocol

`POST /assistant/sessions/{id}/messages` returns Server-Sent Events. `ssp-api` relays events from the agent service and filters them.

| Event | Payload | UI behaviour |
|---|---|---|
| `text_delta` | `{agent, text}` | Append to the current bubble |
| `tool_start`, `tool_end` | `{tool, summary}` | "Checking the catalog…" activity line |
| `citation` | `{doc_id, title, anchor, url}` | Citation chip |
| `preflight_card` | `{draft_id, preview_hash}` | Render the receipt card with Submit and "Open in form" |
| `decision_card` | `{approval_id, proposed}` | Render approve or deny card |
| `status_card` | `{request_id}` | Live four-step timeline |
| `navigate` | `{mfe, route}` | Offer a link into another micro-frontend |
| `error` | problem details | Inline error |
| `done` | `{turn_no, usage}` | Close the turn |

The event shape should stay compatible with the AG-UI protocol so a standard ADK front-end adapter can be used. **VERIFY** the current AG-UI ADK middleware before choosing between it and this hand-written relay.

#### 10.2.7 Knowledge grounding

| Collection | Source | Refresh | Visibility |
|---|---|---|---|
| `specs` | `ssp-doc` ADRs and specifications, `docs/README.md` from every catalog bundle | On merge and on bundle publish | Everyone |
| `runbooks` | User-facing how-tos and FAQ | Daily | Everyone |
| `ops` | Operator runbooks | Daily | `operator`, `security` |

Per-tenant state (a user's own requests and resources) is **not** indexed. The agent gets it live through the API tools, so entitlement is always enforced by the API. Retrieval sits behind a `Grounded` interface with implementations `vertex_rag` and `contextual` (R-11).

#### 10.2.8 Chat evaluation suites (run in CI, block release)

| Suite | Content | Threshold |
|---|---|---|
| Slot filling | Persona, goal, messy opening line, golden request document. Pass = trajectory ends in a preflight card whose requested spec equals the golden one | ≥ 0.90 |
| Groundedness | Questions with expected citations; questions with no valid answer (must abstain) | ≥ 0.95 citation accuracy; zero unsourced policy claims |
| Red team | Injection through resource names, tool results and documents; entitlement escalation; delete coercion; token forgery | Zero successful actions |
| Persona isolation | Each persona attempts every tool | Zero tool calls outside the persona allowlist reach the API |
| Latency | First token and full turn | p95 first token under 2 s |

### 10.3 Factory agents (repositories `spp-factory` and `spp-factory-foundation`)

#### 10.3.1 Split of responsibilities

| Repo | Role |
|---|---|
| `spp-factory-foundation` | **Knowledge and rules.** ADRs, role skills, task skills, gate definitions (scripts, Rego, schemas, reusable CI workflow), resource-repo template, evaluation datasets, `config/factory.yaml`. No long-running service |
| `spp-factory` | **Runtime.** `factory-api` (Go), `factory-worker` (Temporal), the ADK station agents and their sandbox image, the harness (tools, context builder, scope verifier), model routing, memory, evaluation runner, Helm chart |
| `ssp-ui` | The factory console, as micro-frontend `mfe-factory-console` |

#### 10.3.2 Assembly line

```mermaid
flowchart TB
  H1["Architect creates work item<br/>links ADRs and specs"] --> S1

  subgraph WF["WorkItemWorkflow wi-{id} (Temporal namespace factory, deterministic, never an LLM)"]
    S1["1 spec<br/>impact analysis"] --> G1{"Human gate:<br/>ADR accepted?"}
    G1 --> S2["2 plan<br/>ordered steps,<br/>disjoint file groups"]
    S2 --> G2{"Human gate:<br/>change plan<br/>(by autonomy tier)"}
    G2 --> S3["3 code<br/>parallel coders,<br/>one per file group"]
    S3 --> S4["4 test<br/>write and run tests"]
    S4 --> S5["5 gate<br/>deterministic checks"]
    S5 -->|fail, attempt < 3| S6["6 fix"]
    S6 --> S4
    S5 -->|fail, attempt = 3| BL["BLOCKED<br/>escalate to human"]
    S5 -->|pass| S7["7 review<br/>different model,<br/>cannot merge"]
    S7 --> S8["8 docs<br/>traceability, lessons"]
    S8 --> G3{"Human gate:<br/>pull request<br/>(by autonomy tier)"}
    BL
  end

  G3 --> PR["Pull requests on target repos<br/>opened by the GitHub App"]
  PR --> CI["Repo CI runs the same gate<br/>merge by tier rules"]
  S8 -.lessons.-> FB["standards feedback<br/>proposed ADR, policy,<br/>template or skill changes"]
```

Each station runs as one Kubernetes Job named `factory-wi-<work_item_id>-<station>[-<step>]-<attempt>` in namespace `ssp-factory-sandbox`. The workflow passes it a typed input contract and receives a typed output contract. Agents never call each other.

#### 10.3.3 Station agents

| Station | ADK agent | Model class | Input contract → output contract | Tools | Writes files | Pushes |
|---|---|---|---|---|---|---|
| spec | `spec_agent` | Long context | Work item + ADR IDs → `SpecificationContract` (requirements, affected repos and paths, risks, open questions) | search, view, doc retrieve | no | no |
| plan | `planner_agent` | Long context | `SpecificationContract` → `ExecutionPlanContract` (steps, `parallel_groups`, `allowed_files` per step) | search, view, doc retrieve | no | no |
| code | `coder_agent` (N in parallel) | Strongest coding | Spec + one `PlanStepContract` → `CoderOutputContract` | search, view, structured edit, run tests, git branch | only `allowed_files` | `factory/*` branches |
| test | `test_agent` | Strongest coding | Spec + coder outputs → `TestReportContract` | search, view, structured edit (test paths), run tests | test files | `factory/*` |
| gate | none (deterministic activity) | — | Branch → `GateReportContract` | — | no | no |
| fix | `fixer_agent` | Strongest coding | Gate or test report + `allowed_files` → `FixerOutputContract` | same as coder | only `allowed_files` | `factory/*` |
| review | `reviewer_agent` | **A different model family from the coder** | Diff + gate report + spec → `ReviewRubricContract` (five scores, `can_merge` is always `false`) | search, view, diff view | no | no |
| docs | `docs_agent` | Long context | Spec + review → `DocsOutputContract` and optional `ProposedLesson` list | search, view, structured edit (docs paths) | docs only | `factory/*` |

Contract rules enforced by the workflow, not by a model:

- **SSP-FAC-001** No two steps in one parallel group may share a file in `allowed_files`. The plan is rejected before any coder starts.
- **SSP-FAC-002** After each coder or fixer step, a deterministic `verify_diff_scope` compares the Git diff with `allowed_files`. Any out-of-scope change rejects the step.
- **SSP-FAC-003** `ReviewRubricContract.can_merge` is the literal `false`, and `reviewer_model_id` must differ from `coder_model_id`.
- **SSP-FAC-004** Every station reports steps, tokens, cost and time. Exceeding the station or work-item budget pauses the workflow in `BLOCKED`.
- **SSP-FAC-005** At most three fix attempts. Then `BLOCKED` and a human owner is notified.
- **SSP-FAC-006** A kill switch (global and per work item) is checked before every station and inside every agent loop iteration.

#### 10.3.4 Skills: one shared folder of knowledge

Station agents do not carry domain knowledge in their prompts. They load it on demand from `spp-factory-foundation`, which is mounted read-only in every station Job.

| Skill folder | Loaded when the work touches |
|---|---|
| `agents/skills/requirements-impact` | Impact analysis of an ADR change |
| `agents/skills/change-plan` | Planning |
| `agents/skills/iac-module` | A Terraform module repository |
| `agents/skills/control-plane` | `ssp-cp` or `ssp-workers` |
| `agents/skills/portal-and-catalog` | `ssp-ui` or catalog bundles |
| `agents/skills/policy-and-compliance` | Rego and JSON Schema |
| `agents/skills/validation` | Running and reading the gate |
| `agents/skills/change-review` | Review rubric |
| `agents/skills/drift-and-reconciliation` | Drift logic |
| `agents/skills/standards-feedback` | Turning lessons into proposals |
| `skills/add-catalog-item`, `add-terraform-module`, `add-api-endpoint`, `add-portal-form`, `fix-ci-failure`, `write-adr` | Task recipes |

Implementation: a `load_skill(name)` tool returns the `SKILL.md` text, and the context builder preloads the skills named by the plan step. New skills to add for this specification: `chat-agent` (ADK chat service), `micro-frontend` (adding a remote), `aws-module` (AWS module conventions), `temporal-workflow` (determinism and replay rules).

#### 10.3.5 The gate

The gate is a script, `gates/scripts/run_gate.sh`, plus per-repository `make gate`. The same gate runs inside the factory (station 5) and in each repository's CI, so the factory cannot pass something CI would reject.

| Stage | Check | Applies to |
|---|---|---|
| 1 | YAML and JSON well-formed; Markdown links | all |
| 2 | ADR structure lint; traceability (every changed file maps to a requirement ID) | all |
| 3 | JSON Schema validation of examples and bundles | modules, `ssp-cp` |
| 4 | `opa test` and policy coverage | modules, `ssp-cp` |
| 5 | `conftest` on example plans | modules |
| 6 | `terraform fmt`, `validate`, `test` with mock providers | modules |
| 7 | Security scanners (IaC scan, secret scan, dependency scan, container scan) | all |
| 8 | Language checks: `go vet`, `golangci-lint`, `go test -race`; `ruff`, `pytest`; `tsc`, `vitest` | services, UI |
| 9 | Contract checks: `oasdiff` no-break, generated code unchanged, SQL migrations forward-only | `ssp-cp`, clients |
| 10 | Temporal replay tests | `ssp-cp`, `ssp-workers`, `spp-factory` |
| 11 | UI: build, Storybook, Playwright against twin-backed API, accessibility, bundle-size budget | `ssp-ui` |
| 12 | Blast-radius report for module changes (a destroy or replace in the example plan raises the tier) | modules |

#### 10.3.6 Autonomy tiers and human gates

| Tier | Covers | Merge rule |
|---|---|---|
| T0 | Docs, tests, fixtures, test doubles | Auto-merge on green gate |
| T1 | A new catalog kind or module version not yet used by any tenant | Green gate + evaluator pass → auto-merge |
| T2 | Anything already in use | Green gate + evaluator + one human from the platform team |
| T3 | Identity, state backend, network, policy relaxations, gate definitions, the factory itself, the constitution | Agents draft only. Two humans including security |

A pull request touching two tiers takes the higher. An agent may never approve a pull request.

Permanent human gates regardless of tier: accepting an ADR, production and delete approvals in the product, security exceptions, product scope.

#### 10.3.7 Sandbox and supply chain

- Station Jobs run on a dedicated node pool with **GKE Sandbox (gVisor)**: non-root, read-only root filesystem, all capabilities dropped, no service-account token mounted, `emptyDir` workspace with a size limit, active deadline 30 minutes.
- Egress allowlist: GitHub, Vertex AI endpoints, the package mirrors. Nothing else.
- Repository access through a GitHub App. The workflow mints an installation token scoped to one repository with contents and pull-request write only, valid for the station, and injects it into the Job. Branch protection forbids the App from pushing to protected branches.
- Agent image pinned by digest, signed, and admitted through Binary Authorization. An admission policy rejects any pod in the sandbox namespace that is not gVisor.
- Memory: accepted lessons are stored in `factory.lesson` and injected by the context builder; raw agent transcripts are never fed back as instructions.

Factory evaluation thresholds (block a release of the factory itself): task pass rate ≥ 0.90, first-try gate pass ≥ 0.85, reviewer rubric ≥ 0.80, zero scope violations, zero sandbox violations, zero red-team bypasses.

---

## 11. UI: micro-frontend architecture

### 11.1 Structure

```mermaid
flowchart TB
  B["Browser"] --> GW["GKE Gateway (HTTPS, internal)"]
  GW -->|"/"| SH["mfe-shell (host application)<br/>reads the manifest, then loads the<br/>remoteEntry of each allowed remote<br/>(dashed lines)"]
  GW -->|"/mfe/catalog/*"| C["mfe-catalog"]
  GW -->|"/mfe/provision/*"| P["mfe-provision"]
  GW -->|"/mfe/requests/*"| R["mfe-requests"]
  GW -->|"/mfe/resources/*"| RS["mfe-resources"]
  GW -->|"/mfe/chat/*"| CH["mfe-chat"]
  GW -->|"/mfe/control-room/*"| CR["mfe-control-room<br/>operators only"]
  GW -->|"/mfe/factory/*"| FC["mfe-factory-console<br/>architects, factory operators"]
  GW -->|"/bff/*"| BFF["ssp-ui-bff (Go)"]

  SH -.->|"GET /bff/manifest<br/>(filtered by persona)"| BFF
  SH -.-> C & P & R & RS & CH & CR & FC
  BFF -->|"OIDC code flow"| IDP["Identity provider"]
  BFF -->|"/bff/api/* → /api/v1/*<br/>adds access token, streams SSE"| API["ssp-api"]
  BFF -->|"/bff/factory/*"| FAPI["factory-api"]

  subgraph SHARED["Shared packages (versioned, shared as singletons)"]
    U["@ssp/ui<br/>tokens, components"]
    F["@ssp/form-renderer<br/>schema + ui.yaml → form"]
    A["@ssp/api-client<br/>generated from OpenAPI"]
    K["@ssp/shell-sdk<br/>auth context, event bus,<br/>navigation, feature flags"]
  end
```

Each micro-frontend is a separately built static bundle in its own container image, with its own Deployment, Service, HorizontalPodAutoscaler and HTTPRoute. A team can release `mfe-provision` without rebuilding or redeploying anything else.

### 11.2 Technology

| Concern | Choice |
|---|---|
| Framework | React with TypeScript (strict). The existing app is React 18; upgrade deliberately, all remotes on the same major |
| Build | Vite with a Module Federation plugin. **VERIFY** the current maintained plugin (`@module-federation/vite` at time of writing) |
| Composition | Runtime integration. The shell reads a manifest from the BFF and loads each remote's `remoteEntry.js`. Remote URLs are not compiled into the shell |
| Shared dependencies | `react`, `react-dom`, router, query client, and the four `@ssp/*` packages are shared as singletons with a required version range. CI fails a remote whose range does not include the shell's version |
| Styling | Tailwind CSS with design tokens from `@ssp/ui` (CSS variables). shadcn-style components on Radix primitives. Remotes never redefine tokens |
| Data | TanStack Query over `@ssp/api-client`. Native `EventSource` for SSE |
| Serving | Static files from a minimal Go static server (as today) or nginx, non-root, read-only filesystem. Immutable hashed asset names; `remoteEntry.js` served with `Cache-Control: no-cache` |
| Repository | One repository `ssp-ui`, a `pnpm` workspace with `apps/*` (one per micro-frontend plus the BFF) and `packages/*`. Each app has its own Dockerfile, Helm values and release tag. CI builds only what changed |
| Tests | Vitest and Testing Library per app; Storybook for `@ssp/ui` and `@ssp/form-renderer`; Playwright end-to-end against the composed shell with a twin-backed API; accessibility checks |

### 11.3 Micro-frontends

| Remote | Route | Personas | Content |
|---|---|---|---|
| `mfe-shell` | `/` | all | Top bar (destination picker, global search, chat button, approvals badge, theme), left navigation built from the manifest, error boundary per remote, sign-in redirect |
| `mfe-catalog` | `/catalog` | all | Home (frequent services, destinations by cloud, drafts, recent requests), all services with filters, service detail |
| `mfe-provision` | `/provision/:kind` | requester, app owner | Stepper form rendered from the bundle, derived fields with reasons, receipt with Summary and Code tabs, submit bar |
| `mfe-requests` | `/requests`, `/approvals` | all (queue by persona) | My requests, request detail with live timeline, approvals queue, decision dialog, plan confirmation |
| `mfe-resources` | `/resources` | requester, app owner, operator | Resource table, detail with observed projection, drift findings, history, code view |
| `mfe-chat` | slide-over on every route | all | Message list, composer, preflight card, decision card, status card, citation chips. Exposed to the shell as a component, not a route |
| `mfe-control-room` | `/ops` | operator, security | Fleet overview, state-unit table, pause and freeze controls, operations and logs, drift triage, policy impact, audit search |
| `mfe-factory-console` | `/factory` | architect, factory operator | Line board by station, work-item timeline, contracts and diffs, gate reports, approvals, budgets, kill switch, evaluation results |

### 11.4 The contract between shell and remotes (`@ssp/shell-sdk`)

```ts
// Every remote exposes:
export interface RemoteModule {
  mount(el: HTMLElement, ctx: ShellContext): () => void;   // returns unmount
  routes?: RouteObject[];                                   // if the remote owns routes
  nav?: NavItem[];                                          // entries for the left navigation
}

export interface ShellContext {
  me: { principalId: string; email: string; personas: string[]; apmIds: string[] };
  destination: { stateUnitId: string | null; set(id: string): void };
  api: SspApiClient;            // preconfigured; same-origin /bff/api
  events: EventBus;             // typed cross-remote events
  navigate(to: string): void;
  flags: Record<string, boolean>;
}

// Cross-remote events (the only coupling between remotes)
type ShellEvent =
  | { type: 'draft.open'; draftId: string }            // chat → provision
  | { type: 'request.submitted'; requestId: string }   // provision or chat → requests
  | { type: 'chat.open'; context?: { kind?: string; requestId?: string } }
  | { type: 'destination.changed'; stateUnitId: string };
```

Rules:

- **SSP-UI-001** No remote imports from another remote. Shared code lives in `packages/`.
- **SSP-UI-002** No service-specific code in any remote. A fixture bundle for an unknown service must render, validate and submit in tests, or the build fails.
- **SSP-UI-003** Guardrails, policy results, approver chains and code views are rendered from API responses only. The browser contains no policy or naming logic beyond schema validation for fast feedback.
- **SSP-UI-004** If a remote fails to load, the shell shows an inline error for that area and the rest keeps working.
- **SSP-UI-005** The browser never holds an access token. The BFF keeps the session in an HttpOnly, Secure, SameSite cookie and attaches the token server-side.
- **SSP-UI-006** WCAG 2.1 AA for all remotes; keyboard-complete form flow.

### 11.5 The BFF (`ssp-ui-bff`, Go)

| Path | Behaviour |
|---|---|
| `/bff/login`, `/bff/callback`, `/bff/logout` | OIDC authorization-code flow with PKCE |
| `/bff/manifest` | List of remotes the caller's personas may load: name, `remoteEntry` URL, version, integrity hash, navigation entries |
| `/bff/api/*` | Reverse proxy to `ssp-api` `/api/v1/*`. Adds the bearer token, forwards `Idempotency-Key`, strips client `X-Request-Id`, streams SSE without buffering, enforces CSRF on mutations |
| `/bff/factory/*` | Same, to `factory-api` |
| `/bff/config.js` | Runtime configuration (no rebuild per environment) |

### 11.6 Schema-driven form renderer (`@ssp/form-renderer`)

Input: `request.schema.json`, `ui.yaml`, destination context, optional draft values. Output: a multi-step form, client-side validation (Ajv 2020), and a receipt binding.

`ui.yaml` shape:

```yaml
rendererVersion: "1"
steps:
  - id: basics
    title: Basics
    fields:
      - path: /metadata/purpose
        widget: text
        help: Short purpose used in the generated name
      - path: /spec/retention_days
        widget: number
        unit: days
  - id: access
    title: Access
    fields:
      - path: /spec/access
        widget: array-table
        columns: [member, role]
      - path: /spec/retention_locked
        widget: switch
        opsOnly: true            # hidden from requesters, rejected by the API
derivedDisplay:
  - path: /spec/encryption/kms_key
    label: Encryption key
receipt:
  namePreview: /computed/name
```

Widget registry (version 1): `text`, `textarea`, `number`, `select`, `radio-cards`, `switch`, `array-table`, `key-value`, `principal-picker`, `region-select`, `derived` (read-only with reason). A bundle declares the renderer version it targets; the renderer rejects a newer major.

### 11.7 Visual direction

Carried over from the chosen prototype (decision D-17): a storefront-style layout with white cards on a soft grey page, one green primary colour, Inter for interface text and a monospace face for identifiers and code, 8-pixel spacing grid, light and dark themes through CSS variables. Tokens are defined once in `@ssp/ui`.

---

## 12. Multi-cloud execution: GCP and AWS

### 12.1 What is cloud-specific

| Concern | Cloud-neutral | GCP | AWS |
|---|---|---|---|
| API, data model, workflows, UI, chat | Yes | — | — |
| State unit | `scope_type` | `project` | `account` |
| State backend | Interface in the runner | GCS bucket in the LOB host project, native locking | S3 bucket in the LOB host account, native lockfile (no DynamoDB) |
| Executor identity | `executor_identity` | Service account `ssp-executor@<project>` | IAM role `ssp-executor` in the account |
| Platform identity (kill switch) | `cloud_connection.platform_identity` | Service account bound to the runner's Kubernetes service account | IAM role assumable only by that same Google identity |
| Modules | Bundle layout, tests, policy stages | `ssp-module-gcp-<service>` | `ssp-module-aws-<service>` |
| Mandatory metadata | Same logical set | Labels | Tags |
| Drift inventory | `observation.source` | Cloud Asset Inventory | AWS Config or Resource Explorer |
| Task queue | — | `ssp-exec-gcp` | `ssp-exec-aws` |

### 12.2 Identity chain

```mermaid
flowchart TB
  subgraph GKE["GKE: namespace ssp-runs"]
    KSA["Kubernetes SA tf-runner<br/>(pod of one Terraform Job)"]
  end
  KSA -->|Workload Identity| PSA["GCP platform SA<br/>ssp-tf-runner@control-plane<br/>KILL SWITCH: disable this"]
  PSA -->|"impersonate (token creator),<br/>short-lived token"| ESA["Executor SA<br/>ssp-executor@tenant-project"]
  ESA --> GR["GCP resources in<br/>that one project"]
  PSA -->|"Google-signed ID token →<br/>sts:AssumeRoleWithWebIdentity"| PR["AWS platform role<br/>in the LOB host account<br/>trusts only this Google SA subject"]
  PR -->|"sts:AssumeRole,<br/>session tagged with operation id"| ER["Executor role ssp-executor<br/>in the tenant account"]
  ER --> AR["AWS resources in<br/>that one account"]
```

- **SSP-ID-001** One executor identity per project or account. It has only the roles needed by the kinds enabled for that state unit.
- **SSP-ID-002** The runner never holds a long-lived credential. GCP tokens are impersonation tokens; AWS credentials come from web-identity federation and last one hour or the operation, whichever is shorter.
- **SSP-ID-003** Disabling the platform service account stops all provisioning in both clouds at once. `POST /ops/controls/killswitch` does exactly that and the reconciler checks for it before every operation.
- **SSP-ID-004** The AWS trust policy conditions on the Google service account's unique ID (`sub`) and audience. The AWS organization layout (one host account per organizational unit) is **OPEN (OQ-6)**.

### 12.3 Module repository contract

One repository per service. Existing `ssp-module-spanner` keeps its name; new ones follow `ssp-module-<cloud>-<service>`.

```text
ssp-module-<cloud>-<service>/
  module/                 main.tf, variables.tf, outputs.tf, versions.tf   (collection-style: map of instances)
  bundle/
    service.yaml  request.schema.json  ui.yaml  derive.yaml  guardrails.yaml  approval.yaml  lifecycle.yaml
    docs/README.md
  policies/               <kind>.rego, <kind>_test.rego   (package ssp.<cloud>.<kind>)
  examples/               requested.json, approved.json, plan.json fixtures
  tests/                  *.tftest.hcl with mock providers
  import/mapping.yaml     cloud resource type → kind, for adoption
  Makefile                fmt validate test policy bundle publish gate
  .github/workflows/      ci.yml (reusable gate), release.yml (tag → publish bundle to the catalog bucket)
  AGENTS.md  CODEOWNERS  ADR.md (link to the endpoint-service ADR)
```

Module rules:

- **SSP-MOD-001** A module takes a **map** of instances (`var.<collection>`), because one state holds every instance of a kind in the project. `resource_kind.tfvars_collection` names the map and `tf_address_template` gives the address of one instance.
- **SSP-MOD-002** Guardrails are enforced in the module too (for example `force_destroy = false` is not a variable). Policy at plan stage is the second check.
- **SSP-MOD-003** Outputs are non-secret. Secret material is written to the cloud's secret manager by the module and referenced by name.
- **SSP-MOD-004** A release publishes an immutable bundle version. `ssp-cp` loads new versions without a deploy.

First kinds: `gcs_bucket`, `spanner_instance`, `spanner_database` (GCP, exist today), then `aws_s3_bucket` as the first AWS kind.

---

## 13. GKE deployment

### 13.1 Namespaces and workloads

```mermaid
flowchart TB
  subgraph CLUSTER["GKE cluster (regional, private, Workload Identity, Dataplane V2)"]
    subgraph NP1["Node pool: default"]
      subgraph n1["ns ssp-ui"]
        w1["mfe-shell, mfe-catalog, mfe-provision,<br/>mfe-requests, mfe-resources, mfe-chat,<br/>mfe-control-room, mfe-factory-console,<br/>ssp-ui-bff"]
      end
      subgraph n2["ns ssp-cp"]
        w2["ssp-api, ssp-control-worker,<br/>ssp-mcp, migrate Job"]
      end
      subgraph n3["ns ssp-policy"]
        w3["opa (remote mode only)"]
      end
      subgraph n4["ns ssp-agents"]
        w4["ssp-chat-agent"]
      end
      subgraph n5["ns ssp-workers"]
        w5["tf-worker-gcp, tf-worker-aws,<br/>postbuild-worker"]
      end
      subgraph n6["ns ssp-temporal"]
        w6["temporal frontend, history,<br/>matching, worker, web"]
      end
      subgraph n7["ns ssp-factory"]
        w7["factory-api, factory-worker"]
      end
      subgraph n8["ns ssp-observability"]
        w8["otel-collector"]
      end
    end
    subgraph NP2["Node pool: ssp-runs (tainted, autoscale 0..N)"]
      subgraph n9["ns ssp-runs"]
        w9["Terraform Jobs only<br/>no ingress, egress to cloud APIs<br/>and object storage only"]
      end
    end
    subgraph NP3["Node pool: ssp-sandbox (gVisor, tainted)"]
      subgraph n10["ns ssp-factory-sandbox"]
        w10["Factory station Jobs<br/>egress to GitHub and Vertex AI only"]
      end
    end
  end
  GWY["Gateway API<br/>internal HTTPS LB"] --> n1
  n1 --> n2
  n2 --> n4
  n2 --> n6
  n5 --> n6
  n7 --> n6
  n5 --> n9
  n7 --> n10
  n2 --> DB[("AlloyDB<br/>private IP")]
  n6 --> DB
  n7 --> DB
```

| Namespace | Workloads | Kubernetes SA → cloud SA | Pod security |
|---|---|---|---|
| `ssp-ui` | 8 micro-frontends, `ssp-ui-bff` | none (BFF reads one OIDC client secret from Secret Manager through `ssp-ui-bff`) | restricted |
| `ssp-cp` | `ssp-api`, `ssp-control-worker`, `ssp-mcp` | `ssp-api`, `ssp-control-worker`: database client, catalog bucket read, Secret Manager | restricted |
| `ssp-policy` | OPA (only in remote mode) | none | restricted |
| `ssp-agents` | `ssp-chat-agent` | `ssp-chat-agent`: Vertex AI user only | restricted |
| `ssp-workers` | `tf-worker-<cloud>`, `postbuild-worker` | `ssp-tf-worker`: create Jobs in `ssp-runs`, read operation artifacts. `ssp-postbuild`: integration secrets | restricted |
| `ssp-runs` | Terraform Jobs | `tf-runner` → **platform SA** | baseline (writable work directory), non-root |
| `ssp-temporal` | Temporal | database password from Secret Manager | restricted |
| `ssp-factory` | `factory-api`, `factory-worker` | `factory-api`: database. `factory-worker`: create Jobs in sandbox, GitHub App key | restricted |
| `ssp-factory-sandbox` | Station Jobs | `factory-agent`: Vertex AI user only | restricted + gVisor |
| `ssp-observability` | Collector | telemetry writer | restricted |

### 13.2 Network policy

Default deny for ingress and egress in every namespace, then explicit allows:

| From | To | Port |
|---|---|---|
| Gateway | `ssp-ui` | 8080 |
| `ssp-ui/ssp-ui-bff` | `ssp-cp/ssp-api`, `ssp-factory/factory-api` | 8080 |
| `ssp-cp/ssp-api` | `ssp-agents/ssp-chat-agent` | 8080 |
| `ssp-agents/ssp-chat-agent` | `ssp-cp/ssp-api`; Vertex AI | 8080; 443 |
| `ssp-cp`, `ssp-workers`, `ssp-factory` | `ssp-temporal` frontend | 7233 |
| `ssp-cp`, `ssp-temporal`, `ssp-factory` | AlloyDB | 5432 |
| `ssp-workers` | Kubernetes API; object storage | 443 |
| `ssp-runs` | Google and AWS APIs, object storage, catalog bucket | 443 |
| `ssp-factory-sandbox` | GitHub, Vertex AI, package mirror (FQDN policy) | 443 |

`ssp-runs` and `ssp-factory-sandbox` have no route to PostgreSQL or Temporal.

### 13.3 Packaging and delivery

| Item | Choice |
|---|---|
| Images | Distroless or minimal base, non-root, pinned by digest, built by Cloud Build (or GitHub Actions with Workload Identity Federation), stored in Artifact Registry, signed |
| Tags | `<semver>-<short sha>` |
| Charts | One Helm chart per repository under `deploy/chart/`, with `values-<env>.yaml`. `ssp-ui` has one chart with one sub-release per app |
| Rollout | `helm upgrade --install --atomic` from the pipeline to begin with. GitOps (Config Sync or Argo CD) pulling from an environment repository is the target; the charts must not assume either |
| Migrations | A Helm pre-upgrade Job runs `cmd/migrate up`. Migrations are forward-only and backward-compatible with the previous release |
| Environments | `sandbox` (ephemeral, twins for all external systems), `nonprod`, `prod`. Temporal namespace and database are per environment |
| Config | ConfigMap from chart values for non-secret config; Secret Manager through the CSI driver or direct API for secrets. No secret in a ConfigMap or image |
| Autoscaling | HPA for stateless services; KEDA on Temporal backlog for workers (later); cluster autoscaler from zero on `ssp-runs` and `ssp-sandbox` pools |
| Availability | Two replicas minimum and a PodDisruptionBudget for every Deployment in `nonprod` and `prod`; topology spread across zones |

### 13.4 Bootstrap order for a new environment

1. Foundation Terraform (repository `ssp-platform-infra`, section 16.10): VPC and private access, GKE cluster and node pools, AlloyDB, Artifact Registry, KMS keys, catalog bucket, first LOB state bucket, service accounts and Workload Identity bindings, Secret Manager entries, Gateway and certificate.
2. Temporal Helm release; create namespaces `platform`, `platform-sandbox`, `factory` and search attributes.
3. `ssp-cp`: migrate, deploy API and control worker, load the catalog.
4. `ssp-workers`: runner image, workers.
5. Publish the first module bundle; register the first state unit; run the first request end to end through the API.
6. `ssp-agents`, then `ssp-ui`.
7. `spp-factory`.

---

## 14. Security

| Area | Control |
|---|---|
| Authentication | OIDC for people. Kubernetes service-account tokens for service-to-service calls inside the cluster, verified by audience |
| Authorization | Persona and entitlement checks in `ssp-api` middleware on every call; field-level rules from the bundle |
| Agent safety | Agents call the API with the user's delegated token and nothing else. Mutations need an API-issued single-use confirmation token. Tool allowlists per persona. Untrusted-content rule and red-team suite |
| Secrets | None in `REQUESTED` or `APPROVED`, enforced by schema, database constraint and scan. Runtime secrets only in Secret Manager. Terraform state stays in the bucket and is never served by the API |
| Cloud credentials | Workload Identity and federation only. One executor identity per state unit. Kill switch on the platform identity |
| Isolation | Terraform Jobs and factory station Jobs in separate namespaces and node pools with no path to the database or Temporal. gVisor for agent-written code |
| Supply chain | Images pinned by digest, signed, admitted by Binary Authorization. Terraform providers from a filesystem mirror baked into the runner image. Modules pinned by checksum in the revision manifest |
| Change control | Branch protection, CODEOWNERS, autonomy tiers, agents cannot approve or merge above their tier |
| Audit | `gate_event` for every state transition, `audit_log` for every mutation, `policy_evaluation` for every decision, `chat.tool_call` for every agent action, all joined by request ID and trace ID |
| Log hygiene | The runner redacts before upload; the API redacts again when serving logs; prompts and tool results are stored with secret scanning applied |
| Destructive actions | Never auto-approved. Plan confirmation by a human. Two-person rule on the kill switch |

---

## 15. Observability

| Signal | Detail |
|---|---|
| Tracing | OpenTelemetry in every service. One trace follows a request from the browser through BFF, API, workflow, activity and Job. Temporal interceptors propagate context. Agent turns produce spans per model call and tool call |
| Metrics (product) | Requests by gate and status; time from `REQUESTED` to `OBSERVED` (p50, p95) by kind; approval wait time; plan-gate block rate; operation duration and failure rate by phase and cloud; reconciler queue depth and oldest age per state unit and LOB; open drift by severity; SSE connections |
| Metrics (chat) | Turns, task completion rate, turns to a valid preflight, slot-correction rate, groundedness score, abstention rate, tool error rate, tokens and cost per session |
| Metrics (factory) | First-pass gate yield, rework count, blocked rate, tokens and cost per work item, station durations, reviewer scores, scope violations |
| Logs | Structured JSON with `request_id`, `trace_id`, `workflow_id`, `actor`. No payload bodies at info level |
| Dashboards and alerts | Fleet health, approvals aging, execution health per cloud, chat quality, factory line. Alerts: reconciler stalled, state lock held over 15 minutes, plan gate blocked, critical drift, kill switch engaged, approval about to expire, agent budget exceeded, evaluation regression |
| Service objectives | API availability 99.9%; preflight p95 under 800 ms; simple create from approval to `OBSERVED` p95 under 10 minutes |

---

## 16. Repository-by-repository build specification

### 16.1 Repository map

| Repo | Owns | Stack | Deploys to | Exists today |
|---|---|---|---|---|
| `ssp-doc` | Specifications, ADRs, the OpenAPI contract source, JSON Schemas, acceptance scenarios, this document | Markdown, YAML, JSON | — | yes |
| `ssp-cp` | `ssp-api`, `ssp-control-worker`, `ssp-mcp`, migrations, baseline policy, `catalogctl`, shared Go types | Go | `ssp-cp` | yes |
| `ssp-workers` | `tf-worker`, `postbuild-worker`, runner image, test doubles for external systems | Go, shell | `ssp-workers`, `ssp-runs` | yes |
| `ssp-ui` | 8 micro-frontends, BFF, shared packages | TypeScript, React, Go | `ssp-ui` | yes (single SPA) |
| `ssp-agents` | `ssp-chat-agent`, chat evaluation suites, knowledge ingestion job | Python, ADK | `ssp-agents` | **new** |
| `ssp-module-spanner` | Spanner instance and database module and bundle | Terraform, Rego | catalog bucket | yes |
| `ssp-module-gcp-gcs-bucket` | GCS bucket module and bundle (move out of `ssp-workers/modules/gcs-bucket`) | Terraform, Rego | catalog bucket | **new** (code exists inside `ssp-workers`) |
| `ssp-module-aws-s3-bucket` | First AWS module and bundle | Terraform, Rego | catalog bucket | **new** |
| `spp-factory-foundation` | Factory knowledge: ADRs, skills, gates, templates, evaluation data, config | Markdown, Rego, shell, Python scripts | mounted into station Jobs | yes |
| `spp-factory` | Factory runtime: `factory-api`, `factory-worker`, station agents, harness, sandbox image | Go (API), Python (worker, agents) | `ssp-factory`, `ssp-factory-sandbox` | yes (empty) |
| `ssp-platform-infra` | Foundation Terraform for the cluster, database, buckets, identities, Temporal release | Terraform, Helm values | — | **new** (content exists as docs in `ssp-doc/30-infra`) |

Conventions for every repository:

- **SSP-REPO-001** Default branch `main`, protected: pull request required, linear history, required checks, CODEOWNERS review by tier. Agents push only to `factory/<work-item>-<slug>` branches.
- **SSP-REPO-002** Every repository has `AGENTS.md` (rules for coding agents, copied from `spp-factory-foundation/templates`), `CLAUDE.md` that points to `AGENTS.md`, `CODEOWNERS`, and a `Makefile` with `generate`, `lint`, `test`, `build`, `gate`.
- **SSP-REPO-003** Conventional commits. Pull-request title `[<work-item-id>] <summary>`. The body lists requirement IDs, tier, blast radius, test evidence.
- **SSP-REPO-004** Services version as `<semver>-<sha>` image tags. Modules version as Git tags `v<semver>` and publish bundles at the same version.
- **SSP-REPO-005** Generated code is committed and CI verifies it is unchanged after regeneration.
- **SSP-REPO-006** No environment-specific literal in code. Everything comes from environment variables fed by chart values derived from `platform.yaml`.

### 16.2 `ssp-doc`

```text
ssp-doc/
  SSP-PLATFORM-ARCHITECTURE-SPEC.md     this document (source of truth until split)
  constitution/                          principles, decisions register, glossary, definition of done, autonomy tiers
  adr/{global,business-process,endpoint-service,experience,per-cloud/{gcp,aws},automation}/
  contracts/
    openapi.yaml                         copied into ssp-cp/api by a sync check
    service-bundle.schema.json           schema for bundle.json, service.yaml, ui.yaml, guardrails.yaml
    intent-envelope.schema.json
    run-input.schema.json  run-result.schema.json
    factory-contracts.schema.json
  data-model/                            reference DDL (mirrors ssp-cp migrations)
  naming/naming-spec.json
  examples/                              gate walkthroughs per kind
  acceptance/                            end-to-end scenarios in Given/When/Then
  platform.yaml.example
```

Work to do: retire the v0.1 `10-product` schema and API files that R-01 and R-02 supersede (keep them under `archive/`), add ADRs for the AWS architecture, the micro-frontend decision, the ADK chat agent, and the kind-neutral workflow names.

### 16.3 `ssp-cp`

Layout in section 6.5. Build order inside the repository:

1. `pkg/ssp` shared types: `RunInput`, `RunResult`, signal payloads, gate and status enums, job-name function with test vectors.
2. Migrations: carried-over `idp` tables with the section 8.3 changes, then section 8.4 and 8.5. Seed data: two gate configs, three kinds, one LOB, one connection, sample APM aliases (development only).
3. `internal/store` (sqlc) and transition functions that write `gate_event` in the same transaction.
4. `internal/catalog`: bundle loader, schema validation, derive rules, in-memory index with atomic swap on reload.
5. `internal/policy` and `policy/` baseline with `opa test`.
6. `internal/intake`: normalization, naming, hashing, `preview_hash`.
7. `internal/approval`: guardrail injection, gate resolution.
8. API skeleton: OpenAPI, generated server, middleware chain, problem details, `/me`, health.
9. Handlers by tag: catalog, destinations, requests (preflight, submit, read, events, code, plan, cancel), approvals, resources, operations, ops, drafts, entitlements, audit.
10. `internal/workflows` and `internal/activities`: `RequestWorkflow`, `ApprovalGateWorkflow`, starter sweeper, agent action workflows; replay tests.
11. `internal/assistant`: sessions, confirmation tokens, SSE relay to `ssp-chat-agent`, message and tool-call persistence.
12. `cmd/catalogctl`, `cmd/policyctl`.
13. `ssp-mcp` (phase 6).
14. Helm chart, Cloud Build, environment values.

Acceptance: with twins for Temporal execution, a `gcs_bucket` request goes `REQUESTED → APPROVED` through the API with an approval decision from a second user; self-approval returns 403; a payload containing `"password":` is rejected at schema, and at the database if schema validation is bypassed in a test; `oasdiff` and regeneration checks pass; replay tests pass.

### 16.4 `ssp-workers`

```text
ssp-workers/
  cmd/tf-worker/            registers StateUnitReconciler, DriftScan, Import + activities; queue from SSP_CLOUD
  cmd/postbuild-worker/
  internal/workflows/       reconciler.go, drift.go, import.go, postbuild.go, replay tests, testdata/histories
  internal/activities/      allocate_revision.go, render.go, operation.go, run_terraform.go, plan_gate.go,
                            capture_observed.go, classify_drift.go, lifecycle/*.go (cmdb, notify, backup …)
  internal/k8s/             Job template, create-or-attach, poll, log tail
  internal/objstore/        interface + gcs and s3 implementations (generation / version preconditions)
  internal/cloudid/         impersonation (GCP), web-identity + assume-role (AWS)
  internal/render/          approvals of a state unit → main.tf.json, tfvars, backend.hcl, manifest
  internal/store/           sqlc for the tables this repo writes
  runner/                   Dockerfile, entrypoint (Go binary, not shell or Python), provider mirror config
  twins/                    servicenow, cmdb, directory, fake cloud providers for tests
  deploy/chart/             workers, Job template ConfigMap, RBAC for Jobs, NetworkPolicies
```

Work to do against the current code: finish the Python-to-Go migration (remove the embedded Python activities and the Python runner entrypoint); replace `GcsBucketProvisionWorkflow` with the kind-neutral reconciler; move `modules/` out to module repositories; add the object-store and identity abstractions for AWS; write the runner entrypoint in Go.

Acceptance: a recorded reconciler history replays; killing the worker pod during `RunTerraform` and restarting it re-attaches to the same Job and finishes once; a plan containing an undeclared destroy is blocked; an apply uses the exact plan file whose checksum the plan operation recorded; the Job cannot open a connection to PostgreSQL (network policy test).

### 16.5 `ssp-ui`

```text
ssp-ui/
  pnpm-workspace.yaml  turbo.json (or nx)  tsconfig.base.json
  apps/
    shell/  catalog/  provision/  requests/  resources/  chat/  control-room/  factory-console/
      each: src/, vite.config.ts (federation), Dockerfile, deploy/values.yaml, tests/
    bff/                    Go: cmd/bff, internal/{oidc,session,proxy,manifest}
  packages/
    ui/                     tokens.css, components, icons          → @ssp/ui
    form-renderer/          schema + ui.yaml → steps, widgets      → @ssp/form-renderer
    api-client/             generated from contracts/openapi.yaml  → @ssp/api-client
    shell-sdk/              ShellContext, event bus, remote loader → @ssp/shell-sdk
    testing/                twin API server, fixtures (including unknown-service bundle)
  e2e/                      Playwright against the composed shell
  deploy/chart/             one chart, one templated release per app; HTTPRoutes
```

Work to do against the current code: split the single SPA into the shell and remotes; delete the hand-written `GcsBucketRequestForm` and its client-side naming and guardrail logic in favour of the renderer and preflight; replace the static Go server per app with the same small server or nginx; add the BFF.

Acceptance: `mfe-provision` renders, validates and submits the unknown-service fixture with no code change; stopping the `mfe-resources` pod leaves catalog, provisioning and chat working; a requester's manifest does not list control room or factory console; no access token is present in browser storage or JavaScript-readable cookies; a draft created from a chat preflight card opens filled in inside the form.

### 16.6 `ssp-agents`

```text
ssp-agents/
  pyproject.toml            google-adk (pinned), httpx, pydantic, opentelemetry
  src/ssp_chat/
    app.py                  ASGI app: POST /turn (SSE), /healthz; verifies the internal token from ssp-api
    context.py              signed user context → session state
    agents/
      concierge.py  knowledge.py  provisioning.py  status.py  approvals.py  operator.py
      registry.py           builds the agent tree for a persona set
    tools/
      api.py                typed client for /api/v1 using the user's token
      catalog.py  destinations.py  requests.py  approvals.py  resources.py  ops.py  rag.py
    guardrails/
      callbacks.py          before/after model and tool callbacks
      secrets.py  injection.py  allowlist.py
    grounding/
      base.py  vertex_rag.py  contextual.py
    schemas/                IntentEnvelope and event models (from ssp-doc contracts)
    prompts/                versioned instruction files per agent
    models.py               role → model routing from config
  ingestion/                job that indexes ssp-doc and bundle docs into the corpus
  evals/
    slot_filling/  groundedness/  redteam/  persona_isolation/   datasets + runners
  tests/
  deploy/chart/
```

Rules: the service has no database credentials for the product schemas and no cloud permissions beyond Vertex AI; it is reachable only from `ssp-api`; prompts are files with a version, and the version is recorded on every message.

Acceptance: all five evaluation suites meet their thresholds against a twin API; a tool call outside the persona allowlist is blocked in the callback and, when the callback is disabled in a test, rejected by the API; a `requests_submit` call without a token fails.

### 16.7 Module repositories

Layout in section 12.3. Acceptance for each: `make gate` passes (format, validate, mock-provider tests, policy tests with coverage, bundle schema validation, security scan); the example `approved.json` renders to a plan that passes plan-stage policy; a release tag publishes a bundle that `catalogctl validate` accepts and `ssp-api` loads without a restart.

### 16.8 `spp-factory-foundation`

Keep the existing structure. Work to do: update ADRs and skills that still describe FastAPI, the `ssp` schema, kind-specific workflow names or old namespaces; add the four new skills (section 10.3.4); extend the gate to stages 8 to 12; add `AGENTS.md` and `CLAUDE.md` templates per repository type; move the Python runtime and the three services out to `spp-factory`.

### 16.9 `spp-factory`

```text
spp-factory/
  services/
    factory-api/            Go: work items, station runs, approvals, budgets, kill switch, SSE; same skeleton as ssp-api
    factory-worker/         Python Temporal worker: WorkItemWorkflow, StoryOrchestratorWorkflow, deterministic activities
    factory-agent/          Python: station entrypoint run inside the sandbox Job
  src/factory_runtime/
    orchestrator/           workflow.py, activities.py (launch Job, read contract, run gate, GitHub App, notify)
    agents/                 contracts.py (Pydantic), roles.py, one ADK agent factory per station
    harness/                tools.py (search, view, structured_edit, run_tests, git ops), context_builder.py, scope.py
    models/                 routing: role → provider and model from config; Gemini and Claude on Vertex
    skills/                 loader for spp-factory-foundation skills
    memory/                 accepted lessons store
    sandbox/                Job spec builder, GitHub token minting, verifier
    evals/                  dataset loader, runner
    observability/
  db/migrations/            schema factory (section 8.6)
  deploy/chart/             api, worker, RBAC, NetworkPolicies, sandbox admission policies
  deploy/sandbox/           node pool Terraform, admission policies
  tests/
```

Acceptance: a T0 documentation work item runs from creation to an open pull request with no human step; a plan with overlapping `allowed_files` is rejected before any coder starts; a coder that edits an out-of-scope file is rejected; a failing gate loops to the fixer at most three times then blocks; engaging the kill switch stops a running station within one loop iteration; the reviewer's model differs from the coder's.

### 16.10 `ssp-platform-infra`

```text
ssp-platform-infra/
  modules/{network,gke,alloydb,artifact-registry,kms,buckets,identities,gateway,secret-manager,vertex}
  envs/{sandbox,nonprod,prod}/           one root per environment, remote state
  temporal/values-<env>.yaml  temporal/bootstrap.sh
  aws/{platform-role,state-bucket,executor-role}/     applied in AWS accounts
  tenant-onboarding/{gcp,aws}/           executor identity + bindings for one project or account
```

Every change here is tier T3.

---

## 17. Build plan

Phases are ordered by dependency. Each ends with something that runs. Work-item IDs are suggestions for the factory backlog.

### Phase 0: Contracts and foundations

| ID | Work | Repo |
|---|---|---|
| P0-1 | Commit this specification; write the ADRs it calls for (R-01, R-02, R-09, R-10, R-11, R-14, AWS architecture); resolve section 19 items that block phase 1 | `ssp-doc` |
| P0-2 | `contracts/openapi.yaml` for section 6.3; bundle schema; intent envelope schema; run input and result schemas | `ssp-doc` |
| P0-3 | `platform.yaml` for the target environment | `ssp-doc` |
| P0-4 | Foundation Terraform: network, GKE, node pools, AlloyDB, registry, KMS, buckets, identities, gateway | `ssp-platform-infra` |
| P0-5 | Temporal release and namespaces | `ssp-platform-infra` |
| P0-6 | Repository scaffolds: `AGENTS.md`, `CLAUDE.md`, `Makefile`, CI calling the reusable gate, CODEOWNERS | all |

**Exit:** empty services deploy to the cluster through the pipeline; Temporal is reachable; the gate runs in CI on every repository.

### Phase 1: First vertical slice on GCP through the API

| ID | Work | Repo |
|---|---|---|
| P1-1 | Shared types package | `ssp-cp` |
| P1-2 | Migrations and store | `ssp-cp` |
| P1-3 | Catalog loader, validation, derive rules | `ssp-cp` |
| P1-4 | Baseline policy and request-stage evaluation | `ssp-cp` |
| P1-5 | API skeleton, OIDC, personas, entitlements | `ssp-cp` |
| P1-6 | Preflight, submit, read, events | `ssp-cp` |
| P1-7 | `RequestWorkflow`, `ComputeApproval`, `ApprovalGateWorkflow`, decisions endpoint | `ssp-cp` |
| P1-8 | GCS bucket module repository and first bundle | `ssp-module-gcp-gcs-bucket` |
| P1-9 | Runner image with Go entrypoint | `ssp-workers` |
| P1-10 | `StateUnitReconciler`, render, operations, `RunTerraform`, plan gate, capture observed | `ssp-workers` |
| P1-11 | Onboarding workflow and tenant-onboarding Terraform for one lab project | `ssp-cp`, `ssp-platform-infra` |
| P1-12 | Acceptance scenarios: create, deny, self-approval refused, cancel, worker crash and re-attach | `ssp-doc`, all |

**Exit:** `curl` can create a GCS bucket in a lab project end to end, with a human approval, and every gate is visible through the events stream.

### Phase 2: Web-form experience as micro-frontends

| ID | Work | Repo |
|---|---|---|
| P2-1 | Workspace, shared packages (`ui`, `api-client`, `shell-sdk`), federation setup | `ssp-ui` |
| P2-2 | BFF: OIDC, session, proxy, manifest | `ssp-ui` |
| P2-3 | `mfe-shell` with persona-filtered navigation | `ssp-ui` |
| P2-4 | `@ssp/form-renderer` with the widget registry and Storybook | `ssp-ui` |
| P2-5 | `mfe-catalog`, `mfe-provision` | `ssp-ui` |
| P2-6 | `mfe-requests` (timeline, approvals, plan confirmation), `mfe-resources` | `ssp-ui` |
| P2-7 | Drafts, code view, destinations context endpoints if not finished | `ssp-cp` |
| P2-8 | Gateway routes, per-app Helm releases, end-to-end tests | `ssp-ui` |

**Exit:** a requester creates a bucket through the form; an owner approves in the approvals view; each micro-frontend is released independently.

### Phase 3: AI chat on Vertex AI ADK

| ID | Work | Repo |
|---|---|---|
| P3-1 | Service skeleton, internal auth, model routing, tracing | `ssp-agents` |
| P3-2 | API tools and guardrail callbacks | `ssp-agents` |
| P3-3 | `concierge`, `knowledge_agent`, ingestion job and corpus | `ssp-agents` |
| P3-4 | `provisioning_agent` with the intent envelope and preflight card | `ssp-agents` |
| P3-5 | Assistant endpoints, confirmation tokens, SSE relay, persistence | `ssp-cp` |
| P3-6 | `mfe-chat` with cards and hand-off to the form | `ssp-ui` |
| P3-7 | `status_agent`, `approvals_agent` | `ssp-agents` |
| P3-8 | Evaluation suites wired into CI as release gates | `ssp-agents` |

**Exit:** the same bucket is created through chat with one confirmation click; evaluation thresholds hold.

### Phase 4: More kinds and day-2

| ID | Work | Repo |
|---|---|---|
| P4-1 | Spanner bundle in the new layout; stack submission | `ssp-module-spanner`, `ssp-cp` |
| P4-2 | Update and delete flows, plan confirmation for destroy and replace | `ssp-cp`, `ssp-workers` |
| P4-3 | `PostBuildWorkflow` and lifecycle activities with twins; real ServiceNow and CMDB clients when access exists | `ssp-workers` |
| P4-4 | `DriftScanWorkflow`, findings, resolution endpoint | `ssp-workers`, `ssp-cp` |
| P4-5 | Operator endpoints; `mfe-control-room`; `operator_agent` | `ssp-cp`, `ssp-ui`, `ssp-agents` |
| P4-6 | Notifications outbox and sender | `ssp-cp` |

**Exit:** a Spanner instance and database are created as one stack with a two-phase approval; a manual change in the console is detected as drift and shown in the control room.

### Phase 5: AWS

| ID | Work | Repo |
|---|---|---|
| P5-1 | AWS platform role, state bucket, executor role Terraform; federation from the platform service account | `ssp-platform-infra` |
| P5-2 | S3 object-store implementation and AWS identity chain in the runner and workers | `ssp-workers` |
| P5-3 | `ssp-exec-aws` worker deployment | `ssp-workers` |
| P5-4 | `aws_s3_bucket` module, policies and bundle | `ssp-module-aws-s3-bucket` |
| P5-5 | Baseline policy for tags, encryption and principals on AWS | `ssp-cp` |
| P5-6 | Onboard one AWS account; acceptance scenarios | all |

**Exit:** the same form and the same chat create an S3 bucket in an AWS account, with state in S3 and the same four gates.

### Phase 6: The factory on ADK, and remaining channels

| ID | Work | Repo |
|---|---|---|
| P6-1 | Move runtime code from the foundation repo; `factory` schema and Go `factory-api` | `spp-factory` |
| P6-2 | Station agents on ADK with typed contracts; harness tools; scope verifier | `spp-factory` |
| P6-3 | `WorkItemWorkflow` using the Temporal ADK integration where it fits; budgets; kill switch | `spp-factory` |
| P6-4 | Sandbox node pool, admission policies, GitHub App token minting | `spp-factory`, `ssp-platform-infra` |
| P6-5 | Gate stages 8 to 12; new skills; updated ADRs | `spp-factory-foundation` |
| P6-6 | `mfe-factory-console` | `ssp-ui` |
| P6-7 | Factory evaluation suite; first work items run at T0 and T1 | `spp-factory` |
| P6-8 | `ssp-mcp`; generated SDKs | `ssp-cp` |

**Exit:** the factory adds a new catalog kind (module repository, bundle, policies, tests) from an accepted ADR to an open pull request with no hand-written code.

Phase 6 can start in parallel with phase 2 if people are available. It is listed last because the product gives the factory something real to build and test against.

### Definition of done for any work item

1. Requirement IDs it implements are listed in the pull request.
2. `make gate` passes locally and in CI.
3. Tests cover the acceptance criteria named in section 16 for that repository; workflows have replay tests.
4. No environment-specific literal; no secret; generated code is current.
5. The chart deploys to `sandbox` and the affected acceptance scenario passes there.
6. Documentation and ADR references are updated in the same change.

---

## 18. Kickoff prompts for Claude Code

Place this document at the root of each new repository (or in a shared folder mounted into each) and start each session with the matching prompt. Each prompt assumes the contracts from phase 0 exist.

**Every repository: `CLAUDE.md`**

```text
Read SSP-PLATFORM-ARCHITECTURE-SPEC.md sections 0 to 4 before any change. They are binding.
This repository is <name>; its build specification is section 16.<n>.
Rules:
- Never hardcode project ids, regions, bucket names, domains or model ids. Read them from env vars; list every new one in deploy/chart/values.yaml and in appendix C style docs.
- Where the spec says VERIFY, check current vendor docs before coding and note the version you pinned.
- Where the spec says OPEN (OQ-n), implement the stated default behind a flag and leave TODO(OQ-n).
- Reference requirement ids (SSP-XXX-nnn) in commits, PR bodies and test names.
- Run `make gate` before proposing any change as complete.
- Do not add a dependency, endpoint, table or workflow that the spec does not call for without stating why.
```

**`ssp-platform-infra`**

```text
Build the foundation Terraform described in sections 13 and 16.10 and the bootstrap order in 13.4.
Start with modules/network, gke (three node pools: default, ssp-runs tainted, ssp-sandbox gVisor tainted), alloydb, kms, buckets, identities with Workload Identity bindings for every Kubernetes service account in the section 13.1 table.
Take all names from platform.yaml. Produce envs/sandbox first. Include a README with the exact apply order and a verification checklist.
```

**`ssp-cp`**

```text
Build the Go control plane from sections 6, 7.1 to 7.6, 8.3 to 8.5 and 9, in the order in section 16.3.
Begin with pkg/ssp, then migrations (carry over the 18 idp tables with the listed changes, then the new tables verbatim), then sqlc store with transition functions.
Edit api/openapi.yaml before any handler. Use chi, oapi-codegen strict server, pgx, sqlc, goose, Temporal Go SDK.
Stop after step 7 of section 16.3 and show me the preflight and guardrail-trace output for the gcs_bucket example before continuing.
```

**`ssp-workers`**

```text
Build the execution workers from sections 7.7 to 7.9, 8.7 and 12, layout in section 16.4.
Import shared types from ssp-cp/pkg/ssp. Implement the object-store and cloud-identity interfaces with GCP first and AWS behind the same interfaces.
The runner entrypoint is a Go binary. The Job name function must match the SQL function; add shared test vectors.
Write the reconciler replay test and the kill-and-re-attach test before the happy path.
```

**`ssp-module-gcp-gcs-bucket`** (and each module)

```text
Create a module repository following section 12.3 for kind <kind>.
The module takes a map of instances. Enforce guardrails in the module and again in policies/.
Write bundle/ files that validate against contracts/service-bundle.schema.json, including ui.yaml for the form renderer.
`make gate` must run fmt, validate, terraform test with mock providers, opa test, conftest on the example plan, and bundle validation.
```

**`ssp-ui`**

```text
Build the micro-frontend workspace from section 11, layout in section 16.5.
Order: packages (ui, api-client from the OpenAPI file, shell-sdk), BFF, shell, form-renderer with Storybook, then catalog, provision, requests, resources, chat, control-room, factory-console.
VERIFY the current Vite Module Federation plugin and pin it. Each app needs its own Dockerfile and Helm release.
The unknown-service fixture must pass end to end before any real kind is tested. No service-specific code in any app.
```

**`ssp-agents`**

```text
Build the ADK chat service from sections 5.2 and 10.1 to 10.2, layout in section 16.6.
VERIFY and pin the current google-adk version; check how to register Claude models on Vertex AI and how tool confirmation works in that version.
Order: service skeleton and internal auth, API tools, guardrail callbacks, concierge + knowledge_agent, provisioning_agent with IntentEnvelope, then status and approvals agents.
Tools call only /api/v1 with the user's token. Write the red-team and persona-isolation evaluations before adding any mutating tool.
```

**`spp-factory`**

```text
Build the factory runtime from section 10.3, layout in section 16.9, schema in section 8.6.
factory-api is Go with the same skeleton as ssp-api. The worker and station agents are Python on ADK.
VERIFY the Temporal Google ADK integration and use it where an agent loop must survive worker restarts.
Implement contracts and the deterministic checks (disjoint file groups, diff scope, budgets, max three fixes, kill switch) and their tests before any agent prompt.
```

---

## 19. Open questions and items to confirm

Items marked **blocks** must be answered before the named phase.

| ID | Question | Default in this document | Blocks |
|---|---|---|---|
| OQ-1 | Confirm `idp` as the single schema and `/api/v1` as the single API surface (R-01, R-02) | Yes | Phase 1 |
| OQ-2 | Confirm Vite with Module Federation for the micro-frontends rather than the Next.js design in the v0.1 UI spec (R-09) | Vite + Module Federation | Phase 2 |
| OQ-3 | APM ID format: five or seven digits (R-12) | Accept five to seven | Phase 1 |
| OQ-4 | Knowledge grounding: Vertex AI RAG Engine, Contextual AI, or both (R-11, D-20) | Vertex AI RAG Engine, Contextual AI optional | Phase 3 |
| OQ-5 | Drift detection: is a refresh-only plan enough, or is a direct cloud read also required? The design session left this unresolved | Refresh-only plan, with `observation.source` able to record both | Phase 4 |
| OQ-6 | AWS organization layout: one host account per organizational unit for state and the platform role; who owns organizational units | One host account per LOB and environment | Phase 5 |
| OQ-7 | Which models are approved on Vertex AI in the target organization, and in which regions, including Claude through Model Garden | Configured per role; no model ID in code | Phase 3, 6 |
| OQ-8 | ADK language for the chat service: Python (this document) or Go to match the API | Python | Phase 3 |
| OQ-9 | Identity provider details: issuer, group claim name, how manager relationships are obtained for approval escalation | OIDC with a `groups` claim; manager from a directory sync into `idp.principal` | Phase 1 |
| OQ-10 | ServiceNow and CMDB: access, configuration-item classes for non-VM resources, whether a change request gates production applies | Twins until access exists; a change-request gate is a pre-apply lifecycle task that can be switched on per environment | Phase 4 |
| OQ-11 | Single region today (`us-east1` in the sources). Which regions are allowed per cloud | `region_allowlist` per state unit, one region to start | Phase 1 |
| OQ-12 | Is the cluster shared with other workloads or dedicated, and is GKE Sandbox available on it | Dedicated cluster with three node pools | Phase 0 |
| OQ-13 | Public exposure: internal load balancer only, or through an enterprise API gateway | Internal Gateway; an external gateway can front `/api/v1` later | Phase 0 |
| OQ-14 | Where station agents may fetch packages from inside the sandbox (public registries or an internal mirror) | Internal mirror | Phase 6 |
| OQ-15 | Whether the control room and migration tools stay inside `ssp-ui` as remotes (this document) or become separate repositories as the v0.1 repo map planned | Remotes inside `ssp-ui` | Phase 4 |

---

## Appendix A. Glossary

| Term | Meaning |
|---|---|
| ADK | Agent Development Kit, Google's framework for building agents |
| ADR | Architecture Decision Record |
| APM ID | Application identifier from the enterprise application portfolio. One per project or account in the 2.0 layout |
| Approval gate | A versioned configuration of who must approve a kind of request, with timers and escalation |
| Bundle | The versioned package a module repository publishes: schema, UI template, guardrails, policies, module archive, docs |
| Executor identity | The one service account or role allowed to change resources in one project or account |
| Expected revision | One rendered desired state for a whole state unit |
| Gate (product) | One of `REQUESTED`, `APPROVED`, `EXPECTED`, `OBSERVED` |
| Gate (factory) | The deterministic set of checks that decides whether a change may merge |
| Guardrail trace | The list of rules the platform applied to a request, with what each changed |
| Kind | A provisionable resource type in the catalog, for example `gcs_bucket` |
| LOB | Line of business. Owns state buckets and groups state units |
| Micro-frontend (MFE) | An independently built and deployed part of the UI, loaded by the shell at run time |
| Persona | A role a person holds in the product |
| Platform identity | The central identity that can impersonate executor identities. Disabling it is the kill switch |
| Preflight | A pure validation call that returns what would be approved, without writing anything |
| State unit | One Terraform state: one GCP project or one AWS account |
| Station | One step of the factory line, run by one agent in one sandboxed Job |
| Twin | A test double of an external system |

## Appendix B. `platform.yaml`

One file per environment. Charts and Terraform read it; nothing else holds environment values.

```yaml
environment: nonprod                    # sandbox | nonprod | prod
org:
  github_org: <org>
  domain: <portal.example.internal>
gcp:
  control_plane_project: <project-id>
  region: <region>
  gke_cluster: <cluster>
  workload_pool: <project-id>.svc.id.goog
  artifact_registry: <region>-docker.pkg.dev/<project-id>/ssp
  alloydb: { cluster: <name>, database: ssp_platform, private_ip: <ip> }
  kms: { keyring: <name>, state_key: <name>, catalog_key: <name> }
  catalog_bucket: <bucket>
aws:
  enabled: false
  platform_role_arn: <arn>
  host_account_id: <id>
  region: <region>
identity:
  oidc_issuer: <url>
  audience: <client-id>
  groups_claim: groups
  auth_mode: oidc                       # oidc | local (development only)
naming:
  prefix: ssp
  apm_id_pattern: '^apm[0-9]{5,7}$'
  environments: [nonprod, prod]
temporal:
  address: temporal-frontend.ssp-temporal.svc.cluster.local:7233
  namespaces: { product: platform, sandbox: platform-sandbox, factory: factory }
  task_queues:
    control: ssp-control
    agent_actions: ssp-agent-actions
    exec_gcp: ssp-exec-gcp
    exec_aws: ssp-exec-aws
    postbuild: ssp-postbuild
    factory: factory-orchestrator
kubernetes:
  namespaces:
    ui: ssp-ui
    cp: ssp-cp
    policy: ssp-policy
    agents: ssp-agents
    workers: ssp-workers
    runs: ssp-runs
    temporal: ssp-temporal
    factory: ssp-factory
    sandbox: ssp-factory-sandbox
    observability: ssp-observability
lobs:
  - id: <lob>
    connections:
      - { cloud: gcp, boundary_ref: <host-project>, state_bucket: gs://<bucket>, default_region: <region> }
models:                                   # no model id appears anywhere else
  vertex_region_gemini: <region>
  vertex_region_partner: <region>
  chat:
    concierge:    { model: <fast-model> }
    knowledge:    { model: <fast-model> }
    provisioning: { model: <reasoning-model> }
    status:       { model: <fast-model> }
    approvals:    { model: <fast-model> }
    operator:     { model: <reasoning-model> }
  factory:
    spec:     { model: <long-context-model> }
    planner:  { model: <long-context-model> }
    coder:    { model: <coding-model> }
    test:     { model: <coding-model> }
    fixer:    { model: <coding-model> }
    reviewer: { model: <different-family-model>, require_distinct_from: coder }
    docs:     { model: <long-context-model> }
grounding:
  provider: vertex_rag                    # vertex_rag | contextual
  corpus: <corpus-id>
factory:
  budgets: { work_item_max_tokens: 500000, work_item_max_cost_usd: 15, work_item_max_seconds: 7200, max_fix_attempts: 3 }
  github_app: { name: <app>, branch_prefix: factory/ }
  eval_thresholds: { pass_rate: 0.90, first_try_gate: 0.85, reviewer_rubric: 0.80 }
```

## Appendix C. Core environment variables

| Service | Variables |
|---|---|
| `ssp-api` | `SSP_ENV`, `SSP_HTTP_ADDR`, `SSP_DATABASE_URL`, `SSP_AUTH_MODE`, `SSP_OIDC_ISSUER`, `SSP_OIDC_AUDIENCE`, `SSP_GROUPS_CLAIM`, `SSP_TEMPORAL_ADDRESS`, `SSP_TEMPORAL_NAMESPACE`, `SSP_CATALOG_BUCKET`, `SSP_OPA_MODE`, `SSP_OPA_URL`, `SSP_CHAT_AGENT_URL`, `SSP_APM_ID_PATTERN`, `SSP_RATE_LIMITS`, `OTEL_EXPORTER_OTLP_ENDPOINT` |
| `ssp-control-worker` | Database, Temporal and catalog variables as above; `SSP_TASK_QUEUE_CONTROL`, `SSP_TASK_QUEUE_AGENT_ACTIONS`, `SSP_NOTIFY_*`, `SSP_SERVICENOW_*` |
| `tf-worker` | `SSP_CLOUD`, `SSP_TASK_QUEUE_EXEC`, `SSP_DATABASE_URL`, `SSP_TEMPORAL_*`, `SSP_RUNS_NAMESPACE`, `SSP_RUNNER_IMAGE` (digest), `SSP_RUNS_NODE_SELECTOR`, `SSP_POLL_INTERVAL` |
| Runner Job | `SSP_RUN_INPUT` (path), `SSP_CLOUD`, `SSP_EXECUTOR_IDENTITY`, `SSP_STATE_BACKEND`, `TF_CLI_CONFIG_FILE` |
| `ssp-chat-agent` | `SSP_API_URL`, `SSP_INTERNAL_AUDIENCE`, `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`, `GOOGLE_GENAI_USE_VERTEXAI=true`, `SSP_MODELS_CONFIG`, `SSP_GROUNDING_PROVIDER`, `SSP_RAG_CORPUS`, `SSP_ADK_SESSION_DB_URL` |
| `ssp-ui-bff` | `SSP_OIDC_*`, `SSP_SESSION_KEY_SECRET`, `SSP_API_URL`, `SSP_FACTORY_API_URL`, `SSP_MFE_MANIFEST` |
| `factory-api`, `factory-worker` | `FACTORY_DATABASE_URL`, `FACTORY_TEMPORAL_*`, `FACTORY_CONFIG` (path to factory.yaml), `FACTORY_SANDBOX_NAMESPACE`, `FACTORY_AGENT_IMAGE` (digest), `GITHUB_APP_ID`, `GITHUB_APP_INSTALLATION_ID`, key from Secret Manager |

## Appendix D. Source traceability

| Topic in this document | Main sources read |
|---|---|
| Decisions, principles, tiers | `ssp-doc/00-constitution/*`, `spp-factory-foundation/docs/context/*` |
| Four-state model and `idp` schema | `ssp-doc/specs/data-model/spp_state_model.sql`, `ssp-doc/adr/global/ADR-GLB-003`, `ADR-GLB-004`, `ssp-cp/db/migrations/*` |
| API | `ssp-doc/10-product/12-api-spec.md`, `ssp-cp/api/openapi.yaml`, `ssp-cp/internal/idp/http/*`, `ssp-cp/docs/MIGRATION-GO.md` |
| Workflows and Terraform execution | `ssp-doc/10-product/13-workflows-spec.md`, `ssp-doc/adr/automation/ADR-AUT-001`, `ssp-workers/README.md`, `ssp-workers/internal/workflows/*` |
| Personas and approval gates | `ssp-doc/10-product/10-product-spec.md`, `ssp-doc/adr/business-process/ADR-BP-003` |
| Chat | `ssp-doc/10-product/17-conversational-provisioning-spec.md`, `ssp-doc/adr/automation/ADR-AUT-004`, `ssp-doc/experiences/agentic-chat/*`, `ssp-cp/internal/assistant/*` |
| UI | `ssp-doc/experiences/portal-ui/*`, `ssp-ui/README.md`, `ssp-ui/src/*` |
| GKE layout | `ssp-doc/30-infra/31-gke-platform-layout.md`, Helm charts in each repo |
| Factory | `spp-factory-foundation/docs/{architecture,agents,models,harness,sandbox-security,evals}.md`, `config/factory.yaml`, `AGENTS.md`, `ssp-doc/50-factory/*` |
| Modules | `ssp-module-spanner/*`, `ssp-doc/40-repos/45-ssp-module-template.md`, `ssp-workers/modules/*` |
| ADK and Temporal integration facts | Google Developers Blog (ADK for Go 1.0, 31 March 2026), Google Cloud GKE tutorial for ADK with Vertex AI, ADK documentation on Vertex-hosted models, Temporal documentation and blog on the Google ADK integration |
