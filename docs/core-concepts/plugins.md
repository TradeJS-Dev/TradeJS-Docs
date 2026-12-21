---
title: Plugins
---

Add a package as a plugin when you want TradeJS to load a strategy, indicator, or
exchange connector from it.

Project-level registration happens in `tradejs.config.ts`:

```ts
import { defineConfig } from '@tradejs/core/config';
import { basePreset } from '@tradejs/base';

export default defineConfig(basePreset, {
  strategies: ['./src/plugins/myStrategy.plugin.ts'],
  indicators: ['./src/plugins/myIndicator.plugin.ts'],
  connectors: ['./src/plugins/myConnector.plugin.ts'],
});
```

## Expected Exports

- strategy plugin: `strategyEntries`
- indicator plugin: `indicatorEntries`
- connector plugin: `connectorEntries`

Use helper functions from `@tradejs/core/config`:

- `defineStrategyPlugin`
- `defineIndicatorPlugin`
- `defineConnectorPlugin`

## Module Specifiers

Plugin entries can be:

- npm package names
- local relative paths from project root
- absolute paths
- `file://` URLs

## Observe a PredictAsiaX market

The local preview of `@tradejs/plugin-predictasiax` 0.1.0 requires a TradeJS
build with `CollectorIO.supportsPathId` and a PostgreSQL archive. If you have
the package archive, run `yarn add @tradejs/plugin-predictasiax@file:./tradejs-plugin-predictasiax-0.1.0.tgz`
in a test project. Add `'@tradejs/plugin-predictasiax'` to the `dataProviders`
array in `tradejs.config.ts`. This array accepts package names only. A data
provider exports `dataProviderEntries`.

Choose a binary market by ID. Verify its question, settlement rules and event
time. Use the package's `createObserveInputs` to build the strategy's
`dataInputs`. Use `planCollection` to schedule one `data:sync` call per minute
before the event. Registration alone starts no requests.

Check `decision.inputs['predictasiax.outcomeQuotes']`. A bid of 0.59 and an
ask of 0.61 give a midpoint of 60% and a spread of two percentage points.
A one-sided book yields no midpoint. Price history and candles loaded by
`data:backfill` are available in diagnostic mode only. All three datasets
use `observe` and leave trading decisions unchanged.

Credit [PredictAsiaX](https://docs.predictasiax.com/api-terms) when displaying data.

## Import Rule

Use public package subpaths. Do not import from `@tradejs/*/src/*`.

Next: [Plugin end-to-end guide](../strategies/authoring/plugin-e2e).
