---
name: tradingagents-install
description: "TradingAgents (TauricResearch) is installed locally on this machine — repo path, env manager, Windows-specific gotcha, and skill location."
metadata: 
  node_type: memory
  type: project
  originSessionId: 959fcc74-cf64-46ed-95c6-045c7455cbf5
---

TauricResearch/TradingAgents is installed at `C:\Users\fuyuh\projects\TradingAgents`, managed with **uv** (not conda — official docs say conda but uv is what's installed here). Python 3.12 venv in `.venv`.

A Claude Code skill wrapper lives at `C:\Users\fuyuh\.claude\skills\tradingagents\SKILL.md` — invoke via `/tradingagents`. The skill documents CLI / env-var / Python-API usage.

**API keys**: `.env` was copied from `.env.example` but is **empty** — user must fill at least one `*_API_KEY` (OPENAI / ANTHROPIC / GOOGLE / DEEPSEEK / ZHIPU_CN / etc.) before any run.

**Why uv (Windows gotcha — important)**: `uv sync --frozen` fails on this box because the committed `uv.lock` pins `cffi==1.17.0rc1` (RC, no Windows wheel) — pulled in transitively via `zstandard ← langsmith ← langchain-core`. Building from source needs MSVC C++ Build Tools, which aren't installed. Dropping `--frozen` AND pinning Python 3.12 (uv defaulted to 3.13, also no wheel) makes uv pick a stable `cffi` with a wheel. So the working command is:

```powershell
uv sync --python 3.12   # NOT --frozen, and NOT default Python (3.13)
```

**How to apply**: When the user asks to update TradingAgents or reinstall, use `git pull && uv sync --python 3.12` (no `--frozen`). If they later install Visual Studio Build Tools, `--frozen` may start working — try it then before falling back.

Related: [[tradingagents-providers]] (when written, will list which providers user actually uses).
