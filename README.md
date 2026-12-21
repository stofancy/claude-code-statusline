# Claude Code Statusline

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)

[**English**](README.md) | [中文](README.zh.md)

A two-line statusline for Claude Code with session costs, context usage, cache hit rate and subagent totals. It supports Anthropic and third-party providers such as DeepSeek, OpenAI and Gemini. [Claude Code](https://code.claude.com)

[Install or update](#quick-start) · [Refresh model prices](#refresh-model-prices) · [Troubleshooting](#troubleshooting)

## Why

Claude Code's built-in cost uses Anthropic USD prices. This statusline can estimate costs for requests routed to other providers and keep session token totals across context compactions.

- Parses Claude Code's **on-disk JSONL transcript** directly for authoritative token counts
- Calculates cost using **actual provider pricing tables** (per model, in the vendor's own currency)
- Shows **cache hit rate** as a proper 0–100% metric
- Detects and displays **compaction count** (`cN` suffix on turns)
- Estimates **next-turn replay tokens** to warn before context overflow
- Aggregates **subagent transcript tokens** (from `subagents/agent-*.jsonl`) into main session
- Displays **official Claude subscription usage** — the same data behind `/usage`: 5h/7d rolling windows and the monthly budget (Enterprise USD spend or Team/Max credits)
- Shows **provider balance / credits / quota** when running through a non-Anthropic provider (DeepSeek ¥ balance, OpenAI $ credits, MiniMax quota %)

## Display

```
DeepSeek-Flash │ LAST ¥0.012 │ TOTAL ¥1.01 │ NEXT 248k→150 [¥0.014]
CTX ▓▓░░░░░░ 24% │ IN 500k │ OUT 84k │ CACHE 96.296% 13M │ TURNS 47c2 │ TOOLS 63 │ AGENTS 2/1r
```

### Metrics Reference

| Field | Example | Meaning |
|-------|---------|---------|
| `LAST` | `¥0.012` | List-price estimate for the latest main-session API call. Uses transcript data when available, with stdin `current_usage` as a fallback. |
| `TOTAL` | `¥1.01` | Session cost. Direct Anthropic sessions use Claude Code's `cost.total_cost_usd` when available. Other sessions use list-price estimates from the recorded calls, including subagents. |
| `NEXT` | `248k→150 [¥0.014]` | Estimated context size, output tokens and cost for the next API call. |
| `CTX` | `24%` | Estimated share of the context window in use. The statusline cross-checks recent transcript usage against the stdin snapshot. |
| `IN` / `OUT` | `500k` / `84k` | Total non-cache input and output tokens. Cache writes and reads are tracked separately from `IN`. |
| `CACHE` | `96.296% 13M` | Cache hit rate and cache-read tokens. The rate is `cache_read / (input + cache_read + cache_write)`. |
| `TURNS` | `47c2` | Human text turns in the main session. The `c2` suffix records two compactions. |
| `TOOLS` | `63` | Tool calls recorded by the configured hooks. |
| `AGENTS` | `2/1r` | Total subagents started, with one still running in this example. |

## Official Subscription Usage

When you sign in to Claude Code with a Claude.ai subscription, the first row can show the official usage windows and monthly budget:

```
… │ 5H 24% 4h57m │ 7D 81% 5d14h │ MO 8.18k/25k 33%    Pro / Max / Team
… │ MO $85.10/$250 34%                                 Enterprise
```

| Field | Meaning |
|-------|---------|
| `5H` | 5-hour rolling window utilisation (%) + reset countdown |
| `7D` | 7-day (weekly) window utilisation (%) + reset countdown |
| `MO` | Monthly extra-usage budget. **Enterprise** → USD spend `$used/$limit`; **Team / Max / Pro** → credits `used/limit` |

Two subscription shapes are auto-detected:

- **Window / credits plans** (Pro, Max, Team): show the 5H + 7D rolling windows with reset countdowns, plus the monthly credit budget when extra-usage is enabled.
- **Enterprise (seat-based)**: rolling windows don't apply (the API returns `null`); only the monthly **USD** budget is shown.

The statusline uses stdin `rate_limits` first for each window. The OAuth endpoint `GET /api/oauth/usage` supplies missing windows and the monthly budget. Its disk cache (`~/.claude/statusline/usage_cache.json`) has a default lifetime of five minutes. A refresh has a four-second timeout and falls back to the previous data when available. Token lookup starts with `CLAUDE_CODE_OAUTH_TOKEN`, then tries the Claude Code credentials file and the macOS keychain.

Set `CCS_USAGE_API=0` to disable the subscription API request. Windows provided through stdin still display.

## Provider Balance / Credits

When the active model belongs to a **non-Anthropic provider** (typically via proxy mode), the official-usage segment is replaced by a `BAL` segment showing that provider's remaining balance, credits, or quota:

```
… │ BAL ¥110.00          DeepSeek (monetary balance)
… │ BAL $4.90            OpenAI (remaining credit grant)
… │ BAL general 97%      MiniMax (quota %, health-coloured)
```

| Provider | Source | Auth |
|----------|--------|------|
| DeepSeek | `GET /user/balance` (official) | `DEEPSEEK_API_KEY` |
| OpenAI | `GET /dashboard/billing/credit_grants` (undocumented) | `OPENAI_SESSION_KEY` (browser session key) |
| MiniMax | `GET /v1/token_plan/remains` (quota) | `MINIMAX_API_KEY`, or auto-discovered from `~/.minimaxi/credentials.json` / `mmx` CLI state |
| Zhipu | `GET /api/monitor/usage/quota/limit` | `ZHIPU_API_KEY` |
| Anthropic | delegated to the Official Subscription Usage section above | — |

The provider is resolved from the model ID. In supported proxy configurations, `ANTHROPIC_DEFAULT_*_MODEL_NAME` supplies the underlying model name. Balance responses are cached on disk.

Set `CCS_BALANCE_API=0` to disable all balance network requests; `CCS_BALANCE_TTL` adjusts the cache refresh interval (seconds, min `180`, default `300`).

## Quick Start

### macOS / Linux / WSL

```bash
git clone https://github.com/stofancy/claude-code-statusline.git
cd claude-code-statusline
bash install.sh
```

Merge the printed configuration into `~/.claude/settings.json`. [Example settings](examples/settings.json)

### Windows (PowerShell 7+)

```powershell
git clone https://github.com/stofancy/claude-code-statusline.git
cd claude-code-statusline
pwsh -File install.ps1
```

The PowerShell installer merges the hooks and statusline into `~/.claude/settings.json`. Both installers use `~/.claude/statusline/venv`. Restart Claude Code after the initial setup.

### Update a local clone

From the checkout used by the installer, fast-forward the branch and update its Python dependencies. The editable install reads changes from that checkout.

```bash
git pull --ff-only
"$HOME/.claude/statusline/venv/bin/python" -m pip install -e .
```

```powershell
git pull --ff-only
& "$HOME/.claude/statusline/venv/Scripts/python.exe" -m pip install -e .
```

### Via pip

```bash
pip install git+https://github.com/stofancy/claude-code-statusline.git
```

Merge the [example settings](examples/settings.json) into `~/.claude/settings.json`, point the commands to the installed entry points, and restart Claude Code.

## Codex support

Codex supports a built-in footer status line, configured with `/statusline` or
`status_line = [...]` in `~/.codex/config.toml`, but it does not currently expose
Claude Code's custom `statusLine.command` protocol. That means a third-party
command cannot replace the live Codex footer on every TUI tick.

For Codex, this project provides a **faux statusline** command intended for a
Codex `Stop` hook. After each assistant turn, Codex runs the hook and appends a
two-line ANSI status snapshot using the same renderer style as the Claude Code
statusline. The data source is Codex's local rollout JSONL under
`~/.codex/sessions`, especially the authoritative `event_msg` / `token_count`
records (`total_token_usage`, `last_token_usage`, `model_context_window`, and
`rate_limits`).

Install the Codex hook helper:

```bash
bash install-codex.sh
```

On Windows PowerShell 7+:

```powershell
pwsh -File install-codex.ps1
```

The installer creates a venv at `~/.codex/statusline/venv` (or
`$CODEX_HOME/statusline/venv` when `CODEX_HOME` is set), installs this package
in editable mode, verifies the Codex modules, and adds the `Stop` hook to
`~/.codex/config.toml`. Re-running the installer is idempotent; it will not
append a duplicate hook.

Manual test after installation:

```bash
codex-statusline --plain
```

The installer writes a hook equivalent to this:

```toml
[[hooks.Stop]]

[[hooks.Stop.hooks]]
type = "command"
command = 'codex-statusline'
timeout = 10
```

The generated command uses the full Python path from the Codex statusline venv,
for example:

```toml
command = '"/path/to/python" -m ccs.codex_statusline'
```

Restart Codex after installation, then review and trust the new hook with
`/hooks` if Codex asks.


## Requirements

- Python 3.11+
- `pyyaml` and `rapidfuzz` (installed with the package)
- SQLite3 (stdlib)

## Pricing

### Refresh model prices

While the statusline runs, a background worker refreshes the publisher prices from [models.dev](https://models.dev/) when the local cache reaches 24 hours old. The statusline reads `~/.claude/statusline/models_dev.json` and continues rendering during the refresh.

To refresh immediately, run the command for your installation.

```bash
"$HOME/.claude/statusline/venv/bin/python" -m ccs.catalog --force
```

```powershell
& "$HOME/.claude/statusline/venv/Scripts/python.exe" -m ccs.catalog --force
```

For a pip installation, use the Python interpreter that installed the package. The Codex hook can use the same cache and its own installed Python.

`models: updated` confirms the refresh. The command also prints the number of cached entries. `models: failed` means the refresh failed and the previous cache, if present, is still available. The next statusline refresh reads the updated cache. Set `CCS_PRICING_API=0` to use YAML prices only.

### Prices used for each call

1. An entry in `~/.claude/statusline/pricing.yaml` overrides the corresponding bundled entry. You can put only the entries you want to override in this file.
2. Bundled entries with native currencies, peak/off-peak rules or explicit context tiers take priority for those models.
3. The models.dev cache supplies standard USD prices. Plain USD entries in the [bundled pricing table](src/ccs/pricing.yaml) are the offline fallback.

Model matching checks explicit `patterns` rules first, then tries the original ID and normalized variants, followed by a version-aware fuzzy match. Set `CCS_DEBUG=1` to log unmatched IDs that use fallback pricing.

Context tiers use the token count of each request, including cache reads and writes. Time-based prices use the call timestamp. The session displays `¥` when every model has a CNY price, or `$` when any model requires USD. Each model uses its published price in the session currency.

## Architecture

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

### Modules

| File | CLI Entry | Purpose |
|------|-----------|---------|
| `statusline.py` | `ccs-statusline` | Orchestration: stdin → transcript → DB → render |
| `tracker.py` | `ccs-tracker` | Hook event collector → persist to SQLite |
| `db.py` | — | SQLite schema (4 tables), direct write, CRUD, cleanup |
| `cost.py` | — | Multi-provider pricing, per-model cost summation, model ID resolution |
| `transcript.py` | — | JSONL parsing, dedup, token metrics, subagent aggregation, replay estimation |
| `usage.py` | — | Official `/api/oauth/usage` client: token discovery, disk-cached fetch, two-shape normalisation |
| `balance.py` | — | Multi-provider balance/credits/quota client (DeepSeek, OpenAI, MiniMax) with proxy-mode model resolution |
| `i18n.py` | — | Minimal localisation layer for renderer labels (`CCS_LANG`, `locales/*.yaml`) |
| `renderer.py` | — | 256-colour bars, token formatting, 2-line layout |
| `util.py` | — | Shared stdin JSON reader |
| `pricing.yaml` | — | Configurable provider pricing table |
| `catalog.py` | — | Daily models.dev price catalog (background refresh) |

### How Token Counting Works

The statusline reads usage records from the JSONL transcript and keeps the last record for each `message.id`. It keeps separate totals for uncached input, output, cache reads and cache writes. The main-session turn count excludes tool results, agent notifications and generated compaction summaries. Each `compact_boundary` contributes to the separate compaction count.

### How Subagents Are Aggregated

Claude Code stores subagent API calls in `subagents/agent-*.jsonl` files (under the same session directory as the main transcript). These files use the same JSONL format and are parsed identically.

Subagents often use a different model (e.g. `deepseek-v4-flash` for subagents vs `deepseek-v4-pro` for the main session). Each model's tokens are tracked independently and priced at its own rate — mixed-model sessions produce accurate cumulative costs.

## Configuration

### Hook Events

| Hook | Purpose |
|------|---------|
| `Stop` | Refreshes the session record |
| `PostToolUse` | Counts tool calls |
| `PostToolUseFailure` | Counts failed tool calls |
| `SubagentStart` | Tracks subagent spawn |
| `SubagentStop` | Tracks subagent completion |

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `CCS_DEBUG=1` | Write raw hook data to `~/.claude/statusline/debug.log` |
| `CCS_USAGE_API=0` | Disable the official `/api/oauth/usage` query (stdin 5H/7D windows still show) |
| `CCS_USAGE_TTL` | Official-usage cache refresh interval in seconds (min `180`, default `300`) |
| `CCS_PRICING_API` | `0` disables the models.dev price catalog |
| `CLAUDE_CODE_OAUTH_TOKEN` | Explicit OAuth token; otherwise read from credentials file / keychain |
| `CCS_BALANCE_API=0` | Disable provider balance/credits/quota queries |
| `CCS_BALANCE_TTL` | Provider-balance cache refresh interval in seconds (min `180`, default `300`) |
| `DEEPSEEK_API_KEY` / `OPENAI_SESSION_KEY` / `MINIMAX_API_KEY` / `ZHIPU_API_KEY` | Provider credentials for the `BAL` balance segment |
| `CCS_LANG` | UI language — `en` (default) or `zh`; falls back to `$LANG`/`$LC_ALL` |

## Database

Session and hook statistics are stored in `~/.claude/statusline/usage.db` (SQLite, WAL mode).

| Table | Contents |
|-------|----------|
| `sessions` | Session metadata, cumulative token counters, turn count, tool/subagent counters |
| `model_usage` | Per-model `(session_id, model_id)` token breakdown for accurate cost calculation |
| `tool_calls` | Per-turn tool call records |
| `subagent_events` | Subagent start/stop events |

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Statusline missing after an update | Check the `statusLine.command` path in `~/.claude/settings.json` and [update dependencies in that environment](#update-a-local-clone). |
| A new model has an unexpected price | [Refresh the price catalog](#refresh-model-prices), check for a local YAML override, and enable `CCS_DEBUG=1` to check model matching. |
| `models: failed` | Check connectivity to `https://models.dev/api.json` and rerun the refresh command. |
| `NEXT` displays `-` at startup | Wait for the first API response so there is context usage to estimate from. |
| `TOTAL` differs from a provider bill | Check whether the session uses Claude Code's total or a list-price estimate. Account discounts and proxy-specific pricing can affect the bill. |

## Compatibility

- Linux (x86_64, aarch64)
- macOS (Apple Silicon, Intel)
- Windows with PowerShell 7+ or WSL2, using an ANSI-capable terminal

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)
