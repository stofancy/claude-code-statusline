# Claude Code Statusline

[English](README.md) | **中文**

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)

Claude Code 的双行状态栏，显示会话成本、上下文使用率、缓存命中率和子代理统计。支持 Anthropic、DeepSeek、OpenAI、Gemini 等提供商。 [Claude Code](https://code.claude.com)

[安装与更新](#快速开始) · [刷新模型价格](#刷新模型价格) · [故障排除](#故障排除)

## 为什么需要这个工具

Claude Code 内置费用使用 Anthropic 美元定价。这个状态栏可按实际提供商估算费用，并在上下文压缩后继续累计会话 token。

- 直接解析 Claude Code **磁盘上的 JSONL transcript**，获取权威 token 计数
- 使用 **实际提供商定价表** 计算成本（按模型、按厂商发布币种）
- 将 **缓存命中率** 显示为标准的 0–100% 指标
- 检测并显示 **压缩次数**（TURNS 上的 `cN` 后缀）
- 估算 **下一轮重播令牌数**，在上下文溢出前发出预警
- 将 **子代理 transcript token**（来自 `subagents/agent-*.jsonl`）聚合到主会话
- 显示 **Claude 官方订阅用量**——即 `/usage` 命令背后的数据：5 小时/7 天滚动窗口及月度预算（Enterprise 美元消耗或 Team/Max credits）
- 在通过非 Anthropic 提供商运行时显示 **提供商余额 / 额度 / 配额**（DeepSeek ¥ 余额、OpenAI $ 额度、MiniMax 配额 %）

## 显示效果

```
DeepSeek-Flash │ LAST ¥0.012 │ TOTAL ¥1.01 │ NEXT 248k→150 [¥0.014]
CTX ▓▓░░░░░░ 24% │ IN 500k │ OUT 84k │ CACHE 96.296% 13M │ TURNS 47c2 │ TOOLS 63 │ AGENTS 2/1r
```

### 指标释义

| 字段 | 示例 | 含义 |
|------|------|------|
| `LAST` | `¥0.012` | 最近一次主会话 API 调用按标价估算的成本。优先读取 transcript，缺失时用 stdin 的 `current_usage`。 |
| `TOTAL` | `¥1.01` | 会话累计成本。直连 Anthropic 时优先用 Claude Code 提供的 `cost.total_cost_usd`。其他情况按记录的调用逐笔估算，包含子代理。 |
| `NEXT` | `248k→150 [¥0.014]` | 下一次 API 调用的预计上下文、输出 token 和成本。 |
| `CTX` | `24%` | 上下文窗口使用率估算。交叉检查 transcript 中的近期用量和 stdin 快照。 |
| `IN` / `OUT` | `500k` / `84k` | 非缓存输入和输出的累计 token 数。缓存读写单独统计。 |
| `CACHE` | `96.296% 13M` | 缓存命中率和读取 token 数。命中率为 `cache_read / (input + cache_read + cache_write)`。 |
| `TURNS` | `47c2` | 主会话中用户发出的文本消息轮次。`c2` 表示压缩了两次。 |
| `TOOLS` | `63` | 已配置 hook 记录的工具调用次数。 |
| `AGENTS` | `2/1r` | 启动的子代理总数。示例中还有一个在运行。 |

## 官方订阅用量

使用 Claude.ai 订阅账户登录 Claude Code 后，第一行可显示官方用量窗口和月度预算。

```
… │ 5H 24% 4h57m │ 7D 81% 5d14h │ MO 8.18k/25k 33%    Pro / Max / Team
… │ MO $85.10/$250 34%                                 Enterprise
```

| 字段 | 含义 |
|------|------|
| `5H` | 5 小时滚动窗口利用率（%）+ 重置倒计时 |
| `7D` | 7 天（每周）窗口利用率（%）+ 重置倒计时 |
| `MO` | 月度超额预算。**Enterprise** → 美元消耗 `$已用/$上限`；**Team / Max / Pro** → credits `已用/上限` |

自动识别两种订阅形态：

- **窗口 / credits 型**（Pro、Max、Team）：显示 5H + 7D 滚动窗口及重置倒计时；若启用超额用量，再显示月度 credits 预算。
- **Enterprise（按席位）**：滚动窗口不适用（API 返回 `null`），仅显示月度**美元**预算。

各时间窗口优先读取 stdin 的 `rate_limits`。OAuth 端点 `GET /api/oauth/usage` 补充缺失的窗口和月度预算。磁盘缓存位于 `~/.claude/statusline/usage_cache.json`，默认有效五分钟。刷新请求超时为四秒，失败时沿用已有结果。OAuth token 依次从 `CLAUDE_CODE_OAUTH_TOKEN`、Claude Code 凭证文件和 macOS 钥匙串读取。

设置 `CCS_USAGE_API=0` 可关闭订阅用量 API 请求，stdin 提供的窗口仍会显示。

## 提供商余额 / 额度

当前模型属于**非 Anthropic 提供商**时（通常是代理模式），官方用量段会被 `BAL` 段替换，显示该提供商的剩余余额、额度或配额：

```
… │ BAL ¥110.00          DeepSeek（货币余额）
… │ BAL $4.90            OpenAI（剩余额度）
… │ BAL general 97%      MiniMax（配额 %，按健康度着色）
```

| 提供商 | 数据来源 | 凭证 |
|--------|----------|------|
| DeepSeek | `GET /user/balance`（官方） | `DEEPSEEK_API_KEY` |
| OpenAI | `GET /dashboard/billing/credit_grants`（未公开） | `OPENAI_SESSION_KEY`（浏览器会话 key） |
| MiniMax | `GET /v1/token_plan/remains`（配额） | `MINIMAX_API_KEY`，或自动从 `~/.minimaxi/credentials.json` / `mmx` CLI 状态发现 |
| 智谱 | `GET /api/monitor/usage/quota/limit` | `ZHIPU_API_KEY` |
| Anthropic | 委托给上文「官方订阅用量」 | — |

状态行从模型 ID 解析提供商。支持的代理配置通过 `ANTHROPIC_DEFAULT_*_MODEL_NAME` 指定实际模型名。余额响应会缓存到磁盘。

设 `CCS_BALANCE_API=0` 关闭全部余额网络请求；`CCS_BALANCE_TTL` 调整缓存刷新间隔（秒，最低 `180`，默认 `300`）。

## 快速开始

### macOS、Linux 和 WSL

```bash
git clone https://github.com/stofancy/claude-code-statusline.git
cd claude-code-statusline
bash install.sh
```

将脚本打印的配置合并到 `~/.claude/settings.json`。 [配置示例](examples/settings.json)

### Windows 原生环境（PowerShell 7+）

```powershell
git clone https://github.com/stofancy/claude-code-statusline.git
cd claude-code-statusline
pwsh -File install.ps1
```

PowerShell 安装脚本会将 hook 和状态行配置合并到 `~/.claude/settings.json`。两个安装脚本都使用 `~/.claude/statusline/venv`，首次配置后重启 Claude Code。

### 更新本地克隆

在安装时使用的仓库目录快进分支，然后更新 Python 依赖。可编辑安装会直接读取该目录下的源码。

```bash
git pull --ff-only
"$HOME/.claude/statusline/venv/bin/python" -m pip install -e .
```

```powershell
git pull --ff-only
& "$HOME/.claude/statusline/venv/Scripts/python.exe" -m pip install -e .
```

### 通过 pip 安装

```bash
pip install git+https://github.com/stofancy/claude-code-statusline.git
```

将[配置示例](examples/settings.json)合并到 `~/.claude/settings.json`，让其中的命令指向你安装的入口，然后重启 Claude Code。

## Codex 支持

Codex 支持内置 footer status line，可通过 `/statusline` 或
`~/.codex/config.toml` 中的 `status_line = [...]` 配置；但它目前不暴露
Claude Code 那种 `statusLine.command` 自定义命令协议。因此第三方命令不能在
每次 TUI tick 时直接替换 Codex 底部状态栏。

本项目为 Codex 提供的是 **伪 statusline**：作为 Codex `Stop` hook 运行，
在每次回答结束后追加两行 ANSI 状态快照，渲染风格复用 Claude Code 版本。
数据来自 Codex 本地 `~/.codex/sessions` 下的 rollout JSONL，优先使用权威的
`event_msg` / `token_count` 记录，包括 `total_token_usage`、
`last_token_usage`、`model_context_window` 和 `rate_limits`。

安装 Codex hook helper：

```bash
bash install-codex.sh
```

Windows PowerShell 7+：

```powershell
pwsh -File install-codex.ps1
```

安装脚本会在 `~/.codex/statusline/venv` 创建虚拟环境（如果设置了
`CODEX_HOME`，则使用 `$CODEX_HOME/statusline/venv`），以 editable 模式安装本包，
验证 Codex 相关模块，并自动把 `Stop` hook 写入 `~/.codex/config.toml`。
重复运行安装脚本是幂等的，不会追加重复 hook。

安装后可手动测试：

```bash
codex-statusline --plain
```

安装脚本写入的配置等价于：

```toml
[[hooks.Stop]]

[[hooks.Stop.hooks]]
type = "command"
command = 'codex-statusline'
timeout = 10
```

实际生成的命令会使用 Codex statusline venv 里的完整 Python 路径，例如：

```toml
command = '"/path/to/python" -m ccs.codex_statusline'
```

安装后重启 Codex；如果 Codex 提示需要信任新 hook，在 TUI 里用 `/hooks` 审核并信任。

## 环境要求

- Python 3.11+
- `pyyaml` 和 `rapidfuzz`（随包安装）
- SQLite3（标准库自带）

## 定价

### 刷新模型价格

状态行运行时，本地缓存达到 24 小时后会启动后台进程，从 [models.dev](https://models.dev/) 同步模型原厂价。状态行从 `~/.claude/statusline/models_dev.json` 读取价目，刷新期间继续显示。

需要立即更新时，按安装环境执行。

```bash
"$HOME/.claude/statusline/venv/bin/python" -m ccs.catalog --force
```

```powershell
& "$HOME/.claude/statusline/venv/Scripts/python.exe" -m ccs.catalog --force
```

通过 pip 安装时，使用当初安装包的 Python。只安装了 Codex hook 时，可以用它的虚拟环境执行同一模块，两者共用价格缓存。

`models: updated` 表示刷新成功，命令会同时显示目录条目数。`models: failed` 表示刷新失败，已有缓存会保留。状态行下次刷新时会读取新缓存。设置 `CCS_PRICING_API=0` 可只使用 YAML 价目。

### 每次调用采用的价格

1. `~/.claude/statusline/pricing.yaml` 覆盖对应的内置条目，只需写要覆盖的模型。
2. 内置表里的原生币种、峰谷或显式分档条目优先用于相应模型。
3. models.dev 缓存提供普通美元价。[内置价目表](src/ccs/pricing.yaml) 中的普通美元条目用于离线兜底。

模型匹配依次检查 `patterns` 显式规则、原始和归一化 ID、带版本约束的模糊匹配。设置 `CCS_DEBUG=1` 可记录未匹配、使用默认价格的模型 ID。

上下文分档以每次请求的 token 数为准，包含缓存读写。峰谷价按每次调用的时间选择。所有模型都有人民币价时显示 `¥`，有模型需要美元价时整行显示 `$`。各模型使用对应币种的已发布价目。

## 架构

```
                        ┌─ Stop hook ───────────────────┐
                        ├─ PostToolUse ─── ccs-tracker ──┤
                        ├─ SubagentStart ── (hook events) ├── SQLite
                        └─ SubagentStop ─────────────────┘  (tool calls, subagent events)

Claude Code statusline tick (every 15s) → ccs-statusline
  ├── stdin JSON ─── model, cost, context_window, transcript_path
  ├── JSONL transcript ─── parse message.usage entries → dedup → per-model aggregation
  ├── subagents/agent-*.jsonl ─── aggregate subagent token usage
  ├── /api/oauth/usage ─── official subscription usage (disk-cached, 5min TTL)
  ├── provider balance API ─── cached balance or quota
  ├── pricing ─── models.dev catalog + YAML rules
  ├── SQLite ─── write parsed values to sessions + model_usage tables
  └── stdout ─── 2-line ANSI text
```

### 模块

| 文件 | CLI 入口 | 用途 |
|------|-----------|---------|
| `statusline.py` | `ccs-statusline` | 编排：stdin → transcript → DB → 渲染 |
| `tracker.py` | `ccs-tracker` | Hook 事件收集器 → 持久化到 SQLite |
| `db.py` | — | SQLite 模式（4 张表）、直接写入、CRUD、清理 |
| `cost.py` | — | 多提供商定价、按模型成本加总、模型 ID 解析 |
| `transcript.py` | — | JSONL 解析、去重、token 统计、子代理聚合、重播估算 |
| `usage.py` | — | 官方 `/api/oauth/usage` 客户端：token 发现、磁盘缓存请求、两种订阅形态归一化 |
| `balance.py` | — | 多提供商余额/额度/配额客户端（DeepSeek、OpenAI、MiniMax），含代理模式模型解析 |
| `i18n.py` | — | 渲染标签的极简本地化层（`CCS_LANG`、`locales/*.yaml`） |
| `renderer.py` | — | 256 色条、token 格式化、双行布局 |
| `util.py` | — | 共享 stdin JSON 读取器 |
| `pricing.yaml` | — | 可配置的提供商定价表 |
| `catalog.py` | — | models.dev 价格目录（后台刷新） |

### Token 统计原理

状态栏从 JSONL transcript 读取用量记录，每个 `message.id` 保留最后一条。非缓存输入、输出、缓存读和缓存写分别累计。主会话轮次排除工具回传、子代理通知和自动生成的压缩摘要。`compact_boundary` 单独计入压缩次数。

### 子代理聚合方式

Claude Code 将子代理的 API 调用存储在 `subagents/agent-*.jsonl` 文件中（位于主 transcript 所在的同一会话目录）。这些文件使用相同的 JSONL 格式，并以相同方式解析。

子代理通常使用不同的模型（例如子代理使用 `deepseek-v4-flash`，主会话使用 `deepseek-v4-pro`）。每个模型的 token 被独立追踪并按各自费率定价——混合模型会话产生准确的累计成本。

## 配置

### Hook 事件

| Hook | 用途 |
|------|---------|
| `Stop` | 更新会话记录 |
| `PostToolUse` | 统计工具调用次数 |
| `PostToolUseFailure` | 统计失败的工具调用次数 |
| `SubagentStart` | 追踪子代理启动 |
| `SubagentStop` | 追踪子代理完成 |

### 环境变量

| 变量 | 用途 |
|----------|---------|
| `CCS_DEBUG=1` | 将原始 hook 数据写入 `~/.claude/statusline/debug.log` |
| `CCS_USAGE_API=0` | 关闭官方 `/api/oauth/usage` 查询（Pro/Max 的 stdin 5H/7D 窗口仍显示） |
| `CCS_USAGE_TTL` | 官方用量缓存刷新间隔（秒，最低 `180`，默认 `300`） |
| `CCS_PRICING_API` | `0` 关闭 models.dev 价格目录 |
| `CLAUDE_CODE_OAUTH_TOKEN` | 显式提供 OAuth token；否则自动从凭证文件 / 钥匙串读取 |
| `CCS_BALANCE_API=0` | 关闭提供商余额/额度/配额查询 |
| `CCS_BALANCE_TTL` | 提供商余额缓存刷新间隔（秒，最低 `180`，默认 `300`） |
| `DEEPSEEK_API_KEY` / `OPENAI_SESSION_KEY` / `MINIMAX_API_KEY` / `ZHIPU_API_KEY` | `BAL` 余额段的提供商凭证 |
| `CCS_LANG` | 界面语言——`en`（默认）或 `zh`；未设时回落到 `$LANG`/`$LC_ALL` |

## 数据库

会话和 hook 统计保存在 `~/.claude/statusline/usage.db`（SQLite，WAL 模式）。

| 表 | 内容 |
|-------|----------|
| `sessions` | 会话元数据、累计 token 计数器、轮次计数、工具/子代理计数器 |
| `model_usage` | 按 `(session_id, model_id)` 细分的 token 数据，用于精确成本计算 |
| `tool_calls` | 每轮工具调用记录 |
| `subagent_events` | 子代理启动/停止事件 |

## 故障排除

| 现象 | 解决方法 |
|---------|-----|
| 更新后状态行未显示 | 检查 `~/.claude/settings.json` 里的 `statusLine.command` 路径，并[更新该环境的依赖](#更新本地克隆)。 |
| 新模型的价格异常 | [刷新价格目录](#刷新模型价格)，检查本地 YAML 覆盖项，并用 `CCS_DEBUG=1` 查看模型匹配情况。 |
| `models: failed` | 检查能否访问 `https://models.dev/api.json`，然后重试刷新命令。 |
| 会话启动时 `NEXT` 显示 `-` | 等待首次 API 响应，状态栏收到上下文用量后即可估算。 |
| `TOTAL` 与提供商账单不同 | 确认数字来自 Claude Code 累计金额还是按标价估算。账户折扣和代理价格会影响实际账单。 |

## 兼容性

- Linux（x86_64、aarch64）
- macOS（Apple Silicon、Intel）
- Windows（PowerShell 7+ 或 WSL2，使用支持 ANSI 的终端）


## 许可证

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)
