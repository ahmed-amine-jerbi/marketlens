# Features

One walkthrough per feature: what it does, how it works layer by layer, and how to extend it.

| Feature | Main code |
|---|---|
| [Market data ingestion](market-data-ingestion.md) | `services/api/Marketlens.Api/MarketData/` |
| [Live quotes](live-quotes.md) | `services/api/Marketlens.Api/Quotes/` |
| [Currency conversion](currency-conversion.md) | `services/api/Marketlens.Api/Conversions/` |
| [Price history charts](price-history-charts.md), including the two-point comparison | `services/api/Marketlens.Api/History/` |
| [Market news](market-news.md) | `services/api/Marketlens.Api/News/`, `apps/web/src/news/` |
| [Key figures](key-figures.md) | `services/api/Marketlens.Api/Fundamentals/`, `apps/web/src/fundamentals/` |
| [Forecasts](forecasts.md) | `services/forecaster/`, `services/api/Marketlens.Api/Forecasts/` |
| [Localization](localization.md) | `packages/shared/src/i18n/`, `apps/web/src/settings/` |
| [Watchlists](watchlists.md) | `apps/web/src/watchlist/` |

Market data ingestion runs inside the API; everything else is live on the web app. There's no
mobile app yet (it's planned for milestone M7), and watchlists stay on the device until account
sync lands in M5. Currency conversion is the reference implementation, and new features copy its
shape, from the endpoint down to the pure calculator.

API error types are in [../api/problems.md](../api/problems.md) and the contract is
[services/api/openapi/v1.json](../../services/api/openapi/v1.json).
