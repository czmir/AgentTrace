# AgentTrace

[![ci](https://github.com/czmir/AgentTrace/actions/workflows/ci.yml/badge.svg)](https://github.com/czmir/AgentTrace/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![English](https://img.shields.io/badge/docs-English-blue)](README.md)

面向 **LLM / Agent / Agent Skill** 开发者的轻量 **执行追踪、调试、评测** 工具。

AgentTrace 是 **local-first** 的 Python SDK，附带可选 FastAPI + React UI。**不是**托管观测平台，也 **不是** Agent runtime。用装饰器或 adapter 接入现有项目，在 UI 里看 trace，用 golden eval 做回归。

[架构说明](docs/architecture.md) · [已知限制](docs/LIMITATIONS.md) · [Windows 启动](docs/windows.md) · [故障复现](docs/recovery.md) · [Security](SECURITY.md)

## 解决什么问题？

| 痛点 | AgentTrace |
|------|------------|
| 执行过程黑盒 | Span 树 + 时间线（`model` / `tool` / `workflow` / `human` / `MCP`） |
| Tool call 难调试 | 每步 I/O、自动 diagnostics（失败、循环、参数、上下文） |
| 问题难复现 | SQLite + **history replay**（拷贝 I/O）与 **re-execute**（handler registry） |
| 发版无回归 | JSON golden dataset；未知 assertion type **必须失败**，不会 silent pass |

相对 Langfuse / Phoenix / LangSmith：默认 SQLite、部署面小；内置 **Skill I/O 调试**；集成是 `TraceSession` + adapter，而不是一体化观测套件。缺口见 [LIMITATIONS.md](docs/LIMITATIONS.md)。

## 安装

需要 **Python 3.11+**。跑 UI 需要 **Node 20**。

```bash
git clone https://github.com/czmir/AgentTrace.git
cd AgentTrace
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev,server,integrations]"
```

Windows 见 [`docs/windows.md`](docs/windows.md) 和 `scripts\quickstart.ps1`。

## 快速开始

```bash
./scripts/quickstart.sh
```

或手动：

```bash
export AGENTTRACE_DB=./data/traces.db
python examples/demo_agent.py
uvicorn backend.app.main:app --port 8765 &
cd frontend && npm ci && npm run dev
```

浏览器打开 `http://127.0.0.1:4321`。Vite 把 `/api` proxy 到 FastAPI `:8765`。`npm run build` 之后 FastAPI 也可以直接托管 `frontend/dist`。

### 走一遍失败的 tool call

启动后打开 **Eval → Run LangGraph recovery**。案例用真实的异步 LangGraph 查本地订单。带空格和小写的订单号会失败；修复后的 handler 归一化同一输入再执行。结果页能打开失败诊断、历史调用树，以及 baseline vs 修复版的 golden eval。不需要模型 API key。

![订单查询修复案例](docs/screenshots/recovery-eval.png)

[复现命令和实现说明](docs/recovery.md)

![追踪列表](docs/screenshots/trace-list.png)

![Trace 详情](docs/screenshots/trace-detail.png)

![演示 GIF](docs/screenshots/demo-agenttrace.gif)

## SDK 示例

```python
from agenttrace import TraceSession
from agenttrace.core import SpanKind
from agenttrace.recorder import TraceRecorder

rec = TraceRecorder("./data/traces.db")
with TraceSession("我的 Agent", recorder=rec) as session:
    with session.span("推理", SpanKind.MODEL, input={"messages": []}) as s:
        s.output = {"content": "你好"}
```

Async：`async with TraceSession(...) as session:` + `session.aspan(...)`。

- **装饰器：** `@trace_span("tool_name", kind=SpanKind.TOOL)`
- **Adapters：** `agenttrace.adapters`（LangGraph / LangChain 风格 / OpenAI / MCP）
- **CLI：** `agenttrace list` / `diagnose` / `replay` / `eval`

## 功能与限制（v0.3.0）

**有**

- Python SDK：`pip install -e .`（asyncio parent/child 用 contextvars）
- FastAPI + SSE + React UI（UI 打真实 backend）
- Skill debug：加载 `examples/skills/*/SKILL.md`
- Replay：history vs re-execute；HTTP 只提供 history（避免 UI 触发 side effects）
- Eval：`examples/eval/golden_v1.json`；非法 config 明确 FAIL
- Redact：API key / Authorization / 敏感字段写入 SQLite 前脱敏

**没有 / 有意不做**

- HTTP replay 不能 re-execute 任意 tool
- 无托管 SaaS、无多租户账号
- OTel helper 不是 collector
- Redaction 不是完整 DLP
- `examples/demo_agent.py` 是 **mock** 测试场景。真 LangGraph 见 `examples/integrations/`。没有 `OPENAI_API_KEY` 会 **skip** live LLM 测试，不会伪造结果

完整列表：[docs/LIMITATIONS.md](docs/LIMITATIONS.md)。

## Docker Compose

```bash
docker compose up --build
```

UI `:4321`（nginx）把 `/api` 反代到 API 容器。

## 测试

```bash
ruff check agenttrace tests examples
cd frontend && npm ci && npm run build
pytest -q --tb=short
```

CI 跑 pytest（含 Playwright Chromium）以及 Compose 下的 recovery smoke。可选的 live LLM 测试只在 workflow 配了 `OPENAI_API_KEY` 时运行。

## License

MIT — 见 [LICENSE](LICENSE)。运行时依赖保留各自上游许可证（`pyproject.toml`）。
