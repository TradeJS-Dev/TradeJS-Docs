---
title: Плагины
---

Подключите пакет как плагин, чтобы TradeJS загрузил из него стратегию, индикатор
или подключение к бирже.

Регистрация в `tradejs.config.ts`:

```ts
import { defineConfig } from '@tradejs/core/config';
import { basePreset } from '@tradejs/base';

export default defineConfig(basePreset, {
  strategies: ['./src/plugins/myStrategy.plugin.ts'],
  indicators: ['./src/plugins/myIndicator.plugin.ts'],
  connectors: ['./src/plugins/myConnector.plugin.ts'],
});
```

Каждый вид плагина экспортирует своё поле:

- плагин стратегии: `strategyEntries`;
- плагин индикатора: `indicatorEntries`;
- плагин коннектора: `connectorEntries`.

Для определения плагинов используйте `defineStrategyPlugin`,
`defineIndicatorPlugin` и `defineConnectorPlugin` из `@tradejs/core/config`.

Не импортируйте из `@tradejs/*/src/*`.

## Как наблюдать за рынком PredictAsiaX

Для локальной версии `@tradejs/plugin-predictasiax` 0.1.0 нужны сборка TradeJS
с поддержкой `CollectorIO.supportsPathId` и архив PostgreSQL. Если у вас есть
архив пакета, выполните `yarn add @tradejs/plugin-predictasiax@file:./tradejs-plugin-predictasiax-0.1.0.tgz`
в тестовом проекте. Добавьте `'@tradejs/plugin-predictasiax'` в массив
`dataProviders` файла `tradejs.config.ts`. В этом массиве допустимы только
имена пакетов. Поставщик данных экспортирует `dataProviderEntries`.

Выберите рынок с двумя исходами по идентификатору. Проверьте вопрос, правила
определения результата и время события. С помощью `createObserveInputs`
сформируйте `dataInputs` для стратегии. Функция `planCollection` помогает
запланировать один вызов `data:sync` в минуту до события. Регистрация пакета
сама по себе не запускает сбор.

Проверьте `decision.inputs['predictasiax.outcomeQuotes']`. Если лучшая цена
покупки равна 0,59, а продажи 0,61, середина составит 60%, разница — два
процентных пункта. Если есть заявки только с одной стороны, середина
недоступна. История цен и свечи, загруженные через `data:backfill`, доступны
только в диагностическом режиме. Все три набора работают в режиме наблюдения
`observe` и не влияют на торговые решения.

При показе данных указывайте источник [PredictAsiaX](https://docs.predictasiax.com/api-terms).
