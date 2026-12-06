# AGENTS.md

本项目为 Claude Code 提供双行 ANSI 状态栏，也为 Codex 提供由 `Stop` hook 输出的会话快照。两条链路各自解析宿主的会话记录，共用定价和渲染代码。

## 开发和测试

在虚拟环境中安装项目和依赖。运行测试需要在同一环境中安装 `pytest`。

```bash
python -m pip install -e .
python -m pytest tests/
```

- `tests/test_e2e.py` 在隔离的用户目录和冻结时间下运行 Claude Code 状态栏，逐字节比较 `tests/e2e/<场景>/expected.ansi`。场景从 `stdin.json` 读取输入，可选的 `transcript.jsonl`、子代理转录本、`home/` 和 `env.json` 用于补充数据。
- `tests/test_pricing.py` 通过 `fmt_last_cost()` 和 `fmt_cost_multi()` 验证计价。转录本、Codex、价格目录、余额和订阅用量也通过各自的公开入口测试。
- 仅在预期输出变化时运行 `CCS_UPDATE_GOLDEN=1 python -m pytest tests/test_e2e.py`。逐项核对快照差异，在提交说明中解释变化。

## Claude Code

| 入口 | 调用方式 |
| --- | --- |
| `ccs-statusline` / `python -m ccs.statusline` | `statusLine.command` 通过 stdin 传入会话 JSON，命令输出双行 ANSI 状态栏 |
| `ccs-tracker` / `python -m ccs.tracker --event <事件>` | Claude Code hooks 通过 stdin 传入事件，命令写入会话、工具调用或子代理事件 |

### 配置和目录

- 配置位于 `~/.claude/settings.json`。[`install.sh`](install.sh) 打印待合并的配置，[`install.ps1`](install.ps1) 合并配置。两者都使用 `~/.claude/statusline/venv`。Hook 配置可参考 [`examples/settings.json`](examples/settings.json)。
- `statusline.py` 读取 stdin 的 `transcript_path`。Claude Code 的转录本通常位于 `~/.claude/projects/<项目>/<会话 ID>.jsonl`。子代理转录本位于主文件同级的 `<会话 ID>/subagents/agent-*.jsonl`。
- `db.py` 使用 `~/.claude/statusline/usage.db`（SQLite WAL）。`sessions` 和 `model_usage` 存转录本解析出的累计值，`tool_calls` 和 `subagent_events` 存 hook 事件。会话按 `session_id` 记录，`conversation_id` 用于查询聚合。日常刷新调用链会更新这些记录，`cleanup_stale()` 是单独的清理函数。
- `usage.py` 查询 Claude 的 `/api/oauth/usage`。5H 和 7D 窗口优先取 stdin 的 `rate_limits`，API 补充缺失窗口和月度预算。响应保存在 `~/.claude/statusline/usage_cache.json`，默认缓存五分钟。`CCS_USAGE_API=0` 关闭订阅用量请求。凭证按 `CLAUDE_CODE_OAUTH_TOKEN`、`~/.claude/.credentials.json`、macOS 钥匙串的顺序查找。
- `balance.py` 查询支持的第三方提供商余额或额度，缓存位于 `~/.claude/statusline/balance_cache.json`。`CCS_BALANCE_API=0` 关闭余额请求。`CCS_DEBUG=1` 会写入 `~/.claude/statusline/debug.log`。

### 轮次和用量

- `transcript.py` 从 `message.usage` 读取用量。同一个 `message.id` 保留最后一条，用于合并流式分块和多工具调用的拆分记录。不同调用各自计数。
- `count_turns()` 统计主转录本里的真人文本消息。优先检查 `origin.kind == "human"`，旧记录再根据 `isMeta`、文本内容和命令回显前缀过滤。排除工具回传、子代理通知和带 `isCompactSummary` 的压缩摘要。主转录本尚无用量记录时也使用同一轮次规则。
- 子代理的 token 和逐调用数据并入主会话。主会话的轮次和上下文长度保持独立。`cN` 汇总解析到的主会话和子代理 `system/compact_boundary` 事件。
- `statusline.py` 用近期主会话用量和 stdin 快照交叉检查 `CTX`。`NEXT` 用最近上下文增长估算下一次调用。`renderer.py` 将缓存命中率计算为 `cache_read / (input + cache_read + cache_write)`，将订阅用量或余额放在第一行末尾。
- 直连 Anthropic 且 stdin 提供正数 `cost.total_cost_usd` 时，`TOTAL` 使用该值。其他情况按转录本逐次计价，缺少逐调用数据时回退到 SQLite 的按模型累计值。`LAST` 用主转录本最后一次主线程调用，缺失时用 stdin 的 `current_usage`。

## Codex

- `codex-statusline` / `python -m ccs.codex_statusline` 由 `Stop` hook 调用，返回包含两行快照的 `systemMessage` JSON。`--plain` 直接输出文本，`--no-color` 移除 ANSI 颜色。
- [`install-codex.sh`](install-codex.sh) 和 [`install-codex.ps1`](install-codex.ps1) 在 `$CODEX_HOME/statusline/venv` 安装包，在 `$CODEX_HOME/config.toml` 注册 hook。`CODEX_HOME` 未设置时使用 `~/.codex`。
- `codex_statusline.py` 优先用位置参数指定的 rollout 文件，其次用 hook 传入的 `transcript_path`。二者缺失时，`codex_transcript.py` 在 `--sessions-dir` 或默认的 `$CODEX_HOME/sessions` 下查找最近更新的 `rollout-*.jsonl`。
- `TURNS` 每遇到一条 `turn_context` 加一，`event_msg.payload.type` 包含 `compact` 时增加压缩计数。累计和最近用量优先取 `event_msg/token_count` 的快照，缺少快照时从响应记录的用量去重汇总。限额来自 `token_count` 的 `rate_limits`。缓存命中 token 从输入总量中扣除后计入缓存读取。Codex 快照直接从 rollout 计算。

## 共用价格目录

- 两条入口共用 `catalog.py`、`cost.py` 和 `renderer.py`。手工价目覆盖位于 `~/.claude/statusline/pricing.yaml`，models.dev 原厂美元价缓存位于 `~/.claude/statusline/models_dev.json`，内置价目位于 [`src/ccs/pricing.yaml`](src/ccs/pricing.yaml)。
- `catalog.py` 在缓存缺失或满 24 小时时启动后台刷新，支持 ETag 和一小时失败退避。用状态栏虚拟环境的 Python 执行 `python -m ccs.catalog --force` 可立即刷新。`CCS_PRICING_API=0` 关闭自动同步并停用目录缓存。
- 模型匹配依次使用 `patterns`、精确候选链和受版本约束的模糊匹配。对同一个候选 ID，用户 YAML 覆盖和带 `prices`、`tide`、`tiers` 的内置条目优先，其次是 models.dev 缓存，再是普通内置价。
- 分档计价使用单次调用的输入、缓存读、缓存写之和。峰谷使用调用时间。Anthropic 1 小时写缓存用量来自 `usage.cache_creation.ephemeral_1h_input_tokens`，默认使用输入价的两倍。会话中所有模型都有人民币价时显示人民币，其余会话使用各模型的美元价。
