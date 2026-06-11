# Summary — 2026-06-11

## 一句话

在 Windows 上用 uv 把 TradingAgents v0.2.5 装好，配 DeepSeek 作为 LLM provider，并包装成 Claude Code skill 可通过 `/tradingagents` 触发。

## 最终配置

| 项 | 值 |
|---|---|
| 仓库位置 | `C:\Users\fuyuh\projects\TradingAgents` |
| Python | 3.12（uv 管理，venv 在 `.venv`） |
| LLM provider | DeepSeek |
| Deep model | `deepseek-reasoner`（V3.2 思考版） |
| Quick model | `deepseek-chat`（V3.2 通用） |
| 输出语言 | 中文 |
| Temperature | 0.0 |
| Skill 位置 | `C:\Users\fuyuh\.claude\skills\tradingagents\SKILL.md` |
| 持久决策日志 | `C:\Users\fuyuh\.tradingagents\memory\trading_memory.md` |

## `.env` 关键配置（脱敏）

```dotenv
DEEPSEEK_API_KEY=<REDACTED>

TRADINGAGENTS_LLM_PROVIDER=deepseek
TRADINGAGENTS_DEEP_THINK_LLM=deepseek-reasoner
TRADINGAGENTS_QUICK_THINK_LLM=deepseek-chat
TRADINGAGENTS_OUTPUT_LANGUAGE=Chinese
TRADINGAGENTS_TEMPERATURE=0.0
```

## 启动命令

```powershell
cd C:\Users\fuyuh\projects\TradingAgents
uv run tradingagents
```

CLI 交互流程（provider/模型/语言已从 env 跳过）：
1. **Ticker** — 比如 `0700.HK`
2. **Date** — 默认今天
3. **Analysts** — 空格勾选，回车
4. **Research depth** — 选 1（最浅最快）

## 踩坑记录

### 坑 1：uv 默认 Python 3.13 + `--frozen` 失败
**症状**：
```
× Failed to download and build `zstandard==0.23.0`
╰─▶ Failed to build `cffi==1.17.0rc1`
distutils.errors.DistutilsPlatformError: Microsoft Visual C++ 14.0
or greater is required.
```

**原因**：仓库 `uv.lock` 锁了 RC 版本 `cffi==1.17.0rc1`，PyPI 上没有 Windows 预编译 wheel；同时 uv 默认装 Python 3.13，连其他依赖（如 `zstandard`）的 3.13 wheel 也不全。

**解决**：
```powershell
uv sync --python 3.12   # 不要 --frozen，让 uv 自己选有 wheel 的稳定版本
```

### 坑 2：winget 装完 PATH 没在当前 shell 生效
**症状**：装完 `uv` 或 `gh`，在同一个 PowerShell 里跑 `uv --version` 报"未识别的命令"。

**解决**：开新 PowerShell 窗口；或用全路径：
```
C:\Users\fuyuh\AppData\Local\Microsoft\WinGet\Packages\astral-sh.uv_Microsoft.Winget.Source_8wekyb3d8bbwe\uv.exe
```

### 坑 3：yfinance 被 Yahoo 限流（HTTP 429）
**症状**：CLI 卡在 "loading market data..."；`curl https://query1.finance.yahoo.com` 返回 `HTTP/1.1 429 Too Many Requests`。

**原因**：Yahoo 加强反爬，国内 IP 出口常被批量限流。

**解决**（按优先级）：
1. **换 ticker 到非美股**：`0700.HK`、`600519.SS` 等，Yahoo 对这些后端限流宽松
2. **走代理**：
   ```powershell
   $env:HTTPS_PROXY = "http://127.0.0.1:7890"  # Clash
   ```
3. **等 15-30 分钟自动解封**

### 坑 4：方舟 coding plan key 想给 TradingAgents 用 — 不推荐
- coding plan 是订阅型配额，主要走 Anthropic 协议，不是标准 OpenAI 兼容 API
- 即使能 hack 通，套餐"代码场景"条款下跑金融多智能体辩论易触发风控
- 结论：方舟 key 留给 Claude Code，TradingAgents 用 DeepSeek

## 选型理由速查

| 选择 | 拒绝的方案 | 主要原因 |
|---|---|---|
| uv | conda | 仓库自带 uv.lock，winget 一行装好 |
| Python 3.12 | Python 3.13 | 依赖 wheel 在 3.13 上不全 |
| DeepSeek | 方舟 coding plan | 原生支持、价格低、协议直通 |
| DeepSeek | OpenAI | 国内无墙、便宜得多 |
| 港股 ticker | 美股 ticker | 规避 Yahoo 限流 |

## 验证清单

- [x] `uv --version` 输出 `uv 0.11.20`
- [x] `uv run tradingagents --help` 显示 CLI 帮助
- [x] `.env` 里 `DEEPSEEK_API_KEY` 已填且 `TRADINGAGENTS_*` 默认块已启用
- [x] `~/.claude/skills/tradingagents/SKILL.md` 存在
- [ ] 实际跑完一次 ticker 分析 — **未完成**（被 yfinance 429 拦住，下次重试）
