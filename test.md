Welcome to the pmstats wiki!
# 🧶 ContextWeaver Documentation

> **Enterprise RAG Orchestration, Agentic AI & Action Platform**
>
> Turn your organization's scattered knowledge into an intelligent, queryable brain — personalized for every user, team, and department — then act on it.

---

## 📑 Table of Contents

- [Welcome](#welcome)
  - [Platform Overview](#platform-overview)
  - [Architecture at a Glance](#architecture-at-a-glance)
- [Quick Start](#-quick-start)
  - [Prerequisites](#prerequisites)
  - [5-Minute Setup](#5-minute-setup)
- [Page-by-Page Guide](#-page-by-page-guide)
  - [1. Dashboard](#1--dashboard)
  - [2. Setup](#2-%EF%B8%8F-setup)
  - [3. Data Sources](#3--data-sources)
  - [4. Designer](#4--designer)
  - [5. AI Hub](#5--ai-hub)
  - [6. Docs](#6--docs)
  - [7. About](#7--about)
- [Plugin System](#-plugin-system)
  - [Plugin Architecture](#plugin-architecture)
  - [Plugin YAML Schema Reference](#pluginyaml-schema-reference)
  - [Manual Plugin Creation](#manual-plugin-creation)
  - [Designer Wizard Walkthrough](#designer-wizard-walkthrough)
  - [Tool Template Reference](#tool-template-reference)
  - [Connector Integration](#connector-integration)
  - [Example: DevOps Assistant Plugin](#example-devops-assistant-plugin)
- [Deployment Guide](#-deployment-guide)
  - [Local Development](#local-development-docker-desktop-k8s)
  - [Simulation Mode](#simulation-mode)
  - [Production Mode](#production-mode)
  - [Helm Chart Reference](#helm-chart-reference)
  - [Deployment Topology](#deployment-topology)
- [Architecture Deep Dive](#-architecture-deep-dive)
  - [RAG Pipeline Data Flow](#rag-pipeline-data-flow)
  - [MCP Protocol Flow](#mcp-protocol-flow)
  - [Cosmos DB Schema Reference](#cosmos-db-container-schema)
  - [Multi-Level Knowledge Indexing](#multi-level-knowledge-indexing)
  - [Visibility & Scope Model](#visibility--scope-model)
- [API Reference](#-api-reference)
  - [Core Endpoints](#core-endpoints)
  - [Data Source Endpoints](#data-source-endpoints)
  - [Chat & AI Endpoints](#chat--ai-endpoints)
  - [Designer Endpoints](#designer-endpoints)
  - [MCP & Connector Endpoints](#mcp--connector-endpoints)
- [Authentication](#-authentication)
- [FAQ & Troubleshooting](#-faq--troubleshooting)

---

## Welcome

### Platform Overview

**ContextWeaver** is an enterprise platform that combines **Retrieval-Augmented Generation (RAG)**, **agentic AI orchestration**, and **action execution** into a unified dashboard. It lets teams ingest knowledge from dozens of sources, build AI-powered plugins, and interact with enterprise systems — all through a single interface.

| Layer | Name | Role |
|-------|------|------|
| 🧠 **Brain** | **Cerebro** | Flask dashboard with 7 tabs — manages knowledge bases, indexes, chat, plugins, and connectors |
| 🔧 **Infrastructure** | **Loom** | Cloud backbone — AKS, Cosmos DB, Azure AI Search, Azure OpenAI |
| 🪡 **Connectors** | **Weave** | MCP servers and enterprise integrations — bridges Cerebro to external systems |

### Architecture at a Glance

```mermaid
graph TB
    subgraph CW["🧶 ContextWeaver Platform"]
        direction TB

        subgraph cerebro["🧠 Cerebro — The Brain"]
            direction LR
            DASH["Dashboard"]
            SETUP["Setup"]
            DS["Data Sources"]
            DES["Designer"]
            HUB["AI Hub"]
            DOCS["Docs"]
            ABOUT["About"]
        end

        subgraph loom["🔧 Loom — Infrastructure"]
            direction LR
            AKS["AKS Cluster"]
            COSMOS["Cosmos DB"]
            SEARCH["Azure AI Search"]
            AOAI["Azure OpenAI"]
        end

        subgraph weave["🪡 Weave — Connectors"]
            direction LR
            MCP["MCP Servers"]
            JIRA["Jira"]
            SNOW["ServiceNow"]
            SP["SharePoint"]
            GH["GitHub"]
            MORE["+ 8 more"]
        end
    end

    USER(("👤 User")) --> cerebro
    cerebro --> loom
    cerebro --> weave
    loom --> COSMOS
    loom --> SEARCH
    loom --> AOAI
    weave --> EXT["🌐 Enterprise Systems"]

    style CW fill:#1a1a2e,stroke:#e94560,stroke-width:2px,color:#fff
    style cerebro fill:#16213e,stroke:#0f3460,stroke-width:2px,color:#fff
    style loom fill:#1a1a2e,stroke:#533483,stroke-width:2px,color:#fff
    style weave fill:#1a1a2e,stroke:#e94560,stroke-width:2px,color:#fff
```

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Minimum | Notes |
|------------|---------|-------|
| Python | 3.10+ | Flask backend |
| Node.js | 18+ | Frontend tooling (optional) |
| Docker Desktop | 4.x | With Kubernetes enabled for local dev |
| Helm | 3.x | For chart deployment |
| Azure CLI | 2.x | Production deployments only |

### 5-Minute Setup

**Step 1 — Clone and install**

```bash
git clone https://dev.azure.com/your-org/ContextWeaver/_git/cerebro
cd cerebro
pip install -r requirements.txt
```

**Step 2 — Start in Simulation Mode (no Azure required)**

```bash
export SIM_MODE=true
# Simulation uses local MongoDB + Ollama instead of Azure services
python app.py
```

**Step 3 — Open the Dashboard**

Navigate to [http://localhost:5090](http://localhost:5090) in your browser.

**Step 4 — Run Initial Setup**

1. Click the **Setup** tab
2. Toggle **Simulation Mode** ON (if not already enabled)
3. Configure your **Ollama** endpoint (default: `http://localhost:11434`)
4. Click **Test Connection** to verify

**Step 5 — Create Your First Knowledge Base**

1. Go to **Data Sources** → **Knowledge Bases**
2. Click **Create New Index**
3. Add a URL source (e.g., your team wiki)
4. Watch the live ingestion output
5. Head to **AI Hub** and ask a question!

> 💡 **Tip:** Simulation mode is perfect for demos, development, and testing. Switch to production mode when you're ready to connect Azure services.

---

## 📖 Page-by-Page Guide

### 1. 📊 Dashboard

**What you see:** A high-level overview of your ContextWeaver instance with key statistics, a setup status banner, and a simulation mode indicator.

#### Key Metrics

| Card | Description |
|------|-------------|
| **Sources** | Total number of ingested data sources across all indexes |
| **Indexes** | Number of knowledge base indexes created |
| **Jobs** | Currently running ingestion/processing jobs |
| **Scheduled** | Number of recurring ingestion schedules configured |

#### Features

- **Setup Banner** — Appears when initial configuration is incomplete. Click to jump directly to the Setup tab.
- **Simulation Mode Toggle** — Quick toggle between simulation (MongoDB + Ollama) and production (Azure) modes. The current mode is always visible.
- **Real-time Stats** — Cards auto-refresh to reflect current system state.

#### Tips & Best Practices

> 📌 **Check the Dashboard first** when something seems off — the stats cards give you an instant health check of your instance.

> ⚠️ **Simulation mode** is indicated with a visible badge. Make sure you know which mode you're in before making configuration changes.

---

### 2. ⚙️ Setup

**What you see:** Configuration panels for all backend services — Azure Cosmos DB, Azure OpenAI, Ollama, and Azure AI Search — with test connection buttons and a simulation mode toggle.

#### Configuration Sections

| Section | Fields | Purpose |
|---------|--------|---------|
| **Azure Cosmos DB** | Connection string, Database name | Document storage for all platform data |
| **Azure OpenAI** | Endpoint, API key, Deployment name | LLM for chat, embeddings, and generation |
| **Ollama** | Base URL (default: `http://localhost:11434`) | Local LLM alternative for simulation mode |
| **Azure AI Search** | Endpoint, API key, Index prefix | Vector search and knowledge retrieval |

#### Step-by-Step: Configure Production Mode

1. Navigate to the **Setup** tab
2. Enter your **Azure Cosmos DB** connection string and database name
3. Enter your **Azure OpenAI** endpoint and API key
4. Enter your **Azure AI Search** endpoint and API key
5. Click **Test Connection** for each service — look for ✅ green indicators
6. Toggle **Simulation Mode** OFF
7. Click **Save Configuration**

#### Step-by-Step: Configure Simulation Mode

1. Navigate to the **Setup** tab
2. Ensure **Ollama** is running locally (`ollama serve`)
3. Enter the Ollama base URL (default: `http://localhost:11434`)
4. Toggle **Simulation Mode** ON
5. Click **Test Connection** to verify Ollama connectivity
6. Click **Save Configuration**

> 💡 **Tip:** In simulation mode, Cosmos DB is replaced by local MongoDB, and Azure OpenAI is replaced by Ollama. No Azure subscription required!

> ⚠️ **Warning:** Switching from simulation to production mode does **not** migrate data. Export any important knowledge bases before switching.

---

### 3. 📁 Data Sources

**What you see:** A tabbed interface with three sub-tabs — **Knowledge Bases**, **My Docs**, and **Jobs** — for managing all data ingestion into the platform.

#### Sub-Tab: Knowledge Bases

The primary interface for creating and managing knowledge indexes. Data is organized in a three-level hierarchy:

```mermaid
graph TD
    G["📂 Group<br/><i>e.g., Engineering</i>"]
    G --> I1["📑 Index<br/><i>e.g., backend-docs</i>"]
    G --> I2["📑 Index<br/><i>e.g., api-reference</i>"]
    I1 --> S1["🔗 URL Source"]
    I1 --> S2["📄 File Upload"]
    I1 --> S3["🏗️ ADO Wiki"]
    I2 --> S4["💾 Cosmos Collection"]
    I2 --> S5["☁️ Blob Storage"]

    style G fill:#e94560,stroke:#fff,color:#fff
    style I1 fill:#0f3460,stroke:#fff,color:#fff
    style I2 fill:#0f3460,stroke:#fff,color:#fff
```

**Supported Source Types:**

| Source Type | Icon | Description |
|-------------|------|-------------|
| **URL** | 🔗 | Web pages — crawl and index content from any URL |
| **Wiki** | 📖 | Azure DevOps wikis — full wiki ingestion |
| **ADO** | 🏗️ | Azure DevOps work items, repos, and pipelines |
| **Blob** | ☁️ | Azure Blob Storage containers |
| **Cosmos** | 💾 | Cosmos DB collections — direct document ingestion |
| **File Upload** | 📄 | Local files — PDF, DOCX, TXT, MD, and more |

**Step-by-Step: Create a Knowledge Base**

1. Click **Create New Index**
2. Enter an **index name** (lowercase, hyphenated, e.g., `team-runbooks`)
3. Select a **group** (e.g., `Engineering`, `Product`) or create a new one
4. Set **visibility**: `org` (everyone), `group` (team only), or `private` (just you)
5. Click **Create**

**Step-by-Step: Add Sources to an Index**

1. Select an index from the hierarchy tree (Group → Index)
2. Click **Add Source**
3. Choose the source type (URL, Wiki, ADO, Blob, Cosmos, or File Upload)
4. Fill in source-specific configuration:
   - **URL**: Enter the target URL; optionally set crawl depth
   - **Wiki**: Select ADO organization, project, and wiki
   - **File Upload**: Drag and drop or click to browse
5. Click **Start Ingestion**
6. Watch the **live ingestion output** panel for real-time progress

> 💡 **Tip:** You can add multiple sources to a single index. This is great for combining related documentation — e.g., an API reference URL + a design doc upload in one `api-docs` index.

#### Sub-Tab: My Docs

A personal workspace for managing your own documents separately from shared knowledge bases.

| Feature | Description |
|---------|-------------|
| **Personal Uploads** | Upload documents that only you can search |
| **Link Indexing** | Index web pages to your personal knowledge |
| **Shared Docs** | Documents others have shared with you |

**Step-by-Step: Upload a Personal Document**

1. Go to **Data Sources** → **My Docs**
2. Click **Upload Document**
3. Drag & drop files or click to browse
4. Documents are automatically indexed and available in AI Hub

#### Sub-Tab: Jobs

Monitor and manage all ingestion activity — both active jobs and historical records.

| Column | Description |
|--------|-------------|
| **Job ID** | Unique identifier for the ingestion run |
| **Index** | Target knowledge base index |
| **Source** | The data source being ingested |
| **Status** | Running, Completed, Failed, or Scheduled |
| **Progress** | Percentage complete with document count |
| **Started / Completed** | Timestamps |

**Features:**
- **Active Schedules** — View and manage recurring ingestion jobs (e.g., re-index wiki every 24 hours)
- **Job History** — Full history of all past ingestion runs with status and error details
- **Cancel / Retry** — Stop running jobs or retry failed ones

> 💡 **Tip:** Set up scheduled ingestion for rapidly-changing sources like wikis. This keeps your knowledge base fresh without manual effort.

---

### 4. 🎨 Designer

**What you see:** A three-sub-tab interface for building AI plugins — the **Wizard** for guided creation, **Connectors** marketplace for enterprise integrations, and **My Plugins** for managing generated outputs.

#### Sub-Tab: Wizard

A guided 5-step workflow that generates a complete, downloadable MCP plugin ZIP.

```mermaid
graph LR
    S1["1️⃣ Name &<br/>Metadata"] --> S2["2️⃣ Data<br/>Sources"]
    S2 --> S3["3️⃣ Intent &<br/>Behavior"]
    S3 --> S4["4️⃣ Tools &<br/>Actions"]
    S4 --> S5["5️⃣ Review &<br/>Generate"]

    style S1 fill:#e94560,stroke:#fff,color:#fff
    style S2 fill:#533483,stroke:#fff,color:#fff
    style S3 fill:#0f3460,stroke:#fff,color:#fff
    style S4 fill:#16213e,stroke:#fff,color:#fff
    style S5 fill:#1a1a2e,stroke:#fff,color:#fff
```

| Step | Name | What You Configure |
|------|------|--------------------|
| **1** | **Name & Metadata** | Plugin name, display name, description, author, version |
| **2** | **Data Sources** | Select which knowledge base indexes the plugin can access |
| **3** | **Intent & Behavior** | Define what the plugin does — its purpose, persona, and system prompts |
| **4** | **Tools & Actions** | Add tool templates (communication, DevOps, data, utility) and configure parameters |
| **5** | **Review & Generate** | Preview the full plugin.yaml, test with embedded Agent Chat, download ZIP |

**Step-by-Step: Create a Plugin with the Wizard**

1. Go to **Designer** → **Wizard**
2. **Step 1 — Name:** Enter `devops-helper` as the plugin name, add a description like "Assists with Azure DevOps tasks"
3. **Step 2 — Data Sources:** Check the indexes your plugin should search (e.g., `engineering-runbooks`, `api-docs`)
4. **Step 3 — Intent:** Write the plugin's purpose: "Help engineers create work items, check pipeline status, and search documentation"
5. **Step 4 — Tools:** Add tool templates:
   - Click **+ Add Tool** → select `ado-workitem` (create/update work items)
   - Click **+ Add Tool** → select `ado-pipeline` (trigger/check pipelines)
6. **Step 5 — Review:**
   - Review the generated `plugin.yaml`
   - Test the plugin using the **embedded Agent Chat** panel
   - Click **Download ZIP** to get the complete plugin package

> 💡 **Tip:** Use the embedded Agent Chat in Step 5 to test your plugin before downloading. This lets you verify tool calling, knowledge retrieval, and response quality.

#### Sub-Tab: Connectors

A marketplace of **12 pre-built enterprise connector templates** that provide ready-to-use tool definitions for popular services.

| Connector | Type | Key Capabilities |
|-----------|------|-----------------|
| 🎫 **Jira** | Project Management | Create/update issues, search, transitions |
| 🔧 **ServiceNow** | ITSM | Incidents, change requests, knowledge articles |
| 📂 **SharePoint** | Document Management | Search sites, list documents, read content |
| 📝 **Confluence** | Knowledge Management | Search spaces, read/create pages |
| 💬 **Teams** | Communication | Send messages, create channels, notifications |
| 📧 **Outlook** | Email | Send/read emails, manage calendar events |
| 💬 **Slack** | Communication | Post messages, manage channels |
| 💰 **Salesforce** | CRM | Query records, create/update objects |
| 🐙 **GitHub** | Source Control | Repos, issues, PRs, actions |
| 🏗️ **Azure DevOps** | DevOps | Work items, pipelines, repos, boards |
| 🐘 **PostgreSQL** | Database | Execute queries, schema introspection |
| 🔌 **REST API** | Generic | Configurable HTTP endpoints |

**Features:**
- **CRUD Operations** — Create, read, update, and delete connector configurations
- **Scope-Aware Visibility** — Connectors respect `org`, `group`, and `private` scopes
- **Config Schemas** — Each connector type has a validated configuration schema
- **Tool Definitions** — Connectors expose tools that plugins can use

**Step-by-Step: Add a Connector**

1. Go to **Designer** → **Connectors**
2. Browse the marketplace or filter by category
3. Click a connector card (e.g., **Jira**)
4. Fill in the connection configuration:
   - Base URL, API token, project key, etc.
5. Set the **visibility scope** (`org`, `group`, or `private`)
6. Click **Save Connector**
7. The connector's tools are now available in the Designer Wizard (Step 4)

#### Sub-Tab: My Plugins

A list view of all plugins you've generated through the Designer Wizard.

| Feature | Description |
|---------|-------------|
| **Plugin List** | All generated plugins with name, description, and creation date |
| **Download ZIP** | Re-download any previously generated plugin package |
| **View Details** | Inspect the plugin.yaml and file structure |
| **Delete** | Remove generated plugins |

---

### 5. 🤖 AI Hub

**What you see:** A three-column layout — MCP Servers + Indexes on the left, a central chat area with mode toggle, and chat history on the right.

```mermaid
graph LR
    subgraph LEFT["Left Panel"]
        direction TB
        MCP["🖥️ MCP Servers<br/>Register & Manage"]
        IDX["📑 Indexes<br/>All Knowledge Bases"]
    end

    subgraph CENTER["Center Panel"]
        direction TB
        MODE["🔀 Agent / RAG Toggle"]
        CHAT["💬 Chat Area"]
        INPUT["⌨️ Message Input"]
    end

    subgraph RIGHT["Right Panel"]
        direction TB
        HIST["📜 Chat History<br/>Date-grouped sessions"]
        BADGES["🏷️ Mode Badges"]
    end

    LEFT --- CENTER --- RIGHT

    style LEFT fill:#16213e,stroke:#0f3460,color:#fff
    style CENTER fill:#1a1a2e,stroke:#e94560,color:#fff
    style RIGHT fill:#16213e,stroke:#0f3460,color:#fff
```

#### Left Panel: MCP Servers & Indexes

**MCP Servers:**
- **Register** new MCP server endpoints
- **Manage** existing servers (enable/disable, edit configuration)
- **Health status** indicators for each server

**Indexes:**
- Browse **all knowledge base indexes** available to you
- Filter by group, visibility, or name
- See document counts and last-updated timestamps

#### Center Panel: Chat

The core interaction area with two distinct modes:

| Mode | Icon | Behavior |
|------|------|----------|
| **🤖 Agent Mode** | Robot icon | Multi-server MCP orchestration with tool calling. The AI can search knowledge, call connector tools, and take actions across enterprise systems. |
| **🔍 RAG Mode** | Search icon | Direct knowledge search against selected indexes. Simpler, faster — no tool calling, just retrieval + generation. |

**Step-by-Step: Agent Mode Chat**

1. Toggle to **Agent Mode** (robot icon)
2. Select one or more **MCP Servers** from the left panel
3. Optionally select specific **Indexes** to scope the knowledge search
4. Type your question or request (e.g., "Create a Jira ticket for the login bug")
5. The agent will:
   - Determine which tools to call
   - Execute tool calls across MCP servers
   - Synthesize results into a response
6. View tool call details in expandable sections within the chat

**Step-by-Step: RAG Mode Chat**

1. Toggle to **RAG Mode** (search icon)
2. Select one or more **Indexes** from the left panel
3. Type your question (e.g., "How do I deploy to production?")
4. The system performs vector search across selected indexes
5. Retrieved context is used to generate an accurate, cited answer

#### Right Panel: Chat History

- **Date-grouped sessions** — Conversations organized by Today, Yesterday, This Week, etc.
- **Mode badges** — Each session shows whether it was Agent or RAG mode
- **Click to reload** — Click any past session to reload the full conversation
- **Session continuity** — Pick up where you left off

> 💡 **Tip:** Use **RAG mode** for quick knowledge lookups and **Agent mode** when you need the AI to take actions (create tickets, send messages, run queries).

> 💡 **Tip:** You can select multiple MCP servers in Agent mode for cross-system orchestration — e.g., search Confluence, create a Jira ticket, and notify Teams in a single conversation.

---

### 6. 📚 Docs

**What you see:** This documentation page! Rendered from Markdown using **marked.js** with full **Mermaid diagram** support.

The Docs tab renders the `CEREBRO.md` file, providing:
- Formatted headings, tables, and code blocks
- Interactive Mermaid diagrams (architecture, flows, sequences)
- Clickable table of contents
- Syntax-highlighted code examples

---

### 7. ℹ️ About

**What you see:** Platform information including version, architecture overview, technology stack, and credits.

| Section | Content |
|---------|---------|
| **Platform** | ContextWeaver version, build info |
| **Architecture** | Three-layer overview (Cerebro, Loom, Weave) |
| **Tech Stack** | Python/Flask, Azure services, Kubernetes, MCP protocol |
| **Auth** | Keycloak OIDC SSO, Azure AD, manual fallback |

---

## 🔌 Plugin System

### Plugin Architecture

Plugins are the core extensibility mechanism of ContextWeaver. Each plugin is a self-contained package that defines **what knowledge to access**, **what tools to expose**, and **how to interact** with users and enterprise systems.

```mermaid
graph TB
    subgraph Plugin["📦 Plugin Package"]
        direction TB
        YAML["plugin.yaml<br/><i>Configuration & metadata</i>"]
        TOOLS["tools.py<br/><i>Tool functions</i>"]
        RES["resources.py<br/><i>Knowledge summaries</i>"]
        PROMPTS["prompts.py<br/><i>Workflow prompts</i>"]
        SAMPLES["samples/<br/><i>Sample data for indexes</i>"]
    end

    subgraph Runtime["⚙️ ContextWeaver Runtime"]
        direction TB
        REG["Plugin Registry"]
        MCP_S["MCP Server"]
        IDX["Index Manager"]
        TOOL_E["Tool Executor"]
    end

    YAML --> REG
    TOOLS --> TOOL_E
    RES --> MCP_S
    PROMPTS --> MCP_S
    SAMPLES --> IDX

    REG --> MCP_S
    MCP_S --> TOOL_E
    MCP_S --> IDX

    USER(("👤 User")) --> MCP_S

    style Plugin fill:#16213e,stroke:#e94560,stroke-width:2px,color:#fff
    style Runtime fill:#1a1a2e,stroke:#533483,stroke-width:2px,color:#fff
```

#### Plugin ZIP Structure

```
plugin-name/
├── plugin.yaml          # Configuration, metadata, and schema
├── tools.py             # Tool functions with @plugin_tool decorator
├── resources.py         # Knowledge resource summaries
├── prompts.py           # Workflow and system prompts
└── samples/             # Sample data files for index seeding
    └── sample-data.md
```

### plugin.yaml Schema Reference

The `plugin.yaml` file is the heart of every plugin. Here is the complete schema:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | ✅ | Unique plugin identifier (lowercase, hyphenated) |
| `version` | `string` | ✅ | Semantic version (e.g., `1.0.0`) |
| `display_name` | `string` | ✅ | Human-readable name shown in UI |
| `description` | `string` | ✅ | What the plugin does (1-2 sentences) |
| `author` | `string` | ✅ | Author email or identifier |
| `index_groups` | `list` | ❌ | Knowledge base indexes the plugin uses |
| `index_groups[].name` | `string` | ✅ | Index name (must exist or will be created) |
| `index_groups[].description` | `string` | ❌ | What this index contains |
| `index_groups[].group` | `string` | ❌ | Organizational group (e.g., `Engineering`) |
| `index_groups[].visibility` | `string` | ❌ | Access scope: `org`, `group`, or `private` |
| `modules` | `object` | ❌ | Python module file mappings |
| `modules.tools` | `string` | ❌ | Path to tools module (e.g., `tools.py`) |
| `modules.resources` | `string` | ❌ | Path to resources module (e.g., `resources.py`) |
| `modules.prompts` | `string` | ❌ | Path to prompts module (e.g., `prompts.py`) |
| `samples` | `list` | ❌ | Sample data files for index seeding |
| `samples[].path` | `string` | ✅ | Relative path to sample file |
| `samples[].target_index` | `string` | ✅ | Which index to seed with this sample |
| `samples[].content_type` | `string` | ❌ | File type: `markdown`, `text`, `json`, etc. |
| `dependencies` | `object` | ❌ | External dependency declarations |
| `dependencies.python` | `list` | ❌ | Python package requirements |
| `dependencies.plugins` | `list` | ❌ | Other ContextWeaver plugins required |
| `features` | `object` | ❌ | Feature flags for the plugin |
| `features.agent_mode` | `bool` | ❌ | Enable agentic tool calling (default: `true`) |
| `features.streaming` | `bool` | ❌ | Enable streaming responses (default: `true`) |
| `features.acl` | `bool` | ❌ | Enable access control (default: `true`) |

### Manual Plugin Creation

You can create plugins manually without the Designer Wizard. Follow these steps:

**Step 1 — Create the directory structure**

```bash
mkdir -p my-plugin/samples
cd my-plugin
```

**Step 2 — Write `plugin.yaml`**

```yaml
name: my-plugin
version: 1.0.0
display_name: My Custom Plugin
description: A custom plugin that searches documentation and answers questions
author: developer@company.com

index_groups:
  - name: my-plugin-docs
    description: Internal documentation for my team
    group: Engineering
    visibility: group

modules:
  tools: tools.py
  resources: resources.py
  prompts: prompts.py

samples:
  - path: samples/getting-started.md
    target_index: my-plugin-docs
    content_type: markdown

dependencies:
  python:
    - requests>=2.28.0
  plugins: []

features:
  agent_mode: true
  streaming: true
  acl: true
```

**Step 3 — Write `tools.py`**

```python
from contextweaver.sdk import plugin_tool, ToolContext


@plugin_tool(
    name="search_docs",
    description="Search internal documentation for answers to questions"
)
def search_docs(ctx: ToolContext, query: str, max_results: int = 5) -> dict:
    """Search the knowledge base and return relevant documentation."""
    results = ctx.search_index("my-plugin-docs", query, top_k=max_results)
    return {
        "results": [
            {"title": r.title, "content": r.content, "score": r.score}
            for r in results
        ]
    }


@plugin_tool(
    name="summarize_topic",
    description="Generate a summary of a specific topic from documentation"
)
def summarize_topic(ctx: ToolContext, topic: str) -> dict:
    """Search for a topic and generate a concise summary."""
    results = ctx.search_index("my-plugin-docs", topic, top_k=3)
    context = "\n\n".join([r.content for r in results])
    summary = ctx.llm.generate(
        prompt=f"Summarize the following documentation about '{topic}':\n\n{context}"
    )
    return {"topic": topic, "summary": summary}
```

**Step 4 — Write `resources.py`**

```python
from contextweaver.sdk import plugin_resource


@plugin_resource(
    name="docs_overview",
    description="Overview of available documentation topics"
)
def docs_overview() -> str:
    return """
    Available documentation covers:
    - Getting Started Guide
    - API Reference
    - Deployment Procedures
    - Troubleshooting Runbooks
    """
```

**Step 5 — Write `prompts.py`**

```python
from contextweaver.sdk import plugin_prompt


@plugin_prompt(
    name="doc_assistant",
    description="System prompt for the documentation assistant"
)
def doc_assistant() -> str:
    return """You are a helpful documentation assistant. You search internal
    documentation to answer questions accurately. Always cite your sources
    and indicate when information might be outdated. If you cannot find
    relevant documentation, say so clearly."""
```

**Step 6 — Add sample data**

Create `samples/getting-started.md` with representative content that will seed the index.

**Step 7 — Package and upload**

```bash
cd ..
zip -r my-plugin.zip my-plugin/
# Upload via Designer → My Plugins, or deploy directly to the MCP server
```

### Designer Wizard Walkthrough

The Designer Wizard automates plugin creation through 5 guided steps. Here's a detailed walkthrough:

#### Step 1: Name & Metadata

| Field | Example | Notes |
|-------|---------|-------|
| Plugin Name | `incident-responder` | Lowercase, hyphenated. Becomes the package name. |
| Display Name | `Incident Responder` | Human-readable. Shown in UI. |
| Description | `Handles incident triage and response workflows` | 1-2 sentences. |
| Author | `sre-team@company.com` | Email or team identifier. |
| Version | `1.0.0` | Semantic versioning. |

#### Step 2: Data Sources

Select which knowledge base indexes the plugin should access:

- Browse all available indexes grouped by organization group
- Check/uncheck indexes to include
- Each selected index becomes an entry in `index_groups`
- The plugin will have search access to all selected indexes

#### Step 3: Intent & Behavior

Define the plugin's personality and purpose:

- **Intent Statement** — What the plugin does (becomes the system prompt foundation)
- **Persona** — How the plugin should communicate (professional, casual, technical)
- **Boundaries** — What the plugin should NOT do (safety guardrails)

#### Step 4: Tools & Actions

Add tool capabilities from built-in templates or connector tools:

1. Click **+ Add Tool** to open the tool picker
2. Browse tool templates by category (Communication, DevOps, Data, Utility)
3. Select a template and configure its parameters
4. Repeat for each tool the plugin needs
5. Connector tools from configured connectors also appear here

#### Step 5: Review & Generate

- **YAML Preview** — Full `plugin.yaml` rendered with syntax highlighting
- **Agent Chat** — Embedded chat panel to test the plugin live
- **Download ZIP** — Generate and download the complete plugin package
- **Save Draft** — Save to `cerebro-designer-drafts` for later editing

### Tool Template Reference

Built-in tool templates available in the Designer Wizard (Step 4):

#### 📨 Communication Tools

| Template | Name | Description |
|----------|------|-------------|
| Teams Notify | `teams-notify` | Send notifications to Microsoft Teams channels or users |
| Email Send | `email-send` | Send formatted emails via Outlook/SMTP |

#### 🏗️ DevOps Tools

| Template | Name | Description |
|----------|------|-------------|
| ADO Work Item | `ado-workitem` | Create, update, and query Azure DevOps work items |
| ADO Pipeline | `ado-pipeline` | Trigger pipelines, check run status, view logs |

#### 💾 Data Tools

| Template | Name | Description |
|----------|------|-------------|
| SharePoint Query | `sharepoint-query` | Search and retrieve documents from SharePoint sites |
| Cosmos Query | `cosmos-query` | Execute queries against Cosmos DB containers |

#### 🔧 Utility Tools

| Template | Name | Description |
|----------|------|-------------|
| HTTP Request | `http-request` | Make configurable HTTP requests to any endpoint |
| File Operations | `file-ops` | Read, write, and transform files in the plugin context |
| JSON Transform | `json-transform` | Parse, filter, and reshape JSON data structures |

### Connector Integration

Connectors bridge ContextWeaver with external enterprise systems. When you configure a connector in **Designer → Connectors**, its tools become available to plugins.

```mermaid
graph LR
    subgraph Designer["🎨 Designer"]
        CON["Connector Config<br/>(e.g., Jira)"]
        WIZ["Plugin Wizard<br/>Step 4: Tools"]
    end

    subgraph Runtime["⚙️ Runtime"]
        MCP["MCP Server"]
        TOOL["Tool Executor"]
    end

    subgraph External["🌐 External"]
        JIRA["Jira Cloud"]
    end

    CON -->|"exposes tools"| WIZ
    WIZ -->|"includes in plugin"| MCP
    MCP -->|"calls via"| TOOL
    TOOL -->|"HTTP API"| JIRA

    style Designer fill:#16213e,stroke:#e94560,color:#fff
    style Runtime fill:#1a1a2e,stroke:#533483,color:#fff
    style External fill:#0f3460,stroke:#fff,color:#fff
```

**How it works:**

1. **Configure** a connector in Designer → Connectors (e.g., Jira with base URL + API token)
2. The connector **exposes tool definitions** (e.g., `jira-create-issue`, `jira-search`, `jira-transition`)
3. In the **Plugin Wizard** (Step 4), these tools appear alongside built-in templates
4. **Include** connector tools in your plugin
5. At runtime, the plugin's MCP server **calls the connector** which **calls the external API**

**Connector Visibility:**
- `org` — Available to all users in the organization
- `group` — Available to users in the same group
- `private` — Available only to the creator

### Example: DevOps Assistant Plugin

Here's a complete, real-world example of a plugin that helps engineers with Azure DevOps tasks.

#### `plugin.yaml`

```yaml
name: devops-assistant
version: 1.0.0
display_name: DevOps Assistant
description: >
  Helps engineers create work items, check pipeline status,
  search runbooks, and manage deployments through natural language.
author: platform-team@company.com

index_groups:
  - name: engineering-runbooks
    description: Deployment runbooks, incident playbooks, and SOP documents
    group: Engineering
    visibility: org
  - name: api-documentation
    description: API reference docs and architecture decision records
    group: Engineering
    visibility: org

modules:
  tools: tools.py
  resources: resources.py
  prompts: prompts.py

samples:
  - path: samples/deployment-runbook.md
    target_index: engineering-runbooks
    content_type: markdown
  - path: samples/api-overview.md
    target_index: api-documentation
    content_type: markdown

dependencies:
  python:
    - requests>=2.28.0
    - azure-devops>=7.0.0
  plugins: []

features:
  agent_mode: true
  streaming: true
  acl: true
```

#### `tools.py`

```python
from contextweaver.sdk import plugin_tool, ToolContext


@plugin_tool(
    name="search_runbooks",
    description="Search engineering runbooks and deployment documentation"
)
def search_runbooks(ctx: ToolContext, query: str, max_results: int = 5) -> dict:
    """Search runbooks for procedures, troubleshooting steps, and guides."""
    results = ctx.search_index("engineering-runbooks", query, top_k=max_results)
    return {
        "results": [
            {
                "title": r.title,
                "content": r.content[:500],
                "score": r.score,
                "source": r.metadata.get("source_url", "N/A")
            }
            for r in results
        ]
    }


@plugin_tool(
    name="create_work_item",
    description="Create an Azure DevOps work item (bug, task, user story)"
)
def create_work_item(
    ctx: ToolContext,
    title: str,
    work_item_type: str = "Task",
    description: str = "",
    assigned_to: str = "",
    priority: int = 2
) -> dict:
    """Create a new work item in the configured ADO project."""
    ado_client = ctx.get_connector("azure_devops")
    result = ado_client.create_work_item(
        type=work_item_type,
        title=title,
        description=description,
        assigned_to=assigned_to,
        priority=priority
    )
    return {
        "id": result.id,
        "url": result.url,
        "status": "created",
        "type": work_item_type
    }


@plugin_tool(
    name="check_pipeline",
    description="Check the status of an Azure DevOps pipeline run"
)
def check_pipeline(
    ctx: ToolContext,
    pipeline_name: str,
    run_id: str = "latest"
) -> dict:
    """Get the status and details of a pipeline run."""
    ado_client = ctx.get_connector("azure_devops")
    run = ado_client.get_pipeline_run(pipeline_name, run_id)
    return {
        "pipeline": pipeline_name,
        "run_id": run.id,
        "status": run.status,
        "result": run.result,
        "started": str(run.started_on),
        "finished": str(run.finished_on) if run.finished_on else "In progress",
        "stages": [
            {"name": s.name, "status": s.status}
            for s in run.stages
        ]
    }


@plugin_tool(
    name="trigger_pipeline",
    description="Trigger an Azure DevOps pipeline run"
)
def trigger_pipeline(
    ctx: ToolContext,
    pipeline_name: str,
    branch: str = "main",
    parameters: dict = None
) -> dict:
    """Trigger a new pipeline run with optional parameters."""
    ado_client = ctx.get_connector("azure_devops")
    run = ado_client.trigger_pipeline(
        pipeline_name=pipeline_name,
        branch=branch,
        parameters=parameters or {}
    )
    return {
        "pipeline": pipeline_name,
        "run_id": run.id,
        "status": "queued",
        "branch": branch,
        "url": run.url
    }
```

#### `resources.py`

```python
from contextweaver.sdk import plugin_resource


@plugin_resource(
    name="devops_capabilities",
    description="Summary of DevOps Assistant capabilities"
)
def devops_capabilities() -> str:
    return """
    The DevOps Assistant can help you with:

    📖 Knowledge Search:
    - Search deployment runbooks and SOPs
    - Find API documentation and architecture decisions
    - Look up troubleshooting procedures

    🏗️ Azure DevOps Actions:
    - Create work items (bugs, tasks, user stories)
    - Check pipeline run status and results
    - Trigger pipeline runs with custom parameters

    💡 Examples:
    - "Find the runbook for deploying to production"
    - "Create a bug for the login page timeout issue"
    - "What's the status of the release pipeline?"
    - "Trigger the staging deployment pipeline on main"
    """
```

#### `prompts.py`

```python
from contextweaver.sdk import plugin_prompt


@plugin_prompt(
    name="devops_system",
    description="System prompt for the DevOps Assistant"
)
def devops_system() -> str:
    return """You are a DevOps Assistant for the engineering team. Your role is
    to help engineers with:

    1. Finding relevant documentation, runbooks, and procedures
    2. Creating and managing Azure DevOps work items
    3. Monitoring and triggering CI/CD pipelines

    Guidelines:
    - Always search runbooks before answering procedural questions
    - When creating work items, confirm the details with the user first
    - For pipeline operations, clearly state what action you're about to take
    - If you're unsure about something, search the documentation first
    - Always provide links to relevant work items and pipeline runs

    Safety:
    - Never trigger production pipelines without explicit user confirmation
    - Always verify the branch name before triggering a pipeline
    - Escalate if an action seems risky or outside your scope"""
```

---

## 🚢 Deployment Guide

### Local Development (Docker Desktop K8s)

For local development, ContextWeaver runs on Docker Desktop's built-in Kubernetes cluster.

**Prerequisites:**
- Docker Desktop with Kubernetes enabled
- Helm 3.x installed
- `kubectl` configured for Docker Desktop context

**Step-by-Step:**

```bash
# 1. Ensure Docker Desktop K8s is running
kubectl config use-context docker-desktop
kubectl cluster-info

# 2. Clone the repository
git clone https://dev.azure.com/your-org/ContextWeaver/_git/cerebro
cd cerebro

# 3. Build the Docker image locally
docker build -t cerebro-mcp:local .

# 4. Install with Helm (simulation mode)
helm install cerebro ./helm/cerebro-mcp \
  --set image.repository=cerebro-mcp \
  --set image.tag=local \
  --set image.pullPolicy=Never \
  --set env.SIM_MODE=true \
  --set env.OLLAMA_BASE_URL=http://host.docker.internal:11434

# 5. Verify deployment
kubectl get pods -l app=cerebro-mcp
kubectl port-forward svc/cerebro-mcp 5090:5090

# 6. Open http://localhost:5090
```

### Simulation Mode

Simulation mode replaces all Azure dependencies with local alternatives:

| Production Service | Simulation Replacement | Notes |
|-------------------|----------------------|-------|
| Azure Cosmos DB | MongoDB (local) | Same API via MongoDB compatibility |
| Azure OpenAI | Ollama | Local LLM inference |
| Azure AI Search | In-memory vector search | Simplified but functional |

**When to use Simulation Mode:**
- 🧑‍💻 **Local development** — No Azure subscription needed
- 🎮 **Demos & presentations** — Self-contained, portable setup
- 🧪 **Testing** — Fast iteration without cloud latency
- 📚 **Training** — Onboard new team members with zero cloud setup

**Configuration:**

```bash
# Environment variable
export SIM_MODE=true

# Or via Helm values
helm install cerebro ./helm/cerebro-mcp --set env.SIM_MODE=true

# Or toggle in the UI
# Setup tab → Simulation Mode → ON
```

> ⚠️ **Important:** Simulation mode data is stored locally in MongoDB. It does not sync with production Azure services.

### Production Mode

Production mode connects to Azure services for enterprise-grade performance, scalability, and security.

**Required Azure Services:**

| Service | Purpose | SKU Recommendation |
|---------|---------|-------------------|
| **Azure Cosmos DB** | Document storage | Standard (autoscale) |
| **Azure OpenAI** | LLM inference & embeddings | Standard S0 |
| **Azure AI Search** | Vector search & indexing | Standard S1+ |
| **AKS** | Container orchestration | Standard_D4s_v3 nodes |

**Step-by-Step: Deploy to AKS**

```bash
# 1. Login to Azure
az login
az aks get-credentials --resource-group myRG --name myAKS

# 2. Create ACR and push image
az acr build --registry myACR --image cerebro-mcp:v1.0.0 .

# 3. Install with Helm (production values)
helm install cerebro ./helm/cerebro-mcp \
  --set image.repository=myACR.azurecr.io/cerebro-mcp \
  --set image.tag=v1.0.0 \
  --set env.SIM_MODE=false \
  --set env.COSMOS_CONNECTION_STRING="AccountEndpoint=..." \
  --set env.AZURE_OPENAI_ENDPOINT="https://..." \
  --set env.AZURE_OPENAI_API_KEY="..." \
  --set env.AZURE_SEARCH_ENDPOINT="https://..." \
  --set env.AZURE_SEARCH_API_KEY="..."

# 4. Verify
kubectl get pods -l app=cerebro-mcp
kubectl logs -l app=cerebro-mcp --tail=50
```

### Helm Chart Reference

The `cerebro-mcp` Helm chart manages the Kubernetes deployment.

**Chart Info:**

| Field | Value |
|-------|-------|
| Chart Name | `cerebro-mcp` |
| Chart Version | `0.1.0` |
| App Version | `1.0.0` |

**Values Reference:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `replicaCount` | `1` | Number of pod replicas |
| `image.repository` | `cerebro-mcp` | Container image repository |
| `image.tag` | `latest` | Container image tag |
| `image.pullPolicy` | `IfNotPresent` | Image pull policy (`Always`, `IfNotPresent`, `Never`) |
| `service.type` | `ClusterIP` | Kubernetes service type |
| `service.port` | `5090` | Primary HTTP port (Flask app) |
| `service.mcpPort` | `5091` | MCP protocol port |
| `env.MONGO_URI` | `""` | MongoDB/Cosmos DB connection string |
| `env.OLLAMA_BASE_URL` | `""` | Ollama endpoint for simulation mode |
| `env.SIM_MODE` | `false` | Enable simulation mode |
| `probes.liveness.path` | `/health` | Liveness probe endpoint |
| `probes.readiness.path` | `/ready` | Readiness probe endpoint |
| `resources.requests.cpu` | `250m` | CPU request |
| `resources.requests.memory` | `512Mi` | Memory request |
| `resources.limits.cpu` | `1000m` | CPU limit |
| `resources.limits.memory` | `2Gi` | Memory limit |
| `autoscaling.enabled` | `false` | Enable HPA |
| `autoscaling.minReplicas` | `1` | Minimum replicas (HPA) |
| `autoscaling.maxReplicas` | `5` | Maximum replicas (HPA) |
| `autoscaling.targetCPU` | `80` | Target CPU utilization (HPA) |

### Deployment Topology

```mermaid
graph TB
    subgraph Local["🖥️ Local Development"]
        DD["Docker Desktop K8s"]
        DD --> LP["cerebro-mcp Pod"]
        LP --> MONGO["MongoDB<br/>(container)"]
        LP --> OLL["Ollama<br/>(host)"]
    end

    subgraph AKS_Cluster["☁️ AKS Production"]
        ING["Ingress Controller<br/>(NGINX)"]
        ING --> SVC["cerebro-mcp Service<br/>:5090 / :5091"]
        SVC --> POD1["Pod 1"]
        SVC --> POD2["Pod 2"]
        SVC --> PODN["Pod N"]
    end

    subgraph Azure["🔷 Azure Services"]
        COSMOS_P["Cosmos DB"]
        AOAI_P["Azure OpenAI"]
        AISRCH["Azure AI Search"]
        KV["Key Vault"]
        ACR["Container Registry"]
    end

    subgraph Auth["🔐 Authentication"]
        KC["Keycloak"]
        AAD["Azure AD"]
    end

    POD1 --> COSMOS_P
    POD1 --> AOAI_P
    POD1 --> AISRCH
    POD2 --> COSMOS_P
    POD2 --> AOAI_P
    POD2 --> AISRCH
    ACR --> AKS_Cluster
    ING --> Auth

    USERS(("👥 Users")) --> ING
    DEV(("🧑‍💻 Dev")) --> DD

    style Local fill:#16213e,stroke:#0f3460,color:#fff
    style AKS_Cluster fill:#1a1a2e,stroke:#e94560,stroke-width:2px,color:#fff
    style Azure fill:#0f3460,stroke:#533483,color:#fff
    style Auth fill:#533483,stroke:#e94560,color:#fff
```

---

## 🏗️ Architecture Deep Dive

### RAG Pipeline Data Flow

When a user asks a question in RAG mode, here's the complete data flow:

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant UI as 🖥️ AI Hub
    participant API as ⚙️ Flask API
    participant EMB as 🔤 Embeddings<br/>(Azure OpenAI)
    participant SRCH as 🔍 Azure AI Search
    participant LLM as 🧠 LLM<br/>(Azure OpenAI)
    participant DB as 💾 Cosmos DB

    U->>UI: Types question
    UI->>API: POST /api/chat {query, indexes, mode: "rag"}
    API->>EMB: Generate query embedding
    EMB-->>API: Vector [1536 dims]
    API->>SRCH: Vector search across selected indexes
    SRCH-->>API: Top-K relevant chunks
    API->>API: Build prompt with retrieved context
    API->>LLM: Generate answer (context + query)
    LLM-->>API: Streamed response
    API->>DB: Save chat session
    API-->>UI: Stream response tokens
    UI-->>U: Display answer with citations
```

**Pipeline Steps Explained:**

| Step | Component | Description |
|------|-----------|-------------|
| 1 | **Query** | User enters a natural language question |
| 2 | **Embedding** | Query is converted to a vector using Azure OpenAI embeddings |
| 3 | **Search** | Vector similarity search across selected knowledge base indexes |
| 4 | **Retrieval** | Top-K most relevant document chunks are retrieved |
| 5 | **Augmentation** | Retrieved chunks are injected into the LLM prompt as context |
| 6 | **Generation** | LLM generates an answer grounded in the retrieved context |
| 7 | **Persistence** | Chat session is saved to Cosmos DB for history |
| 8 | **Streaming** | Response tokens are streamed back to the UI in real-time |

### MCP Protocol Flow

In Agent mode, ContextWeaver uses the **Model Context Protocol (MCP)** for multi-server tool orchestration:

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant UI as 🖥️ AI Hub
    participant API as ⚙️ Orchestrator
    participant LLM as 🧠 LLM
    participant MCP1 as 🔌 MCP Server 1<br/>(DevOps)
    participant MCP2 as 🔌 MCP Server 2<br/>(Knowledge)
    participant EXT as 🌐 External<br/>System

    U->>UI: "Create a bug for the login timeout and find the runbook"
    UI->>API: POST /api/chat {query, servers, mode: "agent"}
    API->>LLM: Analyze intent + available tools

    LLM-->>API: Tool calls: [search_runbooks, create_work_item]

    par Parallel Tool Execution
        API->>MCP2: search_runbooks("login timeout")
        MCP2-->>API: Runbook results
    and
        API->>MCP1: create_work_item("Login timeout bug")
        MCP1->>EXT: ADO REST API call
        EXT-->>MCP1: Work item created
        MCP1-->>API: Work item details
    end

    API->>LLM: Synthesize results
    LLM-->>API: Final response
    API-->>UI: Stream response with tool results
    UI-->>U: "Created bug #1234. Here's the relevant runbook..."
```

**Key MCP Concepts:**

| Concept | Description |
|---------|-------------|
| **MCP Server** | A registered endpoint that exposes tools, resources, and prompts |
| **Tool** | A callable function (e.g., `create_work_item`, `search_docs`) |
| **Resource** | A knowledge summary that helps the LLM understand what's available |
| **Prompt** | A pre-defined workflow template for common tasks |
| **Orchestrator** | Cerebro's API layer that routes tool calls to the correct MCP server |
| **Parallel Execution** | Multiple tool calls can execute simultaneously for performance |

### Cosmos DB Container Schema

ContextWeaver uses 8 Cosmos DB containers to store all platform data:

| Container | Partition Key | Purpose | Key Fields |
|-----------|--------------|---------|------------|
| `cerebro-sources` | `/index_name` | Ingested data sources | `id`, `index_name`, `source_type`, `config`, `status`, `created_at` |
| `cerebro-indexes` | `/group` | Knowledge base index definitions | `id`, `name`, `group`, `visibility`, `doc_count`, `last_updated` |
| `cerebro-jobs` | `/index_name` | Ingestion job records | `id`, `index_name`, `source_id`, `status`, `progress`, `started_at`, `completed_at` |
| `cerebro-designer-drafts` | `/author` | Saved plugin wizard drafts | `id`, `author`, `name`, `step`, `config`, `updated_at` |
| `cerebro-mcp-servers` | `/owner` | Registered MCP server endpoints | `id`, `name`, `url`, `owner`, `status`, `tools`, `created_at` |
| `cerebro-shares` | `/shared_with` | Shared documents and resources | `id`, `doc_id`, `shared_by`, `shared_with`, `permissions`, `created_at` |
| `cerebro-chat-sessions` | `/user_id` | Chat conversation history | `id`, `user_id`, `mode`, `messages`, `servers`, `indexes`, `created_at` |
| `cerebro-connectors` | `/type` | Enterprise connector configurations | `id`, `type`, `name`, `config`, `scope`, `visibility`, `owner`, `created_at` |

### Multi-Level Knowledge Indexing

ContextWeaver organizes knowledge in a three-level hierarchy that maps to how organizations actually structure information:

```mermaid
graph TD
    ORG["🏢 Organization<br/><i>All indexes visible org-wide</i>"]

    ORG --> G1["📂 Engineering"]
    ORG --> G2["📂 Product"]
    ORG --> G3["📂 Operations"]

    G1 --> I1["📑 backend-docs<br/><i>423 docs</i>"]
    G1 --> I2["📑 api-reference<br/><i>187 docs</i>"]
    G1 --> I3["📑 runbooks<br/><i>56 docs</i>"]

    G2 --> I4["📑 product-specs<br/><i>89 docs</i>"]
    G2 --> I5["📑 user-research<br/><i>234 docs</i>"]

    G3 --> I6["📑 sop-library<br/><i>145 docs</i>"]
    G3 --> I7["📑 incident-reports<br/><i>312 docs</i>"]

    I1 --> S1["🔗 URL: dev wiki"]
    I1 --> S2["📄 Upload: arch docs"]
    I1 --> S3["🏗️ ADO: repo READMEs"]

    style ORG fill:#e94560,stroke:#fff,color:#fff
    style G1 fill:#533483,stroke:#fff,color:#fff
    style G2 fill:#533483,stroke:#fff,color:#fff
    style G3 fill:#533483,stroke:#fff,color:#fff
    style I1 fill:#0f3460,stroke:#fff,color:#fff
    style I2 fill:#0f3460,stroke:#fff,color:#fff
    style I3 fill:#0f3460,stroke:#fff,color:#fff
    style I4 fill:#0f3460,stroke:#fff,color:#fff
    style I5 fill:#0f3460,stroke:#fff,color:#fff
    style I6 fill:#0f3460,stroke:#fff,color:#fff
    style I7 fill:#0f3460,stroke:#fff,color:#fff
```

**Hierarchy Levels:**

| Level | Example | Description |
|-------|---------|-------------|
| **Group** | `Engineering` | Organizational unit — maps to teams or departments |
| **Index** | `backend-docs` | A searchable knowledge base — contains documents from one or more sources |
| **Source** | `URL: dev wiki` | A single data origin — URL, file upload, ADO wiki, blob container, etc. |

**How indexing works:**

1. **Ingestion** — Source content is fetched (crawled, uploaded, or synced)
2. **Chunking** — Documents are split into semantic chunks (paragraphs, sections)
3. **Embedding** — Each chunk is converted to a vector using Azure OpenAI embeddings
4. **Storage** — Vectors are stored in Azure AI Search (or in-memory for simulation)
5. **Metadata** — Source metadata is stored in Cosmos DB (`cerebro-sources`, `cerebro-indexes`)

### Visibility & Scope Model

ContextWeaver implements a three-tier visibility model that controls who can see and use resources:

```mermaid
graph TB
    subgraph Org["🏢 org — Organization-wide"]
        O1["Visible to all authenticated users"]
        O2["Default for shared knowledge bases"]
    end

    subgraph Group["👥 group — Team/Department"]
        G1["Visible to members of the same group"]
        G2["Ideal for team-specific knowledge"]
    end

    subgraph Private["🔒 private — Individual"]
        P1["Visible only to the creator"]
        P2["Personal docs, drafts, experiments"]
    end

    Org --> Group --> Private

    style Org fill:#e94560,stroke:#fff,color:#fff
    style Group fill:#533483,stroke:#fff,color:#fff
    style Private fill:#0f3460,stroke:#fff,color:#fff
```

| Scope | Who Can See | Use Case |
|-------|-------------|----------|
| `org` | All authenticated users in the organization | Company-wide knowledge bases, shared connectors |
| `group` | Users in the same organizational group | Team documentation, department-specific tools |
| `private` | Only the creator | Personal uploads, draft plugins, experimental connectors |

**Scope applies to:**
- Knowledge base indexes (`cerebro-indexes`)
- Connectors (`cerebro-connectors`)
- MCP servers (`cerebro-mcp-servers`)
- Shared documents (`cerebro-shares`)

---

## 📡 API Reference

### Core Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Serve the main dashboard SPA |
| `GET` | `/health` | Health check (liveness probe) |
| `GET` | `/ready` | Readiness check (all services connected) |
| `GET` | `/api/config` | Get current configuration (non-sensitive) |
| `POST` | `/api/config` | Update configuration settings |
| `GET` | `/api/stats` | Dashboard statistics (sources, indexes, jobs) |

### Data Source Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/indexes` | List all knowledge base indexes |
| `POST` | `/api/indexes` | Create a new index |
| `DELETE` | `/api/indexes/<id>` | Delete an index and its sources |
| `GET` | `/api/indexes/<id>/sources` | List sources for an index |
| `POST` | `/api/indexes/<id>/sources` | Add a source to an index |
| `DELETE` | `/api/sources/<id>` | Remove a source |
| `POST` | `/api/ingest` | Trigger ingestion for a source |
| `GET` | `/api/jobs` | List ingestion jobs (active + history) |
| `GET` | `/api/jobs/<id>` | Get job status and progress |
| `POST` | `/api/jobs/<id>/cancel` | Cancel a running job |
| `GET` | `/api/docs/personal` | List personal documents (My Docs) |
| `POST` | `/api/docs/upload` | Upload a personal document |
| `POST` | `/api/docs/share` | Share a document with another user |

### Chat & AI Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/chat` | Send a chat message (RAG or Agent mode) |
| `GET` | `/api/chat/sessions` | List chat sessions for current user |
| `GET` | `/api/chat/sessions/<id>` | Load a specific chat session |
| `DELETE` | `/api/chat/sessions/<id>` | Delete a chat session |
| `POST` | `/api/search` | Direct vector search (no LLM generation) |

### Designer Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/designer/drafts` | List saved plugin drafts |
| `POST` | `/api/designer/drafts` | Save a plugin draft |
| `PUT` | `/api/designer/drafts/<id>` | Update a plugin draft |
| `DELETE` | `/api/designer/drafts/<id>` | Delete a plugin draft |
| `POST` | `/api/designer/generate` | Generate plugin ZIP from draft |
| `GET` | `/api/designer/plugins` | List generated plugins (My Plugins) |
| `GET` | `/api/designer/plugins/<id>/download` | Download plugin ZIP |
| `GET` | `/api/designer/templates` | List available tool templates |

### MCP & Connector Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/mcp/servers` | List registered MCP servers |
| `POST` | `/api/mcp/servers` | Register a new MCP server |
| `PUT` | `/api/mcp/servers/<id>` | Update MCP server configuration |
| `DELETE` | `/api/mcp/servers/<id>` | Remove an MCP server |
| `GET` | `/api/mcp/servers/<id>/tools` | List tools exposed by a server |
| `GET` | `/api/connectors` | List configured connectors |
| `POST` | `/api/connectors` | Create a new connector |
| `PUT` | `/api/connectors/<id>` | Update connector configuration |
| `DELETE` | `/api/connectors/<id>` | Delete a connector |
| `GET` | `/api/connectors/types` | List available connector types |
| `POST` | `/api/connectors/<id>/test` | Test connector connectivity |

---

## 🔐 Authentication

ContextWeaver supports three authentication methods, applied in priority order:

```mermaid
graph LR
    U(("👤 User")) --> KC{"Keycloak<br/>OIDC SSO?"}
    KC -->|"✅ Available"| OIDC["OIDC Token<br/>Validation"]
    KC -->|"❌ Not configured"| AAD{"Azure AD<br/>Login?"}
    AAD -->|"✅ Available"| AZAD["Azure AD<br/>OAuth Flow"]
    AAD -->|"❌ Not configured"| MAN["Manual Username<br/>Fallback"]

    OIDC --> AUTH["✅ Authenticated"]
    AZAD --> AUTH
    MAN --> AUTH

    style KC fill:#e94560,stroke:#fff,color:#fff
    style AAD fill:#533483,stroke:#fff,color:#fff
    style MAN fill:#0f3460,stroke:#fff,color:#fff
    style AUTH fill:#16213e,stroke:#0f3460,color:#fff
```

| Method | Priority | Description |
|--------|----------|-------------|
| **Keycloak OIDC SSO** | 1 (highest) | Enterprise single sign-on via OpenID Connect. Supports MFA, group mapping, and session management. |
| **Azure AD Login** | 2 | Microsoft Entra ID (Azure AD) OAuth 2.0 flow. Ideal for Microsoft-centric organizations. |
| **Manual Username** | 3 (fallback) | Simple username-based authentication. For development, demos, and simulation mode. |

> 💡 **Tip:** In simulation mode, manual username fallback is used by default. Configure Keycloak or Azure AD for production deployments.

> ⚠️ **Security Note:** Manual username mode does NOT provide real authentication — it's for development only. Always configure SSO for production.

---

## ❓ FAQ & Troubleshooting

### Frequently Asked Questions

<details>
<summary><strong>Q: Can I use ContextWeaver without an Azure subscription?</strong></summary>

**Yes!** Enable **Simulation Mode** in the Setup tab. This uses local MongoDB for storage and Ollama for LLM inference. No Azure services required.

</details>

<details>
<summary><strong>Q: What's the difference between Agent mode and RAG mode?</strong></summary>

- **RAG mode** = Search + Generate. Finds relevant documents and generates an answer. No tool calling.
- **Agent mode** = Full orchestration. The AI can search knowledge AND call tools across MCP servers (create tickets, send messages, query databases, etc.).

</details>

<details>
<summary><strong>Q: How do I add a new connector type?</strong></summary>

Go to **Designer → Connectors**, browse the marketplace, and configure a connector with your service credentials. The connector's tools automatically become available in the Plugin Wizard.

</details>

<details>
<summary><strong>Q: Can I create plugins without using the Designer Wizard?</strong></summary>

**Yes.** See the [Manual Plugin Creation](#manual-plugin-creation) section for step-by-step instructions on building plugins from scratch with `plugin.yaml`, `tools.py`, `resources.py`, and `prompts.py`.

</details>

<details>
<summary><strong>Q: How does knowledge base visibility work?</strong></summary>

Each index has a visibility scope:
- `org` — Everyone in the organization can search it
- `group` — Only members of the same group can search it
- `private` — Only you can search it

See [Visibility & Scope Model](#visibility--scope-model) for details.

</details>

<details>
<summary><strong>Q: How do I keep knowledge bases up to date?</strong></summary>

Set up **scheduled ingestion** in the **Data Sources → Jobs** tab. You can configure recurring jobs (e.g., re-index a wiki every 24 hours) to keep your knowledge bases fresh.

</details>

### Troubleshooting

<details>
<summary><strong>🔴 "Connection failed" on Setup page</strong></summary>

**Check:**
1. Verify the endpoint URL is correct and accessible
2. Confirm API keys are valid and not expired
3. Check network connectivity (firewall, VPN)
4. For Ollama: ensure `ollama serve` is running
5. For Azure services: verify the resource exists and is in the correct region

</details>

<details>
<summary><strong>🔴 Ingestion job stuck at 0%</strong></summary>

**Check:**
1. View job logs in **Data Sources → Jobs**
2. Verify the source URL is accessible (not behind auth that wasn't configured)
3. Check pod logs: `kubectl logs -l app=cerebro-mcp --tail=100`
4. For large sources, the initial embedding pass may take several minutes before progress appears

</details>

<details>
<summary><strong>🔴 AI Hub returns "No relevant results found"</strong></summary>

**Check:**
1. Verify you have at least one index selected in the left panel
2. Confirm the index has completed ingestion (check in Data Sources → Jobs)
3. Try rephrasing your question with different keywords
4. Check that the index visibility allows your access level

</details>

<details>
<summary><strong>🔴 Agent mode tool calls fail</strong></summary>

**Check:**
1. Verify MCP servers are registered and healthy (green status in AI Hub left panel)
2. Test connector connectivity in **Designer → Connectors** → click **Test**
3. Check that the MCP server is running and accessible from the Cerebro pod
4. Review pod logs for detailed error messages

</details>

<details>
<summary><strong>🔴 Helm deployment fails</strong></summary>

**Check:**
1. Verify Helm version: `helm version` (requires 3.x)
2. Check `kubectl` context: `kubectl config current-context`
3. Review pod events: `kubectl describe pod -l app=cerebro-mcp`
4. Check image pull: ensure ACR credentials are configured (production) or `pullPolicy: Never` (local)
5. Validate values: `helm template cerebro ./helm/cerebro-mcp --debug`

</details>

---

<div align="center">

**🧶 ContextWeaver** — *Weaving knowledge into intelligence*

Built with ❤️ by the ContextWeaver team

[Dashboard](#1--dashboard) · [Setup](#2-%EF%B8%8F-setup) · [Data Sources](#3--data-sources) · [Designer](#4--designer) · [AI Hub](#5--ai-hub) · [Docs](#6--docs) · [About](#7--about)

</div>
