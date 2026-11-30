# AgentTrace

[![ci](https://github.com/czmir/AgentTrace/actions/workflows/ci.yml/badge.svg)](https://github.com/czmir/AgentTrace/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![中文说明](https://img.shields.io/badge/docs-中文-red)](README.zh-CN.md)

**Lightweight agent execution tracing, debugging, and eval** for LLM / Agent / Agent Skill developers.

AgentTrace is a **local-first** Python SDK with an optional FastAPI + React UI. It is **not** a hosted observability platform and **not** an agent runtime. You instrument an existing app, inspect runs in a small UI, and gate changes with golden evals.

[Architecture](docs/architecture.md) · [Limitations](docs/LIMITATIONS.md) · [Windows](docs/windows.md) · [Recovery walkthrough](docs/recovery.md) · [Security](SECURITY.md)

## Why

| Problem | AgentTrace |
|---------|------------|
| Opaque agent execution | Tree + timeline spans (`model` / `tool` / `workflow` / `human` / `MCP`) |
| Hard-to-debug tool calls | Per-span I/O and diagnostics (failures, loops, bad params, context) |
| Hard-to-reproduce failures | SQLite history + **history replay** (copy I/O) vs **re-execute** (handler registry) |
| No regression evals | Golden JSON datasets; unknown assertion types **fail**, they do not pass |

Compared with Langfuse / Phoenix / LangSmith: smaller default deploy (SQLite), explicit **skill I/O debug**, and decorator / adapter integration instead of a hosted suite. Honest gaps: [LIMITATIONS.md](docs/LIMITATIONS.md).

## Install

Requires **Python 3.11+**. The UI extras need **Node 20**.

```bash
git clone https://github.com/czmir/AgentTrace.git
cd AgentTrace
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev,server,integrations]"
```

Windows: [`docs/windows.md`](docs/windows.md) and `scripts\quickstart.ps1`.

## Quick start

```bash
./scripts/quickstart.sh
```

Or manually:

```bash
export AGENTTRACE_DB=./data/traces.db
python examples/demo_agent.py
uvicorn backend.app.main:app --port 8765 &
cd frontend && npm ci && npm run dev
```

Open `http://127.0.0.1:4321`. Vite proxies `/api` to FastAPI `:8765`. After `npm run build`, FastAPI can also serve `frontend/dist` on `:8765`.

### Walk through a failed tool call

After quick start, open **Eval → Run LangGraph recovery**. An async LangGraph graph looks up a local order. An ID with spaces and mixed case fails; a registered handler normalizes the same input and re-runs the tool. The page links the failure, the recorded tree, and a golden eval of baseline vs fix. No model API key is required.

![LangGraph order recovery results](docs/screenshots/recovery-eval.png)

[Failure diagnosis](docs/screenshots/recovery-failure.png) · [History replay](docs/screenshots/recovery-history.png) · [Animated walkthrough](docs/screenshots/recovery-demo.gif) · [Reproduce](docs/recovery.md)

![Trace list](docs/screenshots/trace-list.png)

![Trace detail — tree, timeline, diagnostics](docs/screenshots/trace-detail.png)

![UI walkthrough](docs/screenshots/demo-agenttrace.gif)

## Python SDK

```python
from agenttrace import TraceSession, trace_span
from agenttrace.core import SpanKind
from agenttrace.recorder import TraceRecorder

rec = TraceRecorder("./data/traces.db")

with TraceSession("my-agent", recorder=rec) as session:
    with session.span("plan", SpanKind.WORKFLOW) as span:
        span.output = {"step": "search"}
```

Async:

```python
async with TraceSession("async-agent", recorder=rec) as session:
    async with session.aspan("tool", SpanKind.TOOL):
        ...
```

- **Decorator:** `@trace_span("tool_name", kind=SpanKind.TOOL)` (sync and async)
- **Adapters:** `agenttrace.adapters` — LangGraph node wrapper, LangChain-style handler, OpenAI middleware, MCP wrapper
- **CLI:** `agenttrace list`, `agenttrace diagnose <id>`, `agenttrace replay <id>`, `agenttrace eval examples/eval/golden_v1.json --example`

## Features vs limits (v0.3.0)

**Included**

1. SDK — sessions, asyncio-safe parent/child spans, SQLite recorder, redaction, OTel mapping helper
2. UI — trace list, tree, timeline, diagnostics, context panel, eval trigger, history replay
3. Skill debug — load `SKILL.md`, JSON Schema validation, param checks
4. Replay — `ReplayController.replay_history` vs in-process `reexecute` (handler registry, version bind, side-effect limits, human confirm)
5. Eval — golden cases; unknown assertion types / invalid fields fail clearly
6. Data safety — API keys, `Authorization`, and secret-like fields redacted before persist

**Not included / by design**

- HTTP `/api/traces/{id}/replay` is **history-only**. The UI must not trigger tool side effects.
- No hosted SaaS, no multi-tenant auth. Local-first.
- OTLP helper maps spans to dicts; it does not ship a collector.
- Redaction is pattern + field-name based, not a DLP product.
- `examples/demo_agent.py` is a **deterministic mock** for tests. Real LangGraph lives in `examples/integrations/`. Without `OPENAI_API_KEY`, the live LLM test is **skipped**, not faked.

Full list: [docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## Docker Compose

```bash
docker compose up --build
```

UI `:4321` (nginx) reverse-proxies `/api` to the API container.

## Tests

```bash
ruff check agenttrace tests examples
cd frontend && npm ci && npm run build
pytest -q --tb=short
```

CI runs pytest (Playwright Chromium included) and a Compose smoke of the recovery demo. Optional live LLM tests run only when `OPENAI_API_KEY` is set on the workflow.

## License

MIT — see [LICENSE](LICENSE). Runtime dependencies keep their upstream licenses (`pyproject.toml`).
