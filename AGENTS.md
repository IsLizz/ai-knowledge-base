# AGENTS.md

本文件面向在本仓库中工作的 AI Agent 与人类协作者，说明项目目标、技术选型、编码规范、数据结构与行为红线。所有 Agent 在开始任务前必须先阅读本文件。

## 1. 项目概述

本项目是一个 **AI 知识库助手**：定时从 GitHub Trending 与 Hacker News 采集 AI / LLM / Agent 领域的技术动态，经大模型分析、去重、摘要与打标后，以统一的 JSON 结构沉淀为可检索的知识库，并通过 Telegram、飞书等多渠道分发精选内容。整个流程以 OpenCode Agent 编排、LangGraph 驱动工作流，强调「来源可追溯、内容可复核、发布可回滚」。

## 2. 技术栈

| 类别 | 选型 | 说明 |
| --- | --- | --- |
| 语言 | Python 3.12 | 统一使用 `python3.12`，不使用 3.12 以下版本 |
| Agent 运行时 | OpenCode | Agent / Skill 定义位于 `.opencode/` |
| 模型 | 国产大模型 | 通过 OpenCode Provider 接入，禁止在代码中硬编码 API Key |
| 工作流编排 | LangGraph | 采集 → 分析 → 整理 → 分发 的状态机与重试 |
| 消息网关 | OpenClaw | 多渠道接入与消息路由（Telegram / 飞书） |
| 数据格式 | JSON (UTF-8) | 知识条目与分析结果的结构化存储 |
| 测试与质量 | pytest / ruff / mypy | 提交前必须通过 |

> 模型名称、渠道凭证、Webhook 地址等一律通过环境变量或 `.env` 注入，仓库中只保留 `.env.example`。

## 3. 编码规范

### 3.1 基础规范

- 遵循 **PEP 8**，行长上限 100 字符。
- 命名一律使用 **snake_case**（变量、函数、模块、文件名）；类名用 `PascalCase`，常量用 `UPPER_SNAKE_CASE`。
- 所有公开函数、方法、类必须写 **Google 风格 docstring**，说明参数、返回值与异常。
- 必须提供类型注解，`mypy` 检查不得出现新增错误。
- 使用 `pathlib.Path` 处理路径，禁止用字符串拼接路径。
- 时间统一使用带时区的 UTC ISO 8601（如 `2026-12-09T08:00:00Z`），禁止裸 `datetime.now()`。

### 3.2 日志与输出

- **禁止裸 `print()`**。所有日志使用标准库 `logging`（或项目统一的 logger 封装），按级别输出到 stderr。
- CLI 面向用户的最终输出可使用 `rich` 或 `typer.echo`，但不得用于调试。
- 异常必须记录上下文（来源、条目 id、重试次数），禁止 `except Exception: pass`。

### 3.3 Docstring 示例

```python
def analyze_entry(entry: dict[str, Any], model: str) -> dict[str, Any]:
    """调用大模型对单条知识条目进行摘要与打标。

    Args:
        entry: 采集阶段产出的原始条目，必须包含 title 与 source_url。
        model: 使用的模型标识，需与 OpenCode Provider 配置一致。

    Returns:
        补充 summary、tags、relevance_score 后的结构化条目。

    Raises:
        AnalysisError: 模型返回内容无法解析为约定 JSON 时抛出。
    """
```

### 3.4 配置与凭证

- 使用 `pydantic-settings` 读取环境变量，缺失必需配置时启动即失败（fail fast）。
- 禁止硬编码 Token、Cookie、Webhook、私有 URL；禁止提交 `.env`。
- 日志与异常信息中不得出现完整密钥，输出前必须脱敏。

## 4. 项目结构

```text
ai-knowledge-base/
├── AGENTS.md                 # 本文件：Agent 协作约定
├── README.md
├── .opencode/
│   ├── agents/               # Agent 角色定义（collector / analyst / curator）
│   └── skills/               # 可复用技能（采集、分析、推送等）
├── knowledge/
│   ├── raw/                  # 原始采集快照，按来源与日期归档，不修改
│   └── articles/             # 分析后的结构化知识条目（JSON，可附 Markdown）
└── tests/                    # 单元测试与工作流测试
```

- `knowledge/raw/` 只追加、不改写，作为可追溯的原始证据。
- `knowledge/articles/` 存放清洗后的条目，按 `YYYY/MM` 分目录，文件名使用条目 `id`。
- 原始快照示例：`knowledge/raw/github_trending/2026-12-09.json`
- 知识条目示例：`knowledge/articles/2026/12/gh-20261209-001.json`

## 5. 知识条目 JSON 格式

每个知识条目必须符合以下结构（UTF-8，缩进 2 空格）：

```json
{
  "schema_version": 1,
  "id": "gh-20261209-001",
  "title": "LangGraph 1.0：面向生产的有状态 Agent 编排",
  "source": "github_trending",
  "source_url": "https://github.com/langchain-ai/langgraph",
  "author": "langchain-ai",
  "published_at": "2026-12-09T03:20:00Z",
  "collected_at": "2026-12-09T08:00:00Z",
  "summary": "LangGraph 发布 1.0，提供持久化状态、断点恢复与人工介入能力，适合构建可观测的多 Agent 工作流。",
  "key_points": [
    "支持基于 checkpoint 的断点续跑",
    "内置 human-in-the-loop 中断点",
    "提供 LangSmith 可观测性集成"
  ],
  "tags": ["agent", "orchestration", "langgraph", "llm"],
  "category": "framework",
  "language": "zh-CN",
  "relevance_score": 0.93,
  "status": "analyzed",
  "analyzed_by": "domestic-llm-name",
  "raw_path": "knowledge/raw/github_trending/2026-12-09.json",
  "distribution": [
    {
      "channel": "telegram",
      "message_id": "12345",
      "sent_at": "2026-12-09T09:00:00Z"
    }
  ]
}
```

字段约定：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `schema_version` | int | 是 | 结构版本，当前为 `1` |
| `id` | string | 是 | 全局唯一，格式 `<gh\|hn>-<YYYYMMDD>-<3位序号>` |
| `title` | string | 是 | 原始标题（可含原文语言），不得篡改事实 |
| `source` | enum | 是 | `github_trending` 或 `hacker_news` |
| `source_url` | string | 是 | 原文链接，必须是可访问的原始地址 |
| `author` | string | 否 | 仓库组织名或 HN 作者 |
| `published_at` | string | 否 | 原文发布时间（UTC） |
| `collected_at` | string | 是 | 采集时间（UTC） |
| `summary` | string | 是 | 中文摘要，1–3 句，不得编造原文没有的信息 |
| `key_points` | string[] | 否 | 3–5 条要点 |
| `tags` | string[] | 是 | 小写英文标签，3–8 个，复用已有标签优先 |
| `category` | enum | 否 | `framework` / `model` / `tool` / `research` / `news` / `other` |
| `language` | string | 是 | 摘要语言，默认 `zh-CN` |
| `relevance_score` | number | 否 | 0–1，低于阈值不进入分发 |
| `status` | enum | 是 | 见下方状态机 |
| `analyzed_by` | string | 否 | 产出该条目的模型标识 |
| `raw_path` | string | 是 | 对应原始快照路径 |
| `distribution` | object[] | 否 | 各渠道发送记录 |

状态机：`raw` → `analyzed` → `published`；任一阶段失败置为 `failed`，人工或规则判定不相关置为 `rejected`。状态只能沿定义方向流转，禁止跳级或回退覆盖历史（需要回退时新增记录并说明原因）。

## 6. Agent 角色概览

| 角色 | 定义文件 | 职责 | 主要产出 |
| --- | --- | --- | --- |
| 采集 Agent（Collector） | `.opencode/agents/collector.md` | 按计划抓取 GitHub Trending 与 Hacker News，限速重试，去重后写入原始快照 | `knowledge/raw/<source>/<date>.json` |
| 分析 Agent（Analyst） | `.opencode/agents/analyst.md` | 调用大模型做摘要、要点提取、标签归类、相关性评分，并按 schema 校验 | `knowledge/articles/<yyyy>/<mm>/<id>.json` |
| 整理 Agent（Curator） | `.opencode/agents/curator.md` | 审核格式与内容质量，维护标签体系与索引，筛选达标条目并通过 OpenClaw 分发到 Telegram / 飞书 | 分发记录、索引更新、发布结果 |

协作约定：

- 上游只向下游交付符合 schema 的数据，下游发现非法数据应拒收并记录，不得静默修补。
- 同一 `source_url` 只保留一个有效条目，重复采集时更新 `collected_at` 并记录来源，不重复分发。
- 分发失败必须可重试且幂等，避免同一内容重复推送。

## 7. 红线（绝对禁止）

以下操作任何情况下都不得执行：

1. **禁止伪造或臆造内容**：不得编造原文不存在的事实、数据、链接、引述；无法确认时标注 `status: rejected` 或留空，不得猜测填充。
2. **禁止泄露凭证与隐私**：不得提交、打印、外传 API Key、Token、Cookie、Webhook、用户聊天记录或任何个人信息。
3. **禁止绕过来源规则**：不得破解验证码、伪造 UA 绕过封禁、无视 `robots.txt` 或超出服务条款抓取；必须遵守限速与官方 API 约定。
4. **禁止破坏性操作**：不得执行 `git push --force`、`git reset --hard` 丢弃他人提交、删除 `knowledge/raw/` 历史快照或批量删除知识条目。
5. **禁止未审核自动群发**：不得跳过整理 Agent 的质量校验直接推送；不得对同一渠道高频刷屏或重复发送。
6. **禁止绕过工程规范**：不得为通过检查而删除测试、吞掉异常、关闭类型检查或引入裸 `print()` 调试输出。
7. **禁止越权与越界**：不得修改项目范围外的文件、访问与本项目无关的账号或系统，不得在未经确认时升级/卸载全局依赖。
8. **禁止隐瞒失败**：采集、分析、分发失败必须显式记录并上报，不得静默跳过或伪装成功。

遇到与红线冲突的需求，应停止执行并向人类维护者说明原因。
