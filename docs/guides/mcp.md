---
title: MCP for Codex and Claude Code
sidebar_label: MCP
description: Connect Codex or Claude Code to TradeJS to read data and run backtests.
---

MCP lets your agent use data from a running TradeJS server. You can ask about
market data, saved signals, and backtest results. With permission, the agent
can also run a backtest on the server.

The MCP address is `https://YOUR_APP_HOST/mcp`. Replace `YOUR_APP_HOST` with
your app's host. Open **MCP** in the TradeJS sidebar to find the address
and view your connections.

The stable release `3.1.30` includes MCP. You need a running TradeJS server
with MCP enabled and an account on that server. For a new local project,
follow the [installation guide](../getting-started/installation).

## Connect Codex

Run these commands in your terminal, using your app's address:

```bash
codex mcp add tradejs --url https://YOUR_APP_HOST/mcp
codex mcp login tradejs --scopes market:read,runtime:read,backtests:read
```

Sign in to TradeJS in the browser and approve read access. To allow new
backtests, add `backtests:run` to `--scopes` when signing in and approve it
on the consent page.

Codex CLI and the Codex desktop app can use the same connection. Refresh the
connection or restart the client if the TradeJS tools do not appear.
No separate API key is needed.

## Connect Claude Code

Run this command in your terminal:

```bash
claude mcp add --transport http tradejs https://YOUR_APP_HOST/mcp
```

In Claude Code, open [`/mcp`](https://code.claude.com/docs/en/mcp), select TradeJS and complete authorization in the
browser. Check the client name, redirect address and requested permissions
before approving. Complete sign-in and consent yourself.

## Make your first request

Start by asking **“Check my TradeJS connection and list the data you can access.”**
The agent can verify the connection with `tradejs_info`.

| Task | Example prompt |
| --- | --- |
| Read candles | Show the latest 15-minute BTCUSDT candles on Binance. |
| Review signals | Show saved TrendShift signals for BTCUSDT in the `production` deployment over the last 24 hours. |
| Read a backtest | Find the latest HeadAndShoulders backtest. Show the number of closed trades, net result, and drawdown. |
| Run a backtest | Find my saved HeadAndShoulders configuration. Use it to backtest BTCUSDT on Binance over the last seven days of cached 15-minute candles. Show the configuration name and resulting job ID. |

The first three requests only need read access. The last needs `backtests:run`,
a saved configuration, and a server with a backtest worker.

## Inspect runtime data

For questions about the running app, the agent should also check `runtime_get_status`.

The dashboard's **Copy context for AI** button copies the market data provider,
symbol universe, selected symbol, interval, backtest and page link. Paste the
text into your chat and add your question. The visible chart range is not
copied. The assistant can retrieve saved strategy figures with
`runtime_get_signal`, using the details returned by the signal list.

When reading runtime data, specify the deployment and period. Tools accept
`[startTime,endTime)`: the start is included and the end is excluded. Runtime
list requests can cover at most seven days. An empty page does not end the
results; continue until cursor `0`. Runtime cursors last 24 hours and work
across server processes with the same window and filters. After a transport
failure, retry the identical request. On `CURSOR_EXPIRED`, restart the same
window at cursor `0` and deduplicate record identities. Storage order is not
chronological, so moving the start to the last returned timestamp can miss data.

Missing saved records alone do not show that a strategy did not run. Skip
counters help with debugging, but checking execution requires reports that
record the exact package versions and configuration.

### Verify a deployed version

With `runtime:read`, `runtime_get_verification` accepts a `deploymentId` and
reads a checksum-verified report published by the app owner. It binds the
Project revision, actual image digest, package manifest, account and deployment
composition to the health observation and `runtime-control verify` result.
Check `fresh`, `report.ok` and `collection` when present. `deploymentVerifiedAt`
is the original deployment verification time; a later observation does not
replace it. Missing or stale reports leave verification incomplete. A heartbeat
alone does not confirm the deployed version or successful verification.

## Permissions

| Scope | What the assistant can access |
| --- | --- |
| `market:read` | Symbols, current prices, closed candles, indicators and data coverage |
| `market:backfill` | Queue missing data downloads and read coverage for the project owner |
| `research:read` | Read saved research studies for the project owner |
| `runtime:read` | Deployments, strategy settings, saved signals, evaluations, orders and skip counters |
| `backtests:read` | Backtest configurations, results and job status |
| `backtests:run` | Start and cancel backtests created by this client |
| `diagnostics:read` | Verified reports, their files and job status |
| `diagnostics:run` | Capture runtime evidence, replay it, check parity and cancel this client's jobs |

The assistant sees only tools allowed by the connection's permissions. Reading
a deployment requires a trading account owned by the authenticated user.
MCP cannot place, cancel or close live orders, change strategy configuration,
deploy releases or send notifications.

Revoke access in **MCP**. Revoked tokens stop working on subsequent requests.
Access tokens last 15 minutes, and connection grants last up to 30 days.
The client receives a new refresh token on each refresh.

## Data coverage {#data-coverage}

The project owner can use `coverage_list_datasets` to find the dataset and
series, then `coverage_inspect` to check up to seven UTC days. The result
describes data on the connected TradeJS server.

With `market:backfill`, `coverage_backfill_start` queues one dataset, series
and UTC day when you explicitly ask for a download. This is the same
[queue shown in the app](../getting-started/data-sync). Use
`coverage_backfill_get` to check the job and inspect remaining gaps. Backfill
permission is unchecked on the consent page.

## Saved research {#saved-research}

With `research:read`, the project owner can list saved studies with
`research_list_studies` and open one with `research_get_study`. A study can
include a decision, reported metrics and limitations. Use the exact section
title and returned offset to continue reading a truncated section.

## Backtests and diagnostics

`backtest_start` runs a backtest using a snapshot of a named configuration
saved in Redis. It uses cached historical data in one process and makes no paid
AI calls.
Each run is limited to 90 past days, 20 symbols and eight parameter
combinations. Result summaries are saved even in `fast` mode.

Before starting diagnostics, check existing reports with
`diagnostics_list_reports`. If no suitable report exists, `diagnostics_start`
can capture up to seven days of runtime evidence or replay a verified evidence
bundle from the same deployment.

Starting a job returns its `jobId`. Use it to check status with `job_get`, read
logs with `job_get_logs` or cancel with `job_cancel`. Disconnecting the client
does not cancel a job. When repeating an identical request, reuse its
`idempotencyKey` to avoid creating a duplicate.

Each user can have one active job and submit ten jobs per hour. Jobs have a
one-hour time limit, and their state is retained for seven days. Restarting
the worker marks interrupted jobs as `failed`; they do not restart automatically.

### Replay readiness

Check `tradejs_info.worker` before requesting replay. `replayAvailable` indicates a
compatible host executor; `replayReadiness` separately reports `ready`,
`waiting_resources` or `unknown`. When present, `replayResources` records the
observation time, available memory, required minimum and deficit in KiB.
Readiness is an observation, not a memory reservation. The host rechecks under
the shared queue lock. A job waiting for resources is not a completed replay;
keep its existing identity rather than submitting duplicates. Missing resource
fields leave capacity unknown.

### Job logs

Call `job_get_logs` with the `jobId` and `offset: 0`. Set `limit` to between
1 and 100 entries; the default is 50. Pass `nextOffset` to read the next page.
A value of `null` means the end of the log.

Logs contain stdout and stderr with secrets redacted, including after a job
fails. Only the last 150 entries are kept, with up to 1,000 characters per
entry. Offsets may change while the job runs. The `retainedLines` field shows
the number of retained entries.

If a replay request returns a saved result, its log comes from the original
request, if that log is still available.

### Report files

`diagnostics_get_report` returns a report or summary. Use `artifact_get` to
download files. It returns base64 chunks of up to 48,000 bytes. Continue with
`nextOffset` until it is `null`, decode the chunks and concatenate the bytes.
Before analysis, verify the total size and SHA-256 from the response, as well
as the report's period and package versions.

The catalog includes completed `runtime-evidence` and `runtime-feedback-replay`
reports that pass ownership, access, size and checksum checks. Each data or
log file is limited to 64 MiB. Use local TradeJS commands for larger files.
The catalog accepts `deploymentId`, `kind`, `startTime` and `endTime` filters,
plus `offset` and `limit` (1–100, default 20). Follow `nextOffset` until `null`.
`scanTruncated` means the host search itself was incomplete; excluded bundles
and host retention also limit coverage.

`diagnostics_get_report.files` lists each available file with its own size
and SHA-256. Set `artifact_get.file` to `payload` (default), `manifest.json`,
`.complete` or an available `replay.log`. A log requiring redaction is not
available through this path; use `job_get_logs`. Large reports return a summary,
so download `payload` for the complete content.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| `401` response | Access may have expired or been revoked. Complete authorization again yourself. |
| `403` for a browser origin | Compare the request address with the server's configured public address. |
| A tool is missing | Check the granted permissions in **MCP**. |
| A job will not start | Check background job availability with `tradejs_info`. If unavailable, contact the app owner. |

[Try an agent recipe](./develop-with-an-agent) to check the connection on a specific task.
