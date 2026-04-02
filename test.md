
# ContextWeaver

**Enterprise Knowledge Orchestration, Agentic AI & Action Platform**

> Design plugins visually · Deploy to MCP engines · Act with AI agents — all with enterprise RBAC, multi-tenant isolation, and zero coding required.

---

## The Problem

The Model Context Protocol (MCP) ecosystem has 200+ servers — from Anthropic's reference implementations to vendor-specific integrations (GitHub, Slack, Jira, etc.). But they all share the same limitations:

| Gap | Impact |
|-----|--------|
| **Code-only** | Every MCP server requires writing Python/TypeScript. Domain experts can't build plugins. |
| **Single-user** | No concept of teams, groups, or visibility. Everyone sees everything. |
| **Flat credentials** | API keys stored in env vars or config files. No hierarchy, no per-team scoping. |
| **Siloed** | Each server does one thing (GitHub OR Jira OR Slack). No unified knowledge + action platform. |
| **No RAG** | MCP servers expose tools but don't index knowledge. Search and actions are separate systems. |

**ContextWeaver solves all of these.**

---

## The Solution

ContextWeaver is a **3-layer platform** that unifies knowledge indexing, AI search, MCP protocol, and real tool execution:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'fontFamily': 'arial'}}}%%
graph TB
    subgraph Cerebro["CEREBRO — Application Layer"]
        D["Dashboard"]
        W["Plugin Designer Wizard"]
        C["Chat & Agent Hub"]
        R["RBAC & SSO"]
    end

    subgraph Engine["MCP ENGINE — Protocol Layer"]
        P["Plugin Runtime"]
        T["MCP Tools"]
        RS["MCP Resources"]
        PR["MCP Prompts"]
    end

    subgraph Data["DATA LAYER — Swappable Backend"]
        DB[("Cosmos DB / DynamoDB / SQLite")]
        VS[("AI Search / OpenSearch / SQLite")]
        LLM["Azure OpenAI / Bedrock / Ollama"]
    end

    Cerebro ==> Engine
    Engine ==> Data

    style Cerebro fill:#1e3a5f,stroke:#2563eb,stroke-width:3px,color:#fff
    style Engine fill:#134e4a,stroke:#14b8a6,stroke-width:3px,color:#fff
    style Data fill:#3b1f6e,stroke:#8b5cf6,stroke-width:3px,color:#fff
    style D fill:#3b82f6,stroke:#1d4ed8,color:#fff
    style W fill:#3b82f6,stroke:#1d4ed8,color:#fff
    style C fill:#3b82f6,stroke:#1d4ed8,color:#fff
    style R fill:#3b82f6,stroke:#1d4ed8,color:#fff
    style P fill:#14b8a6,stroke:#0d9488,color:#fff
    style T fill:#14b8a6,stroke:#0d9488,color:#fff
    style RS fill:#14b8a6,stroke:#0d9488,color:#fff
    style PR fill:#14b8a6,stroke:#0d9488,color:#fff
    style DB fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style VS fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style LLM fill:#8b5cf6,stroke:#7c3aed,color:#fff
```

---

## Key Features

### 🎨 No-Code MCP Plugin Builder (7-Step Wizard)

Build complete MCP plugins from your browser — no coding required:

1. **What's Your Idea?** — Describe in plain English, auto-fills name/description
2. **Knowledge Sources** — Add URLs, files, wikis with live validation
3. **MCP Prompts** — Define conversation templates with `{variables}`
4. **MCP Resources** — Expose data via `knowledge://` URIs
5. **MCP Tools** — Attach connectors, each with its own tools
6. **Review & Preview** — MCP protocol preview (Prompts/Resources/Tools tabs)
7. **Generate & Deploy** — One-click generate, upload to engine, enable

The wizard generates: `plugin.yaml`, `tools.py`, `resources.py`, `prompts.py`, and sample data files.

### 🔐 Enterprise RBAC

Three-tier visibility model enforced across all plugins, indexes, and connectors:

| Visibility | Who Sees It | Use Case |
|-----------|------------|----------|
| 🌐 **Organization** | Everyone | Shared knowledge, org-wide tools |
| 👥 **Group** | Group members only | Team-specific data, dev/QA isolation |
| 🔒 **Private** | Owner only | Personal notes, custom configs |

- **Role hierarchy**: Developer → SQA → Manager (manager sees everything)
- **SSO**: Entra ID (Azure AD) or Keycloak OIDC
- **Per-request auth**: SSO token validated on every API call (stateless)

### 🔌 Connector Hierarchy

Connectors are reusable integrations with a **3-level config override system**:

```
🌐 Org Config          (manager sets base config)
  └─ 👥 Group Override  (team lead overrides specific fields)
      └─ 🔒 Private Override  (each user overrides their own)
          = ✅ Resolved Config  (what the tool actually uses)
```

- **Alias & Clone**: Create a connector template, clone it for different environments (Production/Staging/Sandbox)
- **Secret fields**: Marked with 🔒, stored as password type, masked in UI
- **Icon picker**: 33 software icons (Jira, Teams, Slack, GitHub, etc.) + ContextWeaver logo
- **Custom connectors**: Dynamic key/value config + Python tool code editor

### 🧠 RAG + MCP + Actions (Unified)

Most platforms do RAG *or* MCP separately. ContextWeaver unifies them:

1. **Index** knowledge from URLs, files, wikis, APIs → Azure AI Search
2. **Search** with vector + keyword hybrid → accurate cited answers
3. **Act** with MCP tools → create tickets, send notifications, trigger pipelines
4. **All in one prompt**: "Search for login failures, find the runbook, and create a Jira ticket"

---

## How It Works

### Design → Deploy → Act

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'fontFamily': 'arial'}}}%%
graph LR
    A["DESIGN\nPlugin Designer\n7-Step Wizard"] ==>|"Generate .zip"| B["DEPLOY\nUpload to\nMCP Engine"]
    B ==>|"Enable"| C["ACT\nAI Agent Invokes\nTools & Searches"]

    style A fill:#0891b2,stroke:#0e7490,stroke-width:3px,color:#fff
    style B fill:#16a34a,stroke:#15803d,stroke-width:3px,color:#fff
    style C fill:#d97706,stroke:#b45309,stroke-width:3px,color:#fff

    linkStyle 0 stroke:#0e7490,stroke-width:3px
    linkStyle 1 stroke:#16a34a,stroke-width:3px
```

1. **Design**: Open the Plugin Designer. Describe your idea, add data sources, define prompts, attach connectors.
2. **Deploy**: Click Generate — the system creates a plugin.zip with Python tools, knowledge indexes, and multi-step prompts. Upload to any MCP engine.
3. **Act**: Enable the plugin. The AI agent can now search your data, execute tools, and take actions — all within your group's access controls.

---

## Demo: Enterprise Incident Management

The `Load Demo Data` button creates a complete incident management scenario:

### Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px', 'fontFamily': 'arial'}}}%%
graph TB
    subgraph Plugins["PLUGINS"]
        IC["Incident Commander\nOrg - Everyone"]
        DO["Dev On-Call\nDev Group Only"]
        QS["QA Sentinel\nSQA Group Only"]
    end

    subgraph Connector["BRAINZBYTES OPS — Connector Alias"]
        PROD["Production\nCritical + High Only"]
        STAG["Staging\nAll Severities"]
        SAND["Sandbox\nAll Severities"]

        subgraph Extensions["GROUP EXTENSIONS"]
            DEV_EXT["Dev Override\nproject: DevSprint"]
            SQA_EXT["SQA Override\nproject: QARegression"]
        end
    end

    subgraph Cosmos["AZURE COSMOS DB"]
        INC[("cerebro-incidents\n10 records")]
        RUN[("cerebro-runbooks\n5 records")]
        OC[("cerebro-oncall\n3 records")]
        NOTES[("cerebro-incident-notes")]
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
    style IC fill:#3b82f6,stroke:#2563eb,color:#fff
    style DO fill:#3b82f6,stroke:#2563eb,color:#fff
    style QS fill:#3b82f6,stroke:#2563eb,color:#fff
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

### Users & Groups

| User | Group | Role | Sees Plugins |
|------|-------|------|-------------|
| ajaymgr | ContextWeaver-Mgr | Manager | All 3 (manager override) |
| ajaydev | ContextWeaver-Dev | Developer | Incident Commander + Dev On-Call |
| ajaysqa | ContextWeaver-SQA | SQA | Incident Commander + QA Sentinel |

### Connectors: BrainzBytes Ops (1 Alias → 3 Clones)

| Clone | Environment | Severity Filter | Used By |
|-------|------------|----------------|---------|
| Production | production | critical, high only | Managers |
| Staging | staging | all | Dev + SQA (with group extensions) |
| Sandbox | sandbox | all | Everyone |

**Group Extensions on Staging:**
- 👥 Dev: `default_project: DevSprint`, `notify_channel: #dev-alerts`
- 👥 SQA: `default_project: QARegression`, `notify_channel: #qa-alerts`

### Tools (6 per connector, all read/write Cosmos DB)

| Tool | Description |
|------|------------|
| `search_incidents` | Search incidents by keyword and severity |
| `create_incident` | Create a new incident record |
| `escalate_incident` | Escalate to on-call engineer |
| `get_runbook` | Find remediation runbook |
| `add_note` | Add private note (visible only to author) |
| `my_oncall` | Show current user's on-call schedule |

### Plugins

#### 🌐 Incident Commander (org — everyone)
- **Connector**: Sandbox
- **Prompts**: check-status, find-runbook, recent-incidents
- **Resources**: `knowledge://incident-commander/runbooks`, `status://incident-commander/dashboard`

#### 👥 Dev On-Call Assistant (group: ContextWeaver-Dev)
- **Connector**: Staging (Dev extension: project=DevSprint)
- **Prompts**: triage-alert, sprint-incidents, deploy-check
- **Resources**: `knowledge://dev-oncall/runbooks`

#### 👥 QA Sentinel Incidents (group: ContextWeaver-SQA)
- **Connector**: Staging (SQA extension: project=QARegression)
- **Prompts**: regression-incident, test-failure-report
- **Resources**: `knowledge://qa-incidents/regressions`

### Sample Data

- **10 incidents** — 2 critical, 3 high, 3 medium, 2 low (across production/staging/sandbox)
- **5 runbooks** — login failure, deploy rollback, DB connection, API latency, memory leak
- **3 on-call entries** — one per user with schedules and escalation chains

### Sample Prompts

| User | Prompt | Expected Result |
|------|--------|----------------|
| Any | "Search for login incidents" | Finds "Login service returning 503" |
| Any | "Find the runbook for database connection issues" | Returns DB Connection Pool Recovery steps |
| Any | "Show my on-call schedule" | Returns user-specific on-call info |
| ajaymgr | "Show all critical incidents" | Login 503 + DB pool exhausted |
| ajaydev | "Triage: auth-service returning 503 errors" | Searches incidents + finds login runbook |
| ajaydev | "Create incident: unit tests failing, medium" | Creates new incident |
| ajaysqa | "Report regression in checkout: tax wrong" | Creates QARegression incident |
| ajaysqa | "Show open QA regression incidents" | Finds checkout + performance regression |

### Privacy Demonstration

- **ajaydev cannot see QA Sentinel** — group visibility blocks it
- **ajaysqa cannot see Dev On-Call** — group visibility blocks it
- **ajaymgr sees everything** — manager role override
- **Private notes** — `add_note` stores author email, only visible to the note creator
- **Connector extensions** — Dev team's staging config is invisible to SQA
- **Same tool, different data** — `search_incidents` returns different results based on connector config + user groups

---

## How Sample Data Mimics Real-World Systems

The demo uses Cosmos DB containers to simulate external systems:

| Demo (Sample Data) | Real World Equivalent | Auth Required |
|--------------------|-----------------------|--------------|
| `cerebro-incidents` (Cosmos) | PagerDuty / Opsgenie API | 🔒 API Token |
| `cerebro-runbooks` (Cosmos) | Confluence / ADO Wiki | 🔒 OAuth / PAT |
| `cerebro-oncall` (Cosmos) | PagerDuty Schedules API | 🔒 API Token + Team scope |
| `cerebro-incident-notes` (Cosmos) | Slack / Teams Webhook | 🔒 Webhook URL + Bot Token |

In production, swap the Cosmos queries in `tools.py` for real REST API calls. The connector config provides the endpoint, API key, and project — resolved per-user via the hierarchy.

---

## Connector Security Model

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
- Secrets marked with 🔒 are stored as `type=password` and masked in the UI
- No credentials in generated code — tools use `ctx.get_connector()` which resolves at runtime
- Clone a connector to create environment variants (same tools, different configs)
- Alias groups connectors with the same template in the UI

---

## Competitive Comparison

| Capability | ContextWeaver | MCP Reference Servers (Anthropic) | Vendor Servers (GitHub, Slack) | Paragon ActionKit |
|-----------|--------------|----------------------------------|-------------------------------|-------------------|
| MCP Tools | ✅ Visual + code | ✅ Code-only | ✅ Code-only | ✅ Pre-built |
| MCP Resources | ✅ Visual + auto | ✅ Code-only | ⚠️ Limited | ❌ |
| MCP Prompts | ✅ Visual editor | ✅ Code-only | ❌ Most skip | ❌ |
| **No-Code Builder** | **✅ 7-step wizard** | ❌ Write code | ❌ Write code | ⚠️ Config UI |
| **RBAC / Visibility** | **✅ Org/Group/Private** | ❌ None | ❌ None | ⚠️ API key scoping |
| **Multi-Tenant** | **✅ Groups + extensions** | ❌ Single user | ❌ Single user | ⚠️ Workspace |
| Connector Hierarchy | ✅ Org→Group→Private | ❌ Flat | ❌ Flat | ❌ Flat |
| RAG / Knowledge | ✅ Azure AI Search | ❌ | ❌ | ❌ |
| Jobs / Audit | ✅ Cosmos-persisted | ❌ | ❌ | ⚠️ API logs |
| SSO / Auth | ✅ Entra / Keycloak | ❌ | ⚠️ Varies | ✅ |
| Secret Management | ✅ Masked + env vars | ⚠️ Env only | ⚠️ Env only | ✅ OAuth vault |
| Deployment | ✅ K8s + Docker + local | ⚠️ Local npx | ⚠️ Varies | ✅ SaaS |

---

## Cloud & Deployment Flexibility

ContextWeaver's backend is **swappable** across cloud providers via environment variables — zero code changes:

| Component | Azure (Current) | AWS (Planned) | GCP (Planned) | Local (Current) | SaaS (Planned) |
|-----------|----------------|---------------|---------------|-----------------|----------------|
| Data | Cosmos DB | DynamoDB | Firestore | SQLite | Managed |
| Vectors | AI Search | OpenSearch | Vertex AI Search | SQLite Vectors | Managed |
| Embeddings | Azure OpenAI | Bedrock | Vertex AI | Ollama | Managed |
| Auth | Entra ID | Cognito | Firebase Auth | None (dev) | SSO Federation |
| Secrets | Key Vault | Secrets Manager | Secret Manager | .env files | Managed Vault |
| Compute | AKS | EKS | GKE | Docker Desktop | Auto-scaling |

The abstraction layer (`cerebro_client.py`) checks env vars at startup and routes to the appropriate backend.

---

## Roadmap

### 🏪 Plugin Marketplace
Publish plugins to a shared registry — consumable by other ContextWeaver instances, VS Code, Claude Desktop, or any MCP client.
- Publish as .zip or OCI image
- Public or private registry
- Ratings & reviews, versioning & changelogs
- Org-scoped private marketplace

### 🔐 Enterprise Vault
Connector secrets stored in a dedicated vault — never in the database.
- Azure Key Vault, AWS Secrets Manager, HashiCorp Vault
- Auto-rotation and access audit trail
- Only vault references stored in connector config

### 🌐 ContextWeaver as a Service (SaaS)
Fully managed cloud deployment — sign up, create plugins, deploy.
- Multi-tenant hosting, pay-per-plugin pricing
- SSO federation (SAML/OIDC)
- Auto-scaling engines, multi-region

### 🔌 Cross-Platform MCP Interoperability
Plugins built in ContextWeaver work everywhere MCP is supported:
- VS Code (Copilot Agent mode)
- Claude Desktop
- GitHub Copilot CLI
- Any SSE/StreamableHTTP client
- MCP Registry compatible

---

## Getting Started

### Prerequisites
- Docker Desktop with Kubernetes enabled
- Azure subscription (for hybrid mode) or run in local sim mode
- Node.js 18+ (for setup script)

### Quick Start

```powershell
# Clone the repo
git clone <repo-url>
cd cerebro

# Edit config.json with your Azure credentials (or skip for sim mode)
notepad config.json

# One-click deploy
.\setup.ps1
```

### Load Demo Data

1. Navigate to `https://localhost`
2. Log in as manager
3. Go to **Setup** tab → click **Load Demo Data**
4. Go to **Designer** → **My Plugins** → **Toggle All** → **Upload Selected**
5. Go to **AI Hub** → click the MCP server → **Plugins** → **Enable** each plugin
6. Try: "Search for login incidents"

---

## For Developers

### Plugin Structure

```
my-plugin/
├── plugin.yaml          # Manifest (metadata + configuration)
├── tools.py             # MCP tools (Python functions)
├── resources.py         # MCP resources (data endpoints)
├── prompts.py           # MCP prompts (conversation templates)
└── samples/             # Sample data files for indexing
    ├── intent-context.md
    └── source-excerpt.md
```

### plugin.yaml Schema

```yaml
name: my-plugin
version: 1.0.0
display_name: My Plugin
description: What this plugin does
author: user@example.com

index_groups:
  - name: my-plugin-index
    description: Knowledge index
    visibility: org

modules:
  tools: tools.py
  resources: resources.py
  prompts: prompts.py

samples:
  - path: samples/intent-context.md
    target_index: my-plugin-index
    content_type: markdown
```

### Tool Pattern

```python
@plugin_tool(name="search-knowledge",
             description="Search the knowledge base")
def search_knowledge(query: str, top: int = 5) -> str:
    ctx = get_context()
    results = ctx.client.search_index("my-index", query, top,
                                       user_email=ctx.user_email)
    return format_results(results)
```

### Connector Tool Pattern

```python
@plugin_tool(name="create-ticket",
             description="Create a ticket in the project tracker")
def create_ticket(title: str, description: str) -> str:
    ctx = get_context()
    conn = ctx.get_connector("my-connector-id")
    config = conn.get_config(user_email=ctx.user_email,
                              user_groups=ctx.user_groups)
    # config has resolved values (org → group → private)
    response = requests.post(
        f"{config['endpoint']}/api/tickets",
        headers={"Authorization": f"Bearer {os.environ[config['api_key_env']]}"},
        json={"title": title, "description": description})
    return response.json()
```

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Bootstrap 5 (dark theme), vanilla JavaScript |
| Backend | Python 3.12, Flask, Gunicorn |
| MCP Protocol | FastMCP (Python SDK), SSE + StreamableHTTP |
| Data | Azure Cosmos DB / MongoDB / SQLite |
| Search | Azure AI Search / SQLite Vectors |
| LLM | Azure OpenAI / Ollama |
| Auth | Entra ID (OIDC) / Keycloak / EasyAuth |
| Deployment | Docker, Kubernetes (AKS/EKS/GKE/Docker Desktop) |
| Infrastructure | Helm charts, nginx ingress, TLS |

---

*Built with ❤️ for enterprise knowledge management & agentic AI orchestration*
