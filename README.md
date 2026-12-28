<div align="right">

**English** | [中文](README.zh-CN.md)

</div>

<div align="center">

<img src="assets/icon.png" width="128" alt="ensoul icon">
<br/>

<h1>ensoul</h1>

<h3>Identity, Memory &amp; Deliberation Framework for AI Employees</h3>

<p><strong>Effective Agent = Identity + Experience + Deliberation</strong><br/>
<em>Declarative employee specs · 16-module memory ecosystem · 9 deliberation modes · 40 MCP tools · 7 LLM providers</em></p>

[![CI](https://github.com/knowlyr/ensoul/actions/workflows/ci.yml/badge.svg)](https://github.com/knowlyr/ensoul/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
<br/>
[![MCP Tools](https://img.shields.io/badge/MCP_Tools-40-purple.svg)](docs/architecture.md#mcp-primitive-mapping)
[![Providers](https://img.shields.io/badge/LLM_Providers-7-orange.svg)](docs/architecture.md#72-pipeline-orchestration)
[![Modes](https://img.shields.io/badge/Deliberation_Modes-9-red.svg)](docs/architecture.md#71-structured-dialectical-deliberation)

[Project Page](https://knowlyr.com/en/opensource/ensoul.html) · [Installation](#installation) · [Quick Start](#quick-start) · [Architecture](#architecture) · [Server &amp; Integrations](#server--integrations) · [Open Source vs Production](#open-source-vs-production) · [Development](#development) · [Full Technical Guide](docs/architecture.md)

</div>

---

**ensoul** is an open-source Python framework for building AI employees with persistent identity (`soul.md`), structured memory, and dialectical deliberation. It powers Crew, a production platform running 33+ specialized AI employees at [Knowlyr](https://knowlyr.com).

## Installation

> **Note**: The `ensoul` package on PyPI belongs to an unrelated third-party project. Always install Knowlyr's `ensoul` directly from this GitHub repository.

```bash
pip install "ensoul @ git+https://github.com/knowlyr/ensoul.git"
```

With optional dependencies:

```bash
pip install "ensoul[mcp] @ git+https://github.com/knowlyr/ensoul.git"       # MCP server support
pip install "ensoul[webhook] @ git+https://github.com/knowlyr/ensoul.git"   # HTTP / webhook server & cron
pip install "ensoul[execute] @ git+https://github.com/knowlyr/ensoul.git"   # Anthropic execution
pip install "ensoul[openai] @ git+https://github.com/knowlyr/ensoul.git"    # OpenAI execution
pip install "ensoul[pg] @ git+https://github.com/knowlyr/ensoul.git"        # PostgreSQL memory store
pip install "ensoul[vector] @ git+https://github.com/knowlyr/ensoul.git"    # Local vector embeddings
```

Or clone and install in editable mode:

```bash
git clone https://github.com/knowlyr/ensoul.git
cd ensoul
pip install -e ".[mcp]"
```

## Quick Start

### Python API

```python
from ensoul import Employee, MemoryEntry

emp = Employee(
    name="code-reviewer",
    description="Review pull requests for correctness and security",
    body="Review the diff carefully and report concrete risks.",
    tags=["engineering", "review"],
)

mem = MemoryEntry(
    employee=emp.name,
    category="correction",
    content="Always check pagination limits on list endpoints.",
    importance=4,
)

print(emp.name, "|", mem.category, "|", mem.content)
```

### Declarative Employee Spec

Define an AI employee as a version-controlled directory (`employee.yaml` + `prompt.md` + `soul.md`):

```text
security-auditor/
├── employee.yaml    # Metadata, model, parameters, tools, KPIs
├── prompt.md        # Role instructions and prompt template
├── soul.md          # Persistent identity, principles, and boundaries
├── workflows/       # Scenario-specific workflows
└── adaptors/        # Project-type adaptors (python / nodejs / ...)
```

```yaml
# employee.yaml
name: security-auditor
display_name: Security Auditor
model: claude-opus-4-6
tags: [security, audit]
tools: [file_read, bash, grep]
auto_memory: true
```

### MCP Client Configuration

```json
{
  "mcpServers": {
    "crew": {
      "command": "ensoul",
      "args": ["mcp"]
    }
  }
}
```

For full CLI commands, MCP tool lists (40 tools), and discussion/pipeline YAML schemas, see [docs/architecture.md](docs/architecture.md).

## Architecture

Most agent setups stop at `Agent = Model + Tools + Prompt`, treating every session as stateless. ensoul formalizes an organizational layer:

$$\text{Effective Agent} = \text{Identity} + \text{Experience} + \text{Deliberation}$$

```mermaid
graph LR
    E["Employee Spec<br/>(YAML + Markdown)"] -->|Prompts| S["MCP Server<br/>stdio / SSE / HTTP"]
    E -->|Resources| S
    E -->|Tools| S
    S -->|stdio| IDE["AI IDE<br/>(Claude / Cursor)"]
    S -->|SSE / HTTP| Remote["Remote Client<br/>Webhook / API"]
    IDE -->|agent-id| ID["knowlyr-id<br/>Identity Runtime"]
    ID -->|GET prompt| E
    E -->|sync push| ID

    style E fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style S fill:#0969da,color:#fff,stroke:#0969da
    style IDE fill:#2da44e,color:#fff,stroke:#2da44e
    style Remote fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style ID fill:#e5534b,color:#fff,stroke:#e5534b
```

| Pillar | Capabilities | Deep Dive |
|:---|:---|:---|
| **Persistent Identity** | Declarative employee specs (6-layer discovery), auto-versioned `soul.md`, 3-level authority governance with adaptive degradation | [Against Stateless Identity](docs/architecture.md#against-stateless-identity) |
| **Memory &amp; Learning** | 16 memory modules, Ebbinghaus decay, hybrid vector-keyword retrieval, correction chains, decision evaluation loop, context-aware Skills auto-trigger, 4-level information classification | [Against Amnesia](docs/architecture.md#against-amnesia) |
| **Dialectical Deliberation** | 9 structured interaction modes (`challenge`, `cross-examine`, `steelman-then-attack`, `debate`, `vote`, etc.), `must_challenge` and `max_agree_ratio` constraints, DAG pipeline orchestration across 7 LLM providers | [Against Groupthink](docs/architecture.md#against-groupthink) |
| **Formal Framework &amp; Theory** | Mathematical definitions for employee specs, deliberation constraints, memory decay/retrieval, evaluation feedback, and academic references | [Formal Framework](docs/architecture.md#formal-framework) · [References](docs/architecture.md#references) |

## Server &amp; Integrations

- **HTTP / Webhook Server**: Install with `pip install "ensoul[webhook] @ git+https://github.com/knowlyr/ensoul.git"` for GitHub webhooks, Feishu multi-bot and WeCom event callbacks, SSE streaming execution, cron patrols, and multi-tenant APIs. See [Production Server &amp; API Endpoints](docs/architecture.md#production-server).
- **MCP Gateway &amp; Runtime Tools**: 40 MCP tools plus 30+ runtime execution tools, external MCP gateway with circuit breaking, dual-layer output sanitization, per-task cost metering, and zero-intrusion trajectory recording for [knowlyr-gym](https://github.com/knowlyr/knowlyr-gym). See [Infrastructure](docs/architecture.md#infrastructure-that-makes-it-real).
- **Identity &amp; Skills Interop**: Optional bidirectional federation with `knowlyr-id`, bidirectional conversion with Claude Code `SKILL.md`, and DashScope avatar generation (`pip install "ensoul @ git+https://github.com/knowlyr/ensoul.git" Pillow`). See [Integrations](docs/architecture.md#integrations).

## Open Source vs Production

ensoul is the engine; **Crew** is the fleet.

| | **ensoul** (Open Source) | **Crew** (Production) |
|:---|:---|:---|
| **License** | MIT | Proprietary |
| **AI Employees** | Build your own | 33+ pre-configured, battle-tested |
| **Memory** | Framework + APIs | 16 production modules, 50K+ memories |
| **Deliberation** | 9 structured modes | + trained policies from real interactions |
| **Deployment** | Self-hosted | Managed infrastructure |
| **Support** | Community (GitHub Issues) | Official support |
| **Source** | Public repository ([github.com/knowlyr/ensoul](https://github.com/knowlyr/ensoul)) | Managed service (not public) |

## Ecosystem

<details>
<summary>Architecture Diagram</summary>

```mermaid
graph LR
    Radar["Radar<br/>Discovery"] --> Recipe["Recipe<br/>Analysis"]
    Recipe --> Synth["Synth<br/>Generation"]
    Recipe --> Label["Label<br/>Annotation"]
    Synth --> Check["Check<br/>Quality"]
    Label --> Check
    Check --> Audit["Audit<br/>Model Audit"]
    Ensoul["ensoul<br/>Deliberation Engine"]
    Agent["Agent<br/>RL Framework"]
    ID["ID<br/>Identity Runtime"]
    Ensoul -.->|Capability definition| ID
    ID -.->|Identity + memory| Ensoul
    Ensoul -.->|Trajectories + rewards| Agent
    Agent -.->|Optimized policies| Ensoul
    Ledger["Ledger<br/>Accounting"]
    Ensoul -.->|AI employee accounts| Ledger
    Ledger -.->|Token settlement| Ensoul

    style Ensoul fill:#0969da,color:#fff,stroke:#0969da
    style Ledger fill:#d29922,color:#fff,stroke:#d29922
    style ID fill:#2da44e,color:#fff,stroke:#2da44e
    style Agent fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style Radar fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Recipe fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Synth fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Label fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Check fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Audit fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

</details>

| Layer | Project | Description | Repository |
|:---|:---|:---|:---|
| Discovery | **AI Dataset Radar** | Dataset competitive intelligence, trend analysis | [GitHub](https://github.com/liuxiaotong/ai-dataset-radar) |
| Analysis | **DataRecipe** | Reverse analysis, schema extraction, cost estimation | [GitHub](https://github.com/knowlyr/data-recipe) |
| Production | **DataSynth** / **DataLabel** | LLM batch synthesis / lightweight annotation | [GitHub](https://github.com/knowlyr/data-synth) · [GitHub](https://github.com/knowlyr/data-label) |
| Quality | **DataCheck** | Rule validation, dedup detection, distribution analysis | [GitHub](https://github.com/knowlyr/data-check) |
| Audit | **ModelAudit** | Distillation detection, model fingerprinting | [GitHub](https://github.com/knowlyr/model-audit) |
| Identity | **knowlyr-id** | Identity system + AI employee runtime | — |
| Ledger | **knowlyr-ledger** | Unified ledger, double-entry bookkeeping, idempotent transactions | — |
| Deliberation | **ensoul** | Structured dialectical deliberation, persistent memory, MCP-native | This project |
| Agent Training | **knowlyr-gym** | Gymnasium-style RL framework, process reward models, SFT/DPO/GRPO | [GitHub](https://github.com/knowlyr/knowlyr-gym) |

## Development

```bash
git clone https://github.com/knowlyr/ensoul.git
cd ensoul
pip install -e ".[dev]"

# Verify syntax compilation and top-level import
python -m compileall -q src/ensoul
python -c "import ensoul; print(ensoul.__version__)"
```

CI runs on GitHub Actions (Python 3.10, 3.12, 3.13) to verify installation, bytecode compilation, and `import ensoul`.

## License

[MIT](LICENSE)

---

<div align="center">
<sub><a href="https://knowlyr.com/en/opensource/ensoul.html">ensoul</a> — Structured dialectical deliberation engine for AI workforces</sub><br/>
<sub>Built by <a href="https://github.com/knowlyr">Knowlyr（集识光年）</a> · <a href="https://knowlyr.com">knowlyr.com</a> · <a href="https://knowlyrlab.com">Seven Eighths Lab</a></sub>
</div>
