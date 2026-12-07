---
title: Data Sync
---

TradeJS downloads candles when you run a regular backtest. To fetch history
before testing, use the command below.

## Check and fill gaps in the app

The stable `3.1.30` app includes **Data coverage** and **Backfill queue**.
These screens are available to the project owner, `root`.

1. Sign in as `root` and open **Data coverage** from the sidebar.
2. In **Coverage**, open a month and a UTC day for the dataset you need.
3. Click **Queue backfill** next to a series with missing data.
4. Open **Backfill queue** to check the result. **Complete** means no gaps
   remain for the requested series and day; **Gaps remain** means some data
   is still missing. Return to **Coverage** and click **Refresh** to check again.

If the server supports MCP,
[ask your agent to check coverage](../guides/mcp#data-coverage).

<span id="choose-exchange-for-update"></span>

<span id="3-which-command-to-use"></span>

## Refresh a range from the command line {#1-npx-tradejscli-backtest---updateonly}

From the project folder, with the local services running, use an existing
backtest configuration. The following command updates Binance candles for
BTCUSDT using the settings created for the first backtest.

```bash
npm run backtest -- --updateOnly --user root --config MaStrategy:base \
  --connector binance --tickers BTCUSDT --timeframe 15
```

<span id="choose-exchange-for-continuity"></span>

<span id="4-operational-notes"></span>

## Reload candles when the history has gaps {#2-npx-tradejscli-continuity}

When it detects a gap, `continuity` can delete saved candles for the affected
series and reload its history. Use it when you intend to reload local data.
This command is scoped to the 15-minute BTCUSDT series on Binance.

```bash
npm exec -- tradejs continuity --user root --timeframe 15 \
  --provider binance --tickers BTCUSDT
```
