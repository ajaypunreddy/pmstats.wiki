# ContextWeaver — Demo & Architecture Guide

> This document mirrors the content from the ContextWeaver **About** page in the application dashboard.
> For the wiki-oriented overview, see [ABOUT.md](ABOUT.md).

---

## What is ContextWeaver?

ContextWeaver is an **enterprise-grade platform** that turns scattered organizational knowledge into a unified, searchable, AI-powered system — and then **acts on it**. It combines **Retrieval-Augmented Generation (RAG)**, **agentic AI orchestration**, and **Model Context Protocol (MCP)** servers to let teams ask questions, get accurate cited answers, and **execute complex multi-step operations** — deploying clusters, configuring pipelines, managing infrastructure — all driven by knowledge indexed from wikis, runbooks, configs, and more.

Unlike traditional AI assistants that handle simple bounded tasks, ContextWeaver resolves complex, contextual knowledge across hundreds of dynamic parameters, then orchestrates real actions across multiple MCP servers — bridging the gap between simple chatbots and true enterprise agentic AI.

---

## The Problem

The MCP ecosystem has 200+ servers — from Anthropic's reference implementations to vendor-specific integrations (GitHub, Slack, Jira, etc.). But they all share the same limitations:

| Gap | Impact |
|-----|--------|
| **Code-only** | Every MCP server requires writing Python/TypeScript. Domain experts can't build plugins. |
| **Single-user** | No concept of teams, groups, or visibility. Everyone sees everything. |
| **Flat credentials** | API keys stored in env vars or config files. No hierarchy, no per-team scoping. |
| **Siloed** | Each server does one thing (GitHub OR Jira OR Slack). No unified knowledge + action platform. |
| **No RAG** | MCP servers expose tools but don't index knowledge. Search and actions are separate systems. |

**ContextWeaver solves all of these.**

---

## Platform Architecture

| Layer | Name | Description |
|-------|------|-------------|
| 🧠 **Application** | **Cerebro** | Dashboards, chat, agent orchestration, index management, RAG pipeline, MCP client, plugin designer — all in one Flask app. |
| 🏗️ **Infrastructure** | **Loom** | AKS clusters, Helm charts, Docker images, Azure AI Services, Cosmos DB, CI/CD pipelines. Deployed once, scales automatically. |
| 🔗 **Integration** | **Weave** | Corporate connectors — Entra ID authentication, ServiceNow, SharePoint, wiki crawlers, and custom adapters that tie into your business systems. |

---

## Key Capabilities

| Capability | Description |
|-----------|-------------|
| 🔍 **Multi-Level Indexing** | Org-wide, group, and private indexes with Entra ID-based access control |
| 🤖 **Agentic AI Orchestration** | Multi-server MCP agent that plans, searches, and executes across knowledge domains |
| 🔌 **Dynamic MCP Servers** | Register, deploy, start/stop MCP servers on-the-fly from OCI registry via Helm |
| 🔄 **Sim → Production Path** | Start with local Ollama + SQLite, swap to Azure OpenAI + AI Search with zero code changes |
| 💬 **RAG Chat with Citations** | Ask questions, get answers with source citations and relevance scores |
| 💻 **VS Code & CLI Integration** | Connect from VS Code, GitHub Copilot, or any MCP-compatible client via SSE |
| 🔐 **OIDC Authentication & Privacy** | Keycloak/Entra OIDC login with per-user private indexes, org/group/private visibility |
| 🔗 **Index & Source Sharing** | Share private indexes with specific users — sharing cascades to all associated sources |
| 🔑 **SSO Across Dashboards** | Single Sign-On from main app to all MCP dashboard iframes via signed tokens |
| 📝 **Plugin File Editor** | Browse, view, edit, and reload MCP plugin files directly from the dashboard |
| 🎨 **No-Code Plugin Designer** | Visual 7-step wizard to create MCP plugins from your browser — zero coding |
| 👥 **Group-Based Access Control** | Identity provider groups flow through SSO tokens — indexes, sources, and tools filtered by membership |

---

## Design → Deploy → Act

ContextWeaver turns **domain experts into AI platform builders**. No coding required.

| Step | Phase | What Happens |
|------|-------|-------------|
| 🎨 | **Design** | Open the Plugin Designer. Add your data sources (URLs, wikis, files), describe what you want in plain English, pick tools (Teams, ADO, email). |
| 🚀 | **Deploy** | Click Generate — the system creates a real plugin.zip with Python tools, knowledge indexes, and multi-step prompts. Upload to any MCP engine. |
| ⚡ | **Act** | Enable the plugin, and the AI agent can now search your data, execute tools, and take actions — all within your group's access controls. |

---

## Built for Everyone — Zero to Production in Minutes

ContextWeaver is designed so **anyone** — business analysts, domain experts, IT ops, or seasoned developers — can create, share, and deploy AI-powered plugins **without writing a single line of code**.

### For Non-Programmers

- ✅ **Visual Plugin Designer** — describe what you need in plain English, pick data sources, select tools, click Generate. Done.
- ✅ **Drag-and-drop connectors** — connect to ServiceNow, SharePoint, Confluence, ADO, Teams, and more with pre-built templates.
- ✅ **One-click deploy & share** — your plugin is live in seconds. Share with your team, group, or the entire org.
- ✅ **Real-time plugin marketplace** — browse and enable plugins others have shared, adding their knowledge & tools to your AI agent.
- ✅ **No infrastructure knowledge needed** — Helm, Docker, Kubernetes are all abstracted away. You interact with a clean web UI.

### For Programmers

- ✅ **Full MCP plugin schema** — write custom tools in Python with typed args, multi-step prompts, and dynamic resource handlers.
- ✅ **In-browser file editor** — edit plugin code live, reload, and test without SSH or kubectl.
- ✅ **OCI Registry & Helm integration** — push plugin images to the built-in OCI registry and deploy with Helm charts.
- ✅ **Connector SDK** — extend the connector catalog with custom REST/GraphQL adapters that non-programmers can then use visually.
- ✅ **VS Code & CLI integration** — connect from VS Code, GitHub Copilot, or any MCP-compatible client via SSE transport.

### The Flywheel Effect

**Programmers** build reusable connectors and advanced tools once → **Non-programmers** compose them into plugins through the visual designer → Plugins are **dynamically instantiated** as live MCP servers → **Shared** across teams with org/group/private visibility → Everyone's AI agent gets smarter as more plugins are contributed.

*One plugin created by a domain expert can serve hundreds of users instantly — no deployment tickets, no code reviews, no waiting.*

---

## Technology Stack

`Python / Flask` · `FastMCP` · `MongoDB` · `Ollama / Azure OpenAI` · `Azure AI Search` · `Docker` · `Helm / AKS` · `Entra ID` · `Keycloak OIDC` · `Nginx Ingress` · `OCI Registry (Zot)` · `Authlib` · `Bootstrap 5` · `SSE Transport`

---

## Demo: Enterprise Incident Management

The **Load Demo Data** button (Setup page) creates a complete incident management scenario that demonstrates ContextWeaver's RBAC, connector hierarchy, and plugin visibility.

### Architecture Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px', 'fontFamily': 'arial'}}}%%
graph TB
    subgraph Plugins["PLUGINS"]
        IC["Incident Commander\norg - everyone"]
        DO["Dev On-Call\ngroup - Dev only"]
        QS["QA Sentinel\ngroup - SQA only"]
    end

    subgraph Connector["BRAINZBYTES OPS — Connector Alias"]
        PROD["Production\ncritical + high only\nPROD_KEY"]
        STAG["Staging\nall severities\nSTG_KEY"]
        SAND["Sandbox\nall severities\nSANDBOX_KEY"]

        subgraph Extensions["GROUP EXTENSIONS"]
            DEV_EXT["Dev ext\nproject: DevSprint"]
            SQA_EXT["SQA ext\nproject: QARegression"]
        end
    end

    subgraph Cosmos["AZURE COSMOS DB"]
        INC[("Incidents\n10 records")]
        RUN[("Runbooks\n5 records")]
        OC[("On-Call\n3 records")]
        NOTES[("Notes\nprivate")]
    end

    IC ==> SAND
    DO ==> STAG
    QS ==> STAG
    STAG -.-> Extensions

    Connector ==> Cosmos

    style Plugins fill:#1e3a5f,stroke:#3b82f6,stroke-width:3px,color:#fff
    style Connector fill:#134e4a,stroke:#14b8a6,stroke-width:3px,color:#fff
    style Cosmos fill:#3b1f6e,stroke:#8b5cf6,stroke-width:3px,color:#fff
    style Extensions fill:#713f12,stroke:#f59e0b,stroke-width:2px,color:#fff
    style IC fill:#16a34a,stroke:#15803d,color:#fff
    style DO fill:#d97706,stroke:#b45309,color:#fff
    style QS fill:#2563eb,stroke:#1d4ed8,color:#fff
    style PROD fill:#dc2626,stroke:#b91c1c,color:#fff
    style STAG fill:#d97706,stroke:#b45309,color:#fff
    style SAND fill:#16a34a,stroke:#15803d,color:#fff
    style DEV_EXT fill:#f59e0b,stroke:#d97706,color:#000
    style SQA_EXT fill:#f59e0b,stroke:#d97706,color:#000
    style INC fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style RUN fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style OC fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style NOTES fill:#8b5cf6,stroke:#7c3aed,color:#fff
```

All 6 tools are shared across the 3 connector clones: `search_incidents`, `create_incident`, `escalate_incident`, `get_runbook`, `add_note`, `my_oncall`.

---

### How Sample Data Mimics Real-World Systems

The demo uses **Cosmos DB containers** to simulate external systems. In production, these would be replaced by real APIs with real credentials stored in the vault.

| Demo (Sample Data) | Real-World Equivalent | Auth Required |
|--------------------|----------------------|---------------|
| `cerebro-incidents` — 10 sample records in Cosmos, no API key needed | **PagerDuty / Opsgenie** — REST API: api.pagerduty.com | 🔒 API Token |
| `cerebro-runbooks` — 5 sample runbooks in Cosmos, plain text steps | **Confluence / ADO Wiki** — REST API: wiki.atlassian.net | 🔒 OAuth / PAT |
| `cerebro-oncall` — 3 schedule records in Cosmos, static schedules | **PagerDuty Schedules** — Live rotation API | 🔒 API Token + Team scope |
| `cerebro-incident-notes` — Private notes in Cosmos, filtered by author email | **Slack / Teams** — Webhook + Channel API | 🔒 Webhook URL + Bot Token |

In production, swap the Cosmos queries in `tools.py` for real REST API calls. The connector config provides the endpoint, API key, and project — resolved per-user via the hierarchy. Secrets are stored in the vault, never in the database.

---

### Connector Security Model

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'fontFamily': 'arial'}}}%%
graph LR
    ORG["ORG CONFIG\nBase settings + secrets"] ==>|"Team lead\noverrides"| GRP["GROUP OVERRIDE\nTeam-specific values"]
    GRP ==>|"User\noverrides"| PVT["PRIVATE OVERRIDE\nPersonal config"]
    PVT ==>|"Merge"| RES["RESOLVED CONFIG\nFinal runtime values"]

    style ORG fill:#16a34a,stroke:#15803d,stroke-width:3px,color:#fff
    style GRP fill:#d97706,stroke:#b45309,stroke-width:3px,color:#fff
    style PVT fill:#2563eb,stroke:#1d4ed8,stroke-width:3px,color:#fff
    style RES fill:#7c3aed,stroke:#6d28d9,stroke-width:3px,color:#fff

    linkStyle 0 stroke:#15803d,stroke-width:3px
    linkStyle 1 stroke:#1d4ed8,stroke-width:3px
    linkStyle 2 stroke:#6d28d9,stroke-width:3px
```

Each layer only overrides fields it needs:

| Layer | endpoint | project | api_key | channel |
|-------|----------|---------|---------|---------|
| **Org Config** | api.prod.com | Platform | ORG_KEY | — |
| **Group Override** | *(inherited)* | DevSprint | DEV_KEY | — |
| **Private Override** | *(inherited)* | *(inherited)* | MY_KEY | my-alerts |
| **Resolved** | api.prod.com | DevSprint | MY_KEY | my-alerts |

**Key principles:**
- Each layer only overrides fields it needs — blank fields inherit from below
- Secrets are stored in a **pluggable vault** (Azure Key Vault / HashiCorp / AWS / local file) — Cosmos stores only `@vault:` references
- UI never sees actual secrets — only masked placeholders
- At runtime, `ctx.get_connector()` resolves vault references silently
- No credentials in generated code

#### Vault Integration (Implemented)

| Backend | Use Case | Auth Method |
|---------|----------|-------------|
| **Azure Key Vault** | Azure / production | Managed Identity |
| **HashiCorp Vault** | Multi-cloud / on-prem | Token / AppRole |
| **AWS Secrets Manager** | AWS deployments | IAM Role |
| **Local file** `.vault.json` | Dev / sim mode | Filesystem |

**Flow:** Secret value → vault → Cosmos stores `@vault:cw-org-{id}-{field}` → UI shows ●●●●●● → Runtime resolves silently via `get_connector()`

---

### Users & Groups

| User | Group | Role | Sees Plugins |
|------|-------|------|-------------|
| **ajaymgr** | ContextWeaver-Mgr | Manager | All 3 plugins (manager override) |
| **ajaydev** | ContextWeaver-Dev | Developer | Incident Commander + Dev On-Call |
| **ajaysqa** | ContextWeaver-SQA | SQA | Incident Commander + QA Sentinel |

---

### Connector: BrainzBytes Ops

One connector alias with 3 clones — same 6 tools, different configs. No external APIs needed — all tools read/write Cosmos DB directly.

| Clone | Environment | Severity Filter | Used By |
|-------|------------|----------------|---------|
| Production | production | critical, high only | Managers |
| Staging | staging | all | Dev + SQA (with group extensions) |
| Sandbox | sandbox | all | Everyone (Incident Commander) |

**Group Extensions on Staging:**
- 👥 Dev: `default_project: DevSprint`, `notify_channel: #dev-alerts`
- 👥 SQA: `default_project: QARegression`, `notify_channel: #qa-alerts`

---

### Tools (6 per connector)

| Tool | Description | Cosmos Container |
|------|-------------|-----------------|
| `search_incidents` | Search incidents by keyword and severity | cerebro-incidents |
| `create_incident` | Create a new incident record | cerebro-incidents |
| `escalate_incident` | Escalate an incident to on-call | cerebro-incidents |
| `get_runbook` | Find remediation runbook for an error type | cerebro-runbooks |
| `add_note` | Add a private note to an incident | cerebro-incident-notes |
| `my_oncall` | Show current user's on-call schedule | cerebro-oncall |

---

### Plugins

#### 🌐 Incident Commander (org — everyone)

- **Connector:** BrainzBytes Ops — Sandbox
- **Intent:** When someone asks about incidents, search the incident database. For troubleshooting, find the relevant runbook. Show incident status and trends.
- **Prompts:**
  - `check-status` — "What's the current status of {service_name}?"
  - `find-runbook` — "Find the runbook for {error_type}"
  - `recent-incidents` — "Show incidents from the last {hours} hours"
- **Resources:** `knowledge://incident-commander/runbooks`, `status://incident-commander/dashboard`

#### 👥 Dev On-Call Assistant (group: ContextWeaver-Dev)

- **Connector:** BrainzBytes Ops — Staging (Dev extension: project=DevSprint)
- **Intent:** Help the Dev on-call engineer triage alerts. Search staging incidents for the DevSprint team. Create new incidents when alerts fire. Escalate critical issues.
- **Prompts:**
  - `triage-alert` — "An alert fired for {service}: {error_message}. Triage this with severity {severity}."
  - `sprint-incidents` — "Show all open DevSprint incidents"
  - `deploy-check` — "Check deployment health for {service}"
- **Resources:** `knowledge://dev-oncall/runbooks`

#### 👥 QA Sentinel Incidents (group: ContextWeaver-SQA)

- **Connector:** BrainzBytes Ops — Staging (SQA extension: project=QARegression)
- **Intent:** Help QA engineers track regression incidents. Search staging incidents for the QARegression team. Create incidents for test failures.
- **Prompts:**
  - `regression-incident` — "Report regression in {feature}: {description}, severity {severity}"
  - `test-failure-report` — "Test suite {suite_name} has failures. Investigate."
- **Resources:** `knowledge://qa-incidents/regressions`

---

### Sample Data

| Data Set | Count | Details |
|----------|-------|---------|
| 🚨 **Incidents** | 10 | 2 critical, 3 high, 3 medium, 2 low — across production, staging, sandbox |
| 📋 **Runbooks** | 5 | Login failure, deploy rollback, DB connection, API latency, memory leak |
| 📞 **On-Call** | 3 | ajaymgr: Incident Commander, ajaydev: Dev On-Call, ajaysqa: QA On-Call |

---

### Sample Prompts to Try

| User | Prompt | Expected |
|------|--------|----------|
| Any | "Search for login incidents" | Finds "Login service returning 503" |
| Any | "Find the runbook for database connection issues" | Returns DB Connection Pool Recovery steps |
| Any | "Show my on-call schedule" | Returns user-specific on-call info |
| ajaymgr | "Show all critical incidents" | Login 503 + DB pool exhausted |
| ajaydev | "Triage: auth-service returning 503 errors" | Searches incidents + finds login runbook |
| ajaydev | "Create incident: unit tests failing, medium" | Creates new incident in cerebro-incidents |
| ajaysqa | "Report regression in checkout: tax wrong" | Creates QARegression incident |
| ajaysqa | "Show open QA regression incidents" | Finds checkout + performance regression |

---

### Privacy & RBAC Demonstration

- **ajaydev cannot see QA Sentinel** — group visibility blocks it
- **ajaysqa cannot see Dev On-Call** — group visibility blocks it
- **ajaymgr sees everything** — manager role override
- **Private notes** — `add_note` stores author email, only visible to the note creator
- **Connector extensions** — Dev team's staging config (project=DevSprint) is invisible to SQA
- **Same tool, different data** — `search_incidents` returns different results based on connector config + user groups

---

## ContextWeaver vs. MCP Server Ecosystem

The MCP ecosystem has 200+ servers — from official reference implementations (Anthropic) to vendor-specific integrations. Here's how ContextWeaver compares.

### Feature Comparison

| Capability | ContextWeaver | MCP Reference Servers (Anthropic) | Vendor Servers (GitHub, Slack) | Paragon ActionKit (130+ SaaS) |
|-----------|--------------|----------------------------------|-------------------------------|-------------------------------|
| MCP Tools | ✅ Visual wizard + custom code | ✅ Code-only | ✅ Code-only | ✅ Pre-built |
| MCP Resources | ✅ Visual + auto-generated | ✅ Code-only | ⚠️ Limited | ❌ |
| MCP Prompts | ✅ Visual editor with {args} | ✅ Code-only | ❌ Most don't implement | ❌ |
| **No-Code Plugin Builder** | **✅ 7-step wizard** | ❌ Write code | ❌ Write code | ⚠️ Config UI |
| **RBAC / Visibility** | **✅ Org/Group/Private** | ❌ None | ❌ None | ⚠️ API key scoping |
| **Multi-Tenant / Multi-Team** | **✅ Groups + extensions** | ❌ Single user | ❌ Single user | ⚠️ Workspace-level |
| Connector Hierarchy | ✅ Org→Group→Private overrides | ❌ Flat config | ❌ Flat config | ❌ Flat config |
| RAG / Knowledge Indexing | ✅ Azure AI Search + Cosmos | ❌ | ❌ | ❌ |
| Plugin Marketplace / Registry | ✅ My Plugins + upload to engine | ✅ npm/pip packages | ✅ MCP Registry | ✅ SaaS catalog |
| Jobs / Audit Trail | ✅ Cosmos-persisted with logs | ❌ | ❌ | ⚠️ API logs |
| SSO / Enterprise Auth | ✅ Entra ID / Keycloak OIDC | ❌ | ⚠️ Varies | ✅ |
| **Secret Management** | **✅ Vault-backed (AKV/HC/AWS)** | ⚠️ Env vars only | ⚠️ Env vars only | ✅ OAuth vault |
| Deployment | ✅ K8s + Docker + local | ⚠️ Local npx/pip | ⚠️ Varies | ✅ SaaS hosted |

---

### Cloud, SaaS & Deployment Flexibility

ContextWeaver's backend is designed to be **swappable** across cloud providers, SaaS-hosted, enterprise on-prem, and personal deployments.

| Component | Azure (Current) | AWS (Planned) | GCP (Planned) | Local (Current) | SaaS (Planned) |
|-----------|----------------|---------------|---------------|-----------------|----------------|
| Data | Cosmos DB | DynamoDB | Firestore | SQLite | Managed |
| Vectors | AI Search | OpenSearch | Vertex AI Search | SQLite Vectors | Managed |
| Embeddings | Azure OpenAI | Bedrock | Vertex AI | Ollama | Managed |
| Auth | Entra ID | Cognito | Firebase Auth | None (dev) | SSO Federation |
| Secrets | Key Vault ✅ | Secrets Manager ✅ | Secret Manager | Local file ✅ | Managed Vault |
| Compute | AKS | EKS | GKE | Docker Desktop | Auto-scaling |

The abstraction layer (`cerebro_client.py`) checks env vars at startup and routes to the appropriate backend. Switch clouds by changing environment variables — zero code changes.

---

### Key Differentiators

| | No-Code MCP Builder | Enterprise RBAC | RAG + MCP + Actions |
|-|---------------------|-----------------|---------------------|
| | Most MCP servers require writing Python/TypeScript. ContextWeaver's **7-step wizard** generates complete plugins with prompts, resources, and tools — from plain English. | No other MCP platform offers **org/group/private visibility** with connector credential hierarchy. ContextWeaver is the only multi-tenant MCP server with per-team data isolation. | Others do RAG or MCP separately. ContextWeaver **unifies knowledge indexing, AI search, MCP protocol, and real tool execution** in one platform — from wiki to action. |

---

## Roadmap

### 🏪 Plugin Marketplace
Publish plugins to a shared registry — consumable by other ContextWeaver instances, VS Code, Claude Desktop, or any MCP client.
- 📦 Publish as .zip or OCI image
- 🌐 Public/private registry
- ⭐ Ratings & reviews
- 📋 Versioning & changelogs
- 🔒 Org-scoped private marketplace

### ✅ Enterprise Vault (Implemented)
Connector secrets stored in a pluggable vault — never in the database. Cosmos stores only `@vault:` references. Secrets resolved silently at runtime via `get_connector()`.
- ✅ Azure Key Vault
- ✅ AWS Secrets Manager
- ✅ HashiCorp Vault
- ✅ Local file backend (dev)
- 🔄 Auto-rotation (planned)
- 📊 Audit trail (planned)

### 🌐 ContextWeaver as a Service (SaaS)
Fully managed — sign up, build plugins, deploy. No infrastructure to manage.
- ☁️ Multi-tenant hosting
- 💳 Pay-per-plugin pricing
- 🔗 SSO federation (SAML/OIDC)
- 📈 Auto-scaling engines
- 🌍 Multi-region

### 🔌 Cross-Platform MCP Interoperability
Plugins built here work everywhere — not locked to ContextWeaver.
- 🖥️ VS Code (Copilot Agent mode)
- 💬 Claude Desktop
- 🤖 GitHub Copilot CLI
- 📡 SSE / Streamable HTTP transport
- 📋 MCP Registry compatible
