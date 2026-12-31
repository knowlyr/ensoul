<div align="right">

[English](README.md) | **中文**

</div>

<div align="center">

<img src="assets/icon.png" width="128" alt="ensoul icon">
<br/>

<h1>ensoul</h1>

<h3>面向协作 AI 智能体的身份、记忆与协商框架</h3>

<p><strong>有效 Agent = 身份 + 经验 + 协商</strong><br/>
<em>声明式员工规范 · 16 模块记忆生态 · 9 种协商模式 · 40 MCP 工具 · 7 LLM 供应商</em></p>

[![CI](https://github.com/knowlyr/ensoul/actions/workflows/ci.yml/badge.svg)](https://github.com/knowlyr/ensoul/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
<br/>
[![MCP Tools](https://img.shields.io/badge/MCP_Tools-40-purple.svg)](docs/architecture.zh-CN.md#mcp-原语映射-mcp-primitive-mapping)
[![Providers](https://img.shields.io/badge/LLM_Providers-7-orange.svg)](docs/architecture.zh-CN.md#72-流水线编排-pipeline-orchestration)
[![Modes](https://img.shields.io/badge/Deliberation_Modes-9-red.svg)](docs/architecture.zh-CN.md#71-结构化辩证协商-structured-dialectical-deliberation)

[官网介绍](https://knowlyr.com/opensource/ensoul.html) · [安装](#安装) · [快速开始](#快速开始) · [架构概览](#架构概览) · [服务端与集成](#服务端与集成) · [开源版与生产版](#开源版与生产版) · [开发](#开发) · [完整技术文档](docs/architecture.zh-CN.md)

</div>

---

**ensoul** 是构建具有持久身份（`soul.md`）、结构化记忆与辩证协商能力的协作 AI 智能体开源框架，驱动着 [集识光年（Knowlyr）](https://knowlyr.com) 运行 33+ 专业内部智能体的 Crew 生产平台。

## 安装

> **注意**：PyPI 上的 `ensoul` 是其他机构的无关包，请直接从本 GitHub 仓库安装。

```bash
pip install "ensoul @ git+https://github.com/knowlyr/ensoul.git"
```

按需安装可选依赖：

```bash
pip install "ensoul[mcp] @ git+https://github.com/knowlyr/ensoul.git"       # MCP 服务支持
pip install "ensoul[webhook] @ git+https://github.com/knowlyr/ensoul.git"   # HTTP / Webhook 服务与定时任务
pip install "ensoul[execute] @ git+https://github.com/knowlyr/ensoul.git"   # Anthropic 执行支持
pip install "ensoul[openai] @ git+https://github.com/knowlyr/ensoul.git"    # OpenAI 执行支持
pip install "ensoul[pg] @ git+https://github.com/knowlyr/ensoul.git"        # PostgreSQL 记忆存储
pip install "ensoul[vector] @ git+https://github.com/knowlyr/ensoul.git"    # 本地向量检索
```

或者克隆仓库后以可编辑模式安装：

```bash
git clone https://github.com/knowlyr/ensoul.git
cd ensoul
pip install -e ".[mcp]"
```

## 快速开始

### Python API

```python
from ensoul import Employee, MemoryEntry

emp = Employee(
    name="code-reviewer",
    description="审查 PR 的正确性与安全性",
    body="仔细检查代码变更，指出具体风险点。",
    tags=["engineering", "review"],
)

mem = MemoryEntry(
    employee=emp.name,
    category="correction",
    content="列表接口必须校验分页上限。",
    importance=4,
)

print(emp.name, "|", mem.category, "|", mem.content)
```

### 声明式员工规范

每位 AI 智能体可以用版本化的目录定义（`employee.yaml` + `prompt.md` + `soul.md`）：

```text
security-auditor/
├── employee.yaml    # 元数据、模型、参数、工具、KPI
├── prompt.md        # 角色定义与核心指令模板
├── soul.md          # 持久身份、行为准则与边界
├── workflows/       # 按场景拆分的工作流
└── adaptors/        # 按项目类型适配（python / nodejs / ...）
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

### MCP 客户端配置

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

完整的 CLI 命令清单、40 个 MCP 工具说明以及讨论会/流水线 YAML 格式，见 [docs/architecture.zh-CN.md](docs/architecture.zh-CN.md)。

## 架构概览

大多数 Agent 方案停留在 `Agent = Model + Tools + Prompt`，每次会话都是无状态的。ensoul 把组织层形式化为可计算规范：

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

| 核心支柱 | 关键能力 | 深入阅读 |
|:---|:---|:---|
| **持久身份** | 声明式员工规范（6 层发现优先级）、自动版本化的 `soul.md`、三级权限治理与连续失败自动降级 | [反对无状态身份](docs/architecture.zh-CN.md#against-stateless-identity--反对无状态身份) |
| **记忆与学习** | 16 个记忆模块、Ebbinghaus 衰减、向量+关键词混合检索、纠正链、决策评估闭环、Skills 上下文自动触发、四级信息分级 | [反对失忆](docs/architecture.zh-CN.md#against-amnesia--反对失忆) |
| **辩证协商** | 9 种结构化交互模式（`challenge`、`cross-examine`、`steelman-then-attack`、`debate`、`vote` 等）、`must_challenge` 与 `max_agree_ratio` 约束、跨 7 家 LLM 供应商的 DAG 流水线编排 | [反对群体偏见](docs/architecture.zh-CN.md#against-groupthink--反对群体偏见) |
| **形式化框架与理论** | 员工规范、分歧约束、记忆演化与检索公式、评估闭环及完整参考文献 | [形式化框架](docs/architecture.zh-CN.md#形式化框架-formal-framework) · [参考文献](docs/architecture.zh-CN.md#参考文献-references) |

## 服务端与集成

- **HTTP / Webhook 生产服务**：通过 `pip install "ensoul[webhook] @ git+https://github.com/knowlyr/ensoul.git"` 安装，支持 GitHub Webhook、飞书多 Bot 与企微事件回调、SSE 流式执行、定时巡检及多租户 API。完整端点见 [生产服务器](docs/architecture.zh-CN.md#生产服务器-production-server)。
- **MCP 网关与运行时工具**：内置 40 个 MCP 工具与 30+ 运行时工具，支持外部 MCP 网关熔断、双层输出清洗、逐任务成本计量，以及面向 [knowlyr-gym](https://github.com/knowlyr/knowlyr-gym) 的零侵入轨迹录制。详见 [基础设施](docs/architecture.zh-CN.md#让一切成为现实的基础设施-infrastructure-that-makes-it-real)。
- **身份联邦与生态互操作**：支持与 `knowlyr-id` 双向同步、与 Claude Code `SKILL.md` 双向转换，以及通义万相头像生成（`pip install "ensoul @ git+https://github.com/knowlyr/ensoul.git" Pillow`）。详见 [集成](docs/architecture.zh-CN.md#集成-integrations)。

## 开源版与生产版

ensoul 是引擎，**Crew** 是舰队。

| | **ensoul**（开源版） | **Crew**（生产版） |
|:---|:---|:---|
| **许可证** | MIT | 私有 |
| **AI 智能体** | 自行构建 | 33+ 预配置、经过实战检验 |
| **记忆系统** | 框架 + API | 16 个生产模块，50K+ 条记忆 |
| **协商** | 9 种结构化模式 | + 来自真实交互的训练策略 |
| **部署** | 自托管 | 托管基础设施 |
| **支持** | 社区（GitHub Issues） | 官方支持 |
| **源码** | 公开仓库（[github.com/knowlyr/ensoul](https://github.com/knowlyr/ensoul)） | 内部维护（非公开） |

## 生态系统

<details>
<summary>架构图</summary>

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
    Ensoul -.->|能力定义| ID
    ID -.->|身份 + 记忆| Ensoul
    Ensoul -.->|轨迹 + 奖励| Agent
    Agent -.->|优化策略| Ensoul
    Ledger["Ledger<br/>Accounting"]
    Ensoul -.->|AI 智能体账户| Ledger
    Ledger -.->|光粒结算| Ensoul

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

| 层 | 项目 | 描述 | 仓库 |
|:---|:---|:---|:---|
| 发现 | **AI Dataset Radar** | 数据集动态追踪、趋势分析 | [GitHub](https://github.com/knowlyr/ai-dataset-radar) |
| 分析 | **DataRecipe** | Schema 与 Rubric 解析、成本估算 | [GitHub](https://github.com/knowlyr/data-recipe) |
| 生产 | **DataSynth** / **DataLabel** | LLM 批量合成 / 轻量标注 | [GitHub](https://github.com/knowlyr/data-synth) · [GitHub](https://github.com/knowlyr/data-label) |
| 质量 | **DataCheck** | 规则验证、重复检测、分布分析 | [GitHub](https://github.com/knowlyr/data-check) |
| 审计 | **ModelAudit** | 蒸馏检测、模型指纹 | [GitHub](https://github.com/knowlyr/model-audit) |
| 身份 | **knowlyr-id** | 身份与治理层 | — |
| 账本 | **knowlyr-ledger** | 统一账本 · 复式记账 · 行锁安全 · 幂等交易 | — |
| 协商 | **ensoul** | 结构化辩证协商 · 持久记忆积累 · MCP 原生 | 当前项目 |
| Agent 训练 | **knowlyr-gym** | Gymnasium 风格 RL 框架 · 过程奖励模型 · SFT/DPO/GRPO | [GitHub](https://github.com/knowlyr/knowlyr-gym) |

## 开发

```bash
git clone https://github.com/knowlyr/ensoul.git
cd ensoul
pip install -e ".[dev]"

# 检查语法编译与顶层导入
python -m compileall -q src/ensoul
python -c "import ensoul; print(ensoul.__version__)"
```

CI 通过 GitHub Actions（Python 3.10、3.12、3.13）自动验证安装、源码字节码编译与 `import ensoul`。

## 许可证

[MIT](LICENSE)

---

<div align="center">
<sub><a href="https://knowlyr.com/opensource/ensoul.html">ensoul</a> — 面向协作 AI 智能体的身份、记忆与协商框架</sub><br/>
<sub>Built by <a href="https://github.com/knowlyr">Knowlyr（集识光年）</a> · <a href="https://knowlyr.com">knowlyr.com</a> · <a href="https://knowlyrlab.com">Seven Eighths Lab</a></sub>
</div>
