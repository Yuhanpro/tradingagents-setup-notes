# 今日 Plan — 2026-06-11

## 目标

把 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) 装到本地 Windows，并包装成 Claude Code 可触发的 skill。

## 任务清单

| # | 任务 | 状态 | 备注 |
|---|---|---|---|
| 1 | 决定环境管理方案 | ✅ | 选 uv（原方案 conda，本机未装） |
| 2 | 安装 uv | ✅ | `winget install astral-sh.uv` |
| 3 | 克隆 TradingAgents 仓库 | ✅ | `C:\Users\fuyuh\projects\TradingAgents` |
| 4 | uv 同步依赖 | ✅ | 改用 `--python 3.12` 不带 `--frozen` |
| 5 | 配置 `.env` 模板 | ✅ | 加 DeepSeek 默认块 |
| 6 | 创建 Claude Code skill 壳 | ✅ | `~/.claude/skills/tradingagents/SKILL.md` |
| 7 | 验证 CLI 可启动 | ✅ | `uv run tradingagents --help` |
| 8 | 选择 LLM provider | ✅ | DeepSeek（拒绝方舟 coding plan，原因见 SUMMARY） |
| 9 | 实际跑一票分析 | 🟡 | yfinance 被 Yahoo 限流 429，未跑完 |
| 10 | 把今天成果上传 GitHub | 🚧 | 本 repo 即产物 |

## 决策点

### D1: 环境管理 — conda vs uv vs Docker
- **conda**：官方推荐，但本机没装，~500MB
- **uv**：仓库自带 `uv.lock`，winget 几秒装好，~30MB
- **Docker**：本机没装，Docker Desktop GB 级
- **决定：uv** ✅

### D2: Python 版本 — 3.13 vs 3.12
- **3.13**：uv 默认拉，但 `cffi==1.17.0rc1` 和 `zstandard` 没 wheel，要 MSVC 编译
- **3.12**：稳定，wheel 全
- **决定：3.12** ✅

### D3: LLM provider — 方舟 coding plan vs DeepSeek
- **方舟 coding plan**：用户已有，但绑定 Anthropic 协议路径 + 配额限"代码场景"，给金融分析跑大概率违反条款
- **DeepSeek**：TradingAgents 原生支持，国内便宜，`.env` 一行搞定
- **决定：DeepSeek 跑 TradingAgents，方舟 key 留给 Claude Code** ✅

### D4: yfinance 429 限流的应对
- 网络通的，HTTP 429 = Yahoo IP 限流
- **方案 A**：等 15-30 分钟
- **方案 B**：走代理（HTTPS_PROXY 环境变量）
- **方案 C**：换 ticker 到港股/A股（`.HK`/`.SS`/`.SZ`）
- **决定：先试 C** 🟡（用户选 C，但本次会话未确认成功跑完一次）

## 后续 TODO

- [ ] 实际跑一次完整分析（建议先用 `0700.HK` 腾讯试）
- [ ] 跑完后把 `~/.tradingagents/memory/trading_memory.md` 备份逻辑想清楚
- [ ] 如 Yahoo 长期限流，研究换数据源（Alpha Vantage / Tushare）
- [ ] V4 模型对比：跑两次同 ticker，分别用 `deepseek-reasoner`(V3.2) 和 `deepseek-v4-pro`，比成本和质量
