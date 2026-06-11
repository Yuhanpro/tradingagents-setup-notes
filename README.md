# TradingAgents Setup Notes (2026-06-11)

把 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) 装到 Windows 上，并包装成 Claude Code skill 的全过程笔记。

> 这个 repo 是 **个人安装/配置记录**，不是 TradingAgents 本身。原始项目请去上游。

## 目录

- [`PLAN.md`](./PLAN.md) — 今天的任务清单和决策点
- [`SUMMARY.md`](./SUMMARY.md) — 装机过程、踩坑、最终配置
- [`skill/SKILL.md`](./skill/SKILL.md) — Claude Code skill 壳，放到 `~/.claude/skills/tradingagents/` 即可触发 `/tradingagents`
- [`memory/`](./memory/) — Claude Code 持久 memory 笔记
  - [`tradingagents-install.md`](./memory/tradingagents-install.md) — Windows 装机踩坑（uv + Python 3.12 选择原因）
  - [`MEMORY.md`](./memory/MEMORY.md) — memory 索引

## 在新机器上复现

```powershell
# 1. 装 uv
winget install astral-sh.uv

# 2. 克隆 TradingAgents（上游）
git clone https://github.com/TauricResearch/TradingAgents.git C:\Users\<you>\projects\TradingAgents
cd C:\Users\<you>\projects\TradingAgents

# 3. 同步依赖（重点：--python 3.12，不要 --frozen）
uv sync --python 3.12

# 4. 配 .env
copy .env.example .env
# 编辑 .env：填 DEEPSEEK_API_KEY=... 并启用末尾的 TRADINGAGENTS_* 行（见 SUMMARY.md）

# 5. 拷贝 skill
mkdir C:\Users\<you>\.claude\skills\tradingagents
copy skill\SKILL.md C:\Users\<you>\.claude\skills\tradingagents\

# 6. 跑起来
uv run tradingagents
```

⚠️ `.env` 里有 API key，**永远不要 commit**。本 repo 的 `.gitignore` 已加保护。

## 选型记录

- **Python 环境**：选 `uv` 而不是 conda — 仓库自带 `uv.lock`，且 uv 比 conda 轻量得多
- **Python 版本**：必须 3.12，不要 3.13 — `cffi` / `zstandard` 在 3.13 上需要 MSVC 编译
- **`uv sync --frozen` 失败的原因**：lock 文件锁了 `cffi==1.17.0rc1`（RC 版本无 wheel），所以不能用 `--frozen`，让 uv 自己挑稳定版本
- **LLM provider**：DeepSeek — TradingAgents 原生支持、国内价格便宜、不用伪装 OpenAI 协议
- **不用方舟 coding plan key**：coding plan 是订阅型配额，绑定 Anthropic 协议路径，给 TradingAgents 这种 multi-agent 跑非编程场景容易踩条款

## 不解决的问题（待后续）

- **yfinance 拉数据被 Yahoo 限流 429** — 国内 IP 出口常见问题。当时通过换 ticker 到港股/A股（`.HK`/`.SS`/`.SZ`）规避。彻底解决要走代理或换数据源。
