# Herdr Agent Usage

> **Using the new Herdr (Herdr App + herdr-core)?** This plugin is for the terminal Herdr 0.9.x. In Herdr App, [herdr-mod-status-indicator](https://github.com/jermen/herdr-mod-status-indicator) collects usage on each agent host itself and shows it under every agent in the Agents list; it can also read this plugin's account-quota feed.

Session usage, quota, context and spending data for other Herdr plugins.
An original Python standard-library plugin with no UI, model calls or dependency
on another Herdr plugin. Requires Python 3.11+ and Herdr 0.9.1 on Linux or macOS.

![Usage rows under each agent in the Herdr sidebar](docs/sidebar.png)

*The second row under each agent is this plugin's snapshot as rendered by
[`jermen.status-indicator`](https://github.com/jermen/herdr-plugin-status-indicator):
quota, context, a per-token session's cost and subagents. A demo session with stand-in agents.*

## Install

```sh
herdr plugin install jermen/herdr-plugin-agent-usage --yes
herdr plugin action invoke configure --plugin jermen.agent-usage
```

`configure` runs `install.py --no-link` inside the installed checkout: it starts
the watcher and automatically wraps the existing Claude statusLine command.
Herdr starts the watcher by itself on later server starts. Reinstalling with
`herdr plugin install` updates the checkout in place.

For development, or to pass options such as `--timezone`, run the installer from
a clone instead: `herdr plugin uninstall jermen.agent-usage`, then
`python3 install.py --timezone Europe/Prague` links that clone as a local plugin.
The Claude wrapper moves to whichever checkout ran the installer last, keeping
its state; after going back to the installed plugin, run `configure` again.

The wrapper preserves the original command's output and settings,
with a full settings backup before the change. Re-running the installer keeps the
same wrapper and original command without adding another wrapper or backup.
`CLAUDE_CONFIG_DIR` selects a custom Claude profile; otherwise the installer uses
`~/.claude/settings.json`. The previous `--claude-statusline` flag remains accepted.

Use `--no-claude-statusline` to leave Claude settings untouched (including any
previously installed wrapper). Without the wrapper, tokens and calculated costs
still work, but context percentage, current quota and the native session-cost
estimate need statusLine input. In particular, spending alongside `ctx --` can
mean that the wrapper is missing. Run the normal installer to enable it.
After Claude's next response, allow one collection interval (normally 30 seconds)
for context to appear. Existing Claude sessions may need a restart to load the setting.
Nothing is installed into Codex, Kimi or Lumo Code. Herdr's normal integrations must report
agent session IDs; Lumo Code reports its own (see below).

Configuration: `~/.config/herdr/plugins/config/jermen.agent-usage/config.json`.
The installer only creates it if absent. State defaults to
`$XDG_STATE_HOME/herdr-agent-usage` or `~/.local/state/herdr-agent-usage`.
Each endpoint gets a subdirectory derived from its socket path. The optional
`report` key holds plan prices for the usage report (see below).

```sh
python3 usage.py path       # Prints the resolved snapshot.json path
python3 usage.py snapshot   # Reads the last snapshot, without collecting
python3 usage.py collect --config config.example.json --state-dir /tmp/usage-test
```

Run inside Herdr or pass `--socket /path/to/herdr.sock`. `start` returns immediately;
one watcher per endpoint is enforced by a lock. `collect` runs once. The watcher
exits when its socket disappears or is replaced. Failures retain the last complete
snapshot; check `generated_at`. No panes, titles, sidebar or terminal contents are
modified. Startup and agent events ensure the watcher starts.

## Sources and coverage

| Agent | Tokens | Current context | Limits | Token cost |
| --- | --- | --- | --- | --- |
| Claude Code | Session JSONL, deduplicated request/message IDs | Last input; statusLine adds capacity/percentage | Native statusLine, or optional OpenAI subscription quota through Codex/CLIProxyAPI credentials | Served model, input/output, cache reads, 5m/1h writes |
| Codex | Native cumulative token_count deltas | Last usage and context window | Native rate_limits and original timestamp | Model rates, cache, long-context pricing |
| Kimi | Native wire.jsonl StatusUpdate | Tokens/capacity/ratio | Optional Coding /usages API | Configured model when absent from wire log |
| Lumo Code | Session JSONL `assistant` usage, cached tokens when recorded | Last prompt + reply, or compaction's result; capacity from the pane | — | Unpriced: Lumo is a subscription |

Only exact session IDs reported by Herdr are followed. Sessions sharing a cwd
remain separate; the same session in two panes counts once. Missing/ambiguous
bindings are explicit. No latest-file guess is used. With the Claude statusLine
wrapper enabled, Claude's exact `transcript_path` takes precedence over directory
discovery. The path must be absolute and named for the matching session ID; it
is retained only in private collector state, not in the consumer snapshot.
This supports per-session `CLAUDE_CONFIG_DIR` profiles even when Herdr's daemon
has a different environment. The first statusLine update can register a session
before the first poll only after verifying its exact live Herdr binding.
Without a reported path, set `roots.claude`, `roots.codex`, `roots.kimi` or
`roots.lumo` for custom data homes.

Herdr binds sessions only for agents it supports natively, so Lumo Code, in a
Herdr pane, puts its session on the pane as display metadata instead: the tokens
`lumo_session` (the ID) and `lumo_context_window`. The ID is followed like a Herdr
binding: the file is found under `$LUMO_HOME/sessions/*/` (default `~/.lumo`, or
`roots.lumo`) by the ID's first 8 characters in its name, and its first entry must
carry the whole ID. (Herdr cuts token values at 80 characters, too short for a path.)

Retained transcript usage is backfilled on first observation. Later passes seek
to the committed byte offset. Partial final lines are retried; malformed complete
records are skipped and the pass marked partial. Rotation/truncation triggers an
idempotent replay. Each pass reads at most 64 MiB per transcript; a large initial
log catches up over subsequent polls. Records over 16 MiB fail explicitly.
No conversation text, tool arguments, credentials or raw API responses are stored.

`transcript_missing` means that the bound session's file could not be found; it
does not indicate an API-key or subscription failure. API-key sessions use the
same transcript token estimates without subscription quotas. Check the session
ID and actual data directory on the machine running Claude, and enable the
wrapper there with `python3 install.py`. A custom Claude
profile must have the wrapper in that profile's settings. After updating code,
restart the collector watcher so it loads the new discovery logic. If Claude
is not saving a transcript, period costs remain unavailable rather than being
inferred from the current session-cost total.

Closed sessions remain in reports but their transcripts are no longer tailed:
coverage ends at the last collection before closing. Status history starts with
the collector; quota history can be backfilled when native logs contain it.
This is observed local session usage, not an inventory of other machines or
hidden subagents. OpenCode is outside this initial release.

## Consumer interface: schema version 1

Read `snapshot.json` or use `usage.py snapshot`. Publication uses atomic rename.
Check `schema_version` and `generated_at`; consumers need not open SQLite.

- `panes[]`: `pane_id`, `agent`, current `status`, `session_key`,
  `collection_status`: ok, catching_up, partial, session_unreported,
  transcript_missing, transcript_ambiguous or transcript_error.
- `sessions[]`: `key` (agent:session-id), `session_id`, `active`, `first_seen`,
  `last_seen`, `current`, and `periods`.
- `current`: optional model, provider, context, limits, limits_scope,
  limits_provider, limits_source, billing_mode, quota_status, native Claude
  session_estimated_cost_usd, and per-metric source timestamps in
  `metric_observed_at`. `provider` describes the served model, not the harness:
  Claude Code can run OpenAI models over an Anthropic-compatible gateway.
  Unknown model families remain unknown. `billing_mode: subscription` is set
  by the explicitly configured subscription quota source, never inferred from
  Claude's cost estimate. `quota_account` and `quota_config` are opaque hashes
  for isolating account/configuration changes, not credentials or account IDs.
  Context is current only, never aggregated. Missing means unavailable.
  Snapshot freshness does not imply that idle-session quota is fresh.
- `periods.today`: configured local midnight through now. `last_7_days` and
  `last_31_days`: rolling 7x24 and 31x24 hours. Each has explicit boundaries,
  tokens, usage_records_observed, estimated_spend, billed_spend, spend_coverage,
  status_seconds_observed, and quota_samples.
- Token input excludes cache reads/writes. cache_write_1h is a subset of
  cache_write; reasoning is a subset of output. Neither subset is counted twice
  in total. A usage record is not necessarily a whole API request.
- Status duration is sampled; a sample lasts at most two poll intervals, so
  collector downtime is not charged to the preceding status. Missing time is
  unobserved. Quota histories contain account/provider window samples; never add
  percentages or interpret them as a per-session allowance. Repeated unchanged
  samples are pruned to the first and last of each run.
- `account_billing`: optional, separate organization totals that may include
  other users/apps. Never add these totals to session costs.

```python
import json
from pathlib import Path

snapshot = json.loads(Path(snapshot_path).read_text())
assert snapshot['schema_version'] == 1
for session in snapshot['sessions']:
    today = session['periods']['today']
    print(session['key'], today['tokens']['total'], today['estimated_spend'])
```

Files are private to the OS user. Usage, spending and observation records are
retained for 35 days. Session IDs, latest metrics and cursors remain for replay.
Hourly rollups of them are kept beyond that for the usage report (below).

## Usage report: daily, weekly and monthly history

`prefix+u` opens a popup with costs per day, ISO week (Monday start) or month.
The installer adds that key to Herdr's `config.toml` in a managed block, with a
backup next to it; `--key` picks another key and `--no-key` skips it. The plugin
action `open` (`python3 usage.py open`) opens the same pane.

- Headline: today, this week and this month, each compared with the previous
  period at the same elapsed point; the month's projection; the active-day streak;
  a 30-day cost sparkline.
- Table: estimated cost in total and per agent (Lumo Code in tokens, as it is
  unpriced), tokens, cache-hit share of prompt tokens, agent working time, time
  agents spent blocked on you, and sessions. `↑`/`↓` select a period.
- Detail for the selected period: models, projects (each session's working
  directory) and top sessions, cost per agent-hour, quota peaks, and the models
  missing from the price catalog.
- `tab`: heatmaps of agent working time and spend for the selected period,
  with the busiest slot and the night and weekend shares. A week or month is a
  weekday x local hour grid; a day is its 24 hours against the average active
  day of the four weeks before. `↑`/`↓` move to the next period here too.

`d`/`w`/`m` switch the period, `q` closes. The pane reloads every minute; `r`
reloads now. Outside Herdr, the same
views print as text, or as JSON for other tools:

```sh
python3 usage.py report --period week
python3 usage.py report --heatmap --period week
python3 usage.py report --period month --json
```

Each collection (every `poll_seconds`, 30 by default) folds the hours touched by
new usage, status and quota records into `rollup_*` tables, which pruning leaves alone. Costs are the same
API-equivalent estimates as `estimated_spend`, priced when the hour is folded.
Status and quota history start with the collector.

Older usage, including sessions Herdr never observed, comes from the session
files still on disk (Claude Code, Codex, Lumo Code):

```sh
python3 usage.py backfill            # or the `backfill` plugin action
python3 usage.py backfill --days 7   # only files changed in the last week
```

Record IDs match the collector's, so repeats and overlaps with collected
sessions are idempotent. Backfilled sessions are not added to `snapshot.json`.
Claude Code can delete old transcripts (its `cleanupPeriodDays` setting), so
backfill only reaches what is left. Optional monthly plan prices let the
headline put API-equivalent value next to the plan:

```json
{"report": {"subscriptions": {"claude": 200}}}
```

## Token-based spending: no billing feed required

`estimated_spend` multiplies token categories by model prices using Decimal. It
reports USD, coverage, unpriced models/tiers, assumptions, and the catalog date.
Unknown prices yield null, not zero cost. Partial pricing reports unpriced record
counts. A period without records has no measured usage; check collection_status
before presenting it as zero consumption.

The [catalog](agent_usage/prices.json) was verified against official sources on
2026-09-30. It covers the locally used Claude/Codex models and current Kimi API
models. Prices are not scraped at runtime. Historical usage is valued using the
current configured catalog, not claimed to reproduce historical invoices.
Update the catalog or override exact models through pricing.models.

For subscriptions this is **API-equivalent usage value, not an extra bill**.
Tool fees, taxes, contract discounts and unconfigured regional uplifts are
excluded. Standard tier is assumed when the log lacks it; set
`pricing.service_tiers.codex` to `priority` for that rate. The output labels the
assumption. Known fast-mode and long-context rates apply before period sums.

Merge pricing overrides into configuration, for example:

```json
{"pricing": {
  "default_models": {"kimi": "kimi-k2.6"},
  "service_tiers": {"codex": "priority"},
  "aliases": {"my-deployment": "kimi-k2.6"},
  "multipliers": {"codex": "1.0"},
  "models": {"my-model": {"tiers": {"standard": {
    "input": "1.0", "cache_read": "0.1", "output": "3.0"
  }}}}
}}
```

Kimi's wire status does not include a model ID. Set default_models.kimi only if
that price applies to the collected sessions. This is labelled as an assumption;
otherwise tokens work and costs remain unpriced. Custom prices are USD per
million tokens. Only explicit aliases and dated model suffixes are normalized.

## OpenAI models in Claude Code / CLIProxyAPI

The terminal harness and model provider are independent. A `gpt-*`, `chatgpt-*`
or `oN` model in a Claude transcript is OpenAI, not Anthropic. Token/context
collection still uses Claude's native transcript and statusLine. The native
`cost.total_cost_usd` is only the client's estimate; it does not establish the
provider's billing mode or subscription limits.

Claude may omit `rate_limits` when using a gateway. To read the actual OpenAI
subscription allowance, explicitly select the **same account used by those
sessions** in `~/.config/herdr/plugins/config/jermen.agent-usage/config.json`:

```json
{"openai_quota": {
  "credentials_file": "~/.cli-proxy-api/codex-YOUR-ACCOUNT.json",
  "agents": ["claude"],
  "poll_seconds": 300
}}
```

Both CLIProxyAPI's flat `type: codex` OAuth record and native Codex `auth.json`
(`tokens.access_token` / `tokens.account_id`) are supported. To use the latter,
set `credentials_file` to its actual path, typically `~/.codex/auth.json`.
Only OpenAI-model sessions in the selected harnesses are queried; `agents`
defaults to `["claude"]`. Native Codex normally already supplies its quota in
logs, but can be explicitly added to this list. Do not assign one credential to
sessions routed to different accounts or a proxy that rotates between accounts.
No arbitrary aliases are guessed and no credentials are auto-discovered.

The collector reads `https://chatgpt.com/backend-api/wham/usage` with that OAuth
access token and account ID. It does not enable the proxy management API, change
proxy configuration, send model prompts, use organization billing APIs, or
refresh/rewrite credentials. OAuth refresh remains the client/proxy's job.
API keys, disabled credentials and expired CLIProxyAPI credentials are refused.
HTTP redirects are disabled and requests have bounded time/response size.

One request per configured account source is shared by all matching sessions
per endpoint, at most every five minutes (or a longer `poll_seconds`), including
across collector restarts. Only normalized metrics and opaque source/account
hashes are cached, never tokens, email, raw account IDs or raw provider responses.
Empty Claude quota updates do not erase these limits. Provider/account switches
invalidate incompatible current limits; fetch failures retain the last good
sample with its original timestamp and expose `quota_status`.

Window durations come from OpenAI, not an assumed plan: some plans report only
a weekly primary window. Then the sidebar correctly shows `h -- / w N %`, not a
fabricated five-hour allowance or zero. Code-review and unrelated model windows
are not substituted for the account's allowance. Missing quota is unknown, not
evidence of per-token billing. Restart the collector after changing this config.

## Optional Kimi quota

Enable only for Kimi sessions sharing the selected account:

```json
{"kimi_quota": {"key_env": "KIMI_USAGE_TOKEN"}}
```

Alternatively use credentials_file with `~/.kimi/credentials/kimi-code.json`.
Only an unexpired access token is read; it is never refreshed, rewritten or logged.
Requests use Kimi CLI's `https://api.kimi.com/coding/v1/usages` endpoint at most
every five minutes, with a timeout and redirects disabled. Missing credentials
and failures are exposed in quota_status.

## Optional actual spending

Token estimates work without this. To enable organization cost reports, configure
existing environment-variable names, never secret values:

```json
{"billing_poll_seconds": 900, "billing": {
  "openai": {"key_env": "OPENAI_ADMIN_KEY"},
  "anthropic": {"key_env": "ANTHROPIC_ADMIN_KEY"}
}}
```

Keys must exist in Herdr's server environment. Regular inference keys usually
cannot access admin reports. Fetches use official endpoints, pagination, Decimal
USD amounts (Anthropic reports cents), timeouts and no redirects. Errors keep the
last good data marked stale. Missing credentials never become a zero bill.
Provider reports can lag and exclude some products/service tiers.

Provider billing uses UTC daily buckets, so its today/7/31 summaries use UTC
calendar days including today, explicitly marked by period_basis and boundaries.
Exact local-midnight and rolling-hour splits are not available from those buckets.

For actual session-attributed charges, pipe trusted gateway/billing records to
`python3 usage.py import-spend` after the session has been observed:

```json
{"session_key":"codex:SESSION_ID","event_id":"charge-123",
 "timestamp":"2026-09-21T10:00:00Z","amount":"0.123456",
 "currency":"USD","source":"my-gateway"}
```

Stable source/event IDs make retries idempotent. The next collection exposes
billed_spend with explicit reported-records-only coverage.

## Verification and rollback

```sh
python3 -m unittest discover -s tests -v
herdr plugin list
herdr plugin action invoke collect --plugin jermen.agent-usage
python3 usage.py snapshot
python3 usage.py report
```

Uninstall (or unlink) jermen.agent-usage and terminate its `usage.py watch`
process to stop collection: Herdr startup commands are not supervised. Restore
only the prior statusLine object from claude-statusline.json's original field
(or remove it if originally absent), preserving other settings changed since
installation. The full settings backup is also available. Remove the managed
`agent-usage keybinding block` from Herdr's `config.toml` to drop the report key.
Private state can be retained or explicitly removed. No other agent settings are changed.

## Primary references

- [Claude statusLine](https://code.claude.com/docs/en/statusline)
- [Codex app server](https://developers.openai.com/codex/app-server)
- [Kimi wire](https://moonshotai.github.io/kimi-cli/en/customization/wire-mode.html)
- [Kimi quota implementation](https://github.com/MoonshotAI/kimi-cli/blob/main/src/kimi_cli/ui/shell/usage.py)
- [OpenAI pricing](https://developers.openai.com/api/docs/pricing)
- [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Kimi pricing](https://platform.kimi.ai/docs/pricing/chat)
- [OpenAI costs](https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/usage/methods/costs)
- [Anthropic costs](https://platform.claude.com/docs/en/manage-claude/usage-cost-api)

The [reference quota plugin](https://github.com/levi-qiao/herdr-agent-quota) was
inspected for context; this implementation neither runs nor vendors it.
