---
sidebar_position: 9
title: How Live Signals Work
---

The standard TradeJS Project container automatically starts the signal
process alongside the web app. If you start the web app separately with
`tradejs-app start`, configure a separate signal process in your
[production setup](../../operations/production-runbook#self-hosted-deployment-model).

The signal process evaluates strategies in the configured deployments after
candle close. Open **Strategies** to see the latest cycle, or open a chart
to inspect recorded signals.

A local installation with `npx create-tradejs` opens the app for backtesting.
For live-market evaluation, follow the
[server setup guide](../../getting-started/run-strategy-in-production).

## Configure a Live Setup

Live settings are declared in the project's `tradejs.config.ts`. A
**deployment** binds a connector and account to one or more complete strategy
configurations:

```ts
import { defineConfig } from '@tradejs/core/config';
import { basePreset } from '@tradejs/base';

export default defineConfig(basePreset, {
  runtime: {
    deployments: {
      production: {
        connectorName: 'bybit',
        accountId: 'bybit-main',
        tickers: ['BTCUSDT', 'ETHUSDT'],
        strategies: {
          DoubleTap: {
            enabled: true,
            selection: { tickers: ['BTCUSDT'] },
            config: { INTERVAL: '15', UNIVERSE: 'crypto', MAX_LOSS_VALUE: 1 },
          },
        },
      },
    },
  },
});
```

Each strategy entry contains its enabled state and complete configuration.
TradeJS derives `strategyRevision` from the verified package and parsed
configuration; there is no manual version field. `selection.tickers` narrows
that strategy to a subset of the deployment's symbols. If neither symbol list
is present, the connector and `UNIVERSE` determine the available set.

`--tickers` is a temporary override for one command and does not edit
`tradejs.config.ts`. When a symbol with an open position is removed from the
selection, TradeJS retains it for exit and position-management decisions.
For crypto deployments, a base symbol such as `BTC` in `selection.tickers`
also matches the normalized runtime symbol `BTCUSDT`.

The web app displays deployed settings but does not rewrite them. Account
credentials remain server-side.

## Choose What to Evaluate

For one-off diagnostics from the project folder, use `npm exec -- tradejs signals`.
Without filters, `signals` evaluates every enabled setup. These options narrow
the current command:

- `--deployment <name>`
- `--account <id>`
- `--connector <name>`
- `--timeframe <minutes>`
- `--universe crypto|tradfi`
- `--tickers`, `--exclude`, `--tickersLimit`, and `--chunk`

Two enabled declarations of the same strategy may share a process only when
they use different accounts. The same strategy and account combination is
rejected as ambiguous.

## Pin Two Versions of One Strategy

Install each exact version under its own npm alias when two deployments need
different versions of the same strategy:

```json
{
  "dependencies": {
    "@tradejs/strategy-trend-follow-forward": "npm:@tradejs/strategy-trend-follow@3.0.4",
    "@tradejs/strategy-trend-follow-scaled": "npm:@tradejs/strategy-trend-follow@3.0.3"
  }
}
```

Set `module` to the matching alias in each declaration. The strategy key stays
`TrendFollow`, while each deployment uses its own account, package version, and
complete config. TradeJS verifies the alias target and exact installed version.
Routine stable package updates leave aliased versions unchanged.

## What Happens on Each Closed Candle

1. Load the project configuration, accounts, plugins, and pause state.
2. Resolve the connector and symbols for each active setup.
3. Load the candles and required market context.
4. Run the project-level `beforeSignals` hook.
5. Evaluate every applicable strategy on the latest closed candle.
6. Record decisions before producing optional charts.
7. Apply risk, policy, AI, and ML filters.
8. Place an order only when all checks pass and `--makeOrders` is enabled.
9. Run `afterSignals`, notifications, and cycle monitoring.

A signal is a strategy decision, not an order or fill. Rejections, skips,
cancellations, and fills are recorded separately so the order lifecycle can be
diagnosed.

## Restarts and Configuration Changes

The daemon retains only recent deterministic calculation state. It reconstructs
a strategy from warm-up candles after a restart, a candle gap, a relevant
configuration change, or the configured live-bar limit. This avoids depending
on unbounded in-memory state.

The project configuration and pause state are read on every cycle. A changed
computed strategy revision, deployment composition, account, or selection
rebuilds only the affected calculation. Catch-up processing does not place
historical orders or send historical trade notifications.

For Bybit crypto markets, the daemon uses a public kline WebSocket by default
and falls back to REST for startup, gaps, and reconnection. Set
`SIGNALS_KLINE_WS_ENABLED=0` for REST-only operation.

## Pause, Resume, and Verify

```bash
npm exec -- tradejs runtime-control verify \
  --user root --deployment production

npm exec -- tradejs runtime-control pause \
  --user root --deployment production --strategy DoubleTap

npm exec -- tradejs runtime-control resume \
  --user root --deployment production --strategy DoubleTap
```

Pause blocks new entries but continues managing open positions. Resume removes
the temporary pause; it cannot enable a deployment or strategy configured with
`enabled: false`. If the pause state cannot be validated, TradeJS blocks new
entries.

## Order Placement and Monitoring

- `--makeOrders` permits order placement; account, strategy, risk, AI, or ML
  rules can still reject it.
- `--notify` sends accepted-signal notifications and optional AI commentary.
- `signals-summary` creates a recent operational summary.

Before submitting a Bybit entry order, TradeJS checks the current bid, ask,
and final order quantity.
A missing or stale quote or an already crossed stop or target can block
submission. At this stage, a net reward-to-risk ratio at or below the
configured minimum produces `ENTRY_RR_BELOW_MIN_AT_SUBMISSION`. An estimated
loss above `MAX_LOSS_VALUE` produces
`ENTRY_RISK_EXCEEDS_MAX_LOSS_AT_SUBMISSION`. Both are warnings. Actual loss
depends on how the order fills and the position exits.

Run the daemon under a process supervisor, set a memory limit with
`SIGNALS_DAEMON_HEAP_MB`, and alert on failed cycles and stale candles. See
[Running multiple strategies](./multi-strategy-signals),
[Telegram notifications](./telegram-notifications), and
[Compare live and replayed entries](../backtesting/runtime-parity).
