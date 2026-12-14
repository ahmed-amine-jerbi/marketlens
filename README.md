# Marketlens

![Marketlens: live prices, any conversion, clear charts](docs/images/banner.svg)

Marketlens is a web app that shows live prices for currencies, cryptocurrencies, US stocks and
index ETFs, converts between any two of them, and draws a seven-day forecast range with a measured
track record. It is for information only and gives no financial advice.

![Converting ETH to euros, opening Bitcoin, reading its seven-day forecast range and comparing two points on the chart](docs/images/marketlens-preview.webp)

https://github.com/user-attachments/assets/e1d4e504-5602-4c4c-a0a7-cd8dff833a9f

I built it as a personal project: a React front end, an ASP.NET Core API, a Python forecasting
service and PostgreSQL, started together with one Docker command.

## The problem

Someone who holds euros, follows a couple of coins and owns a few shares checks three kinds of
site: a currency converter, a crypto exchange and a stock page. Each one prices things in its own
base currency, and none of them answers a question that crosses the three, such as "what is
0.25 BTC in Tunisian dinars?" or "how many Apple shares is one Ethereum?". It is also often
unclear whether a price on screen is live, delayed or yesterday's close.

Forecasts have a second problem. A chart that continues the price as one line reads like a
promise, and it hides two things the reader needs: how wide the uncertainty is, and whether the
model does any better than assuming the price stays where it is. For daily prices that "no change"
guess is hard to beat, so a single line usually claims more than the model knows.

## What it does

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/screenshot-home-dark.png">
  <img alt="The Marketlens home page: a watchlist with Bitcoin, Ethereum, the euro and an S&P 500 ETF, each with its live price, change and freshness, the day's biggest crypto moves, and a converter showing 1 BTC in US dollars." src="docs/images/screenshot-home-light.png">
</picture>

- Prices for 161 fiat currencies, 31 cryptocurrencies (30 coins streamed from Binance, plus
  Tether) and 50 US-listed securities (38 stocks and 12 index ETFs).
- Live crypto prices: the server pushes at most one update per coin per second. Currencies use the
  daily reference rates that Frankfurter publishes.
- Conversion of any amount between any two assets: BTC to USD, EUR to JPY, ETH to BTC.
- Charts from one day to five years, with a comparison between two points picked on the chart.
- Every price, chart and conversion in the display currency you choose.
- A label on every price saying where it came from and whether it is live, delayed, daily or
  sample data.
- Key figures on stock pages (market cap, ratios, five years of revenue and net income) and market
  news. Both need a free Finnhub key.
- A watchlist saved in the browser, with no account.
- English, French and German, in a light and a dark theme.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/screenshot-asset-dark.png">
  <img alt="The Bitcoin page: the live price with its 24-hour change, a one-month price chart that hands over to a shaded seven-day forecast range, the sentence saying how often past ranges held, and the converter." src="docs/images/screenshot-asset-light.png">
</picture>

Each asset page ends its chart with a shaded 80% range inside a fainter 95% range for the next
seven days. A sentence under the chart says how often past 80% ranges held the real price, and
whether the forecasts beat "no change". If no model beat it, the page says so and shows the
no-change range. The method is explained in [docs/features/forecasts.md](docs/features/forecasts.md).

## Architecture

```mermaid
graph LR
  Web["Web app<br/>React 19, Vite"]

  subgraph Api["API: ASP.NET Core 10"]
    Rest["REST endpoints<br/>/api/v1"]
    Hub["SignalR hub<br/>/hubs/quotes"]
    Workers["Ingestion workers<br/>one adapter per provider"]
  end

  Forecaster["Forecaster<br/>FastAPI, statsforecast"]
  Db[("PostgreSQL 17")]

  subgraph Providers["External data providers"]
    Frankfurter["Frankfurter<br/>fiat rates"]
    Binance["Binance<br/>crypto stream"]
    CoinGecko["CoinGecko<br/>coin logos"]
    Finnhub["Finnhub<br/>stocks, news"]
    TwelveData["Twelve Data<br/>stock history"]
    Sec["SEC EDGAR<br/>annual figures"]
  end

  Web -- "HTTP requests" --> Rest
  Hub -- "live prices" --> Web
  Workers -- "price ticks" --> Hub
  Workers -- "candles" --> Db
  Rest --> Db
  Rest -- "daily closes" --> Forecaster
  Workers --> Frankfurter
  Workers --> Binance
  Workers --> CoinGecko
  Workers --> Finnhub
  Workers --> TwelveData
  Workers --> Sec
```

The API is the only part that talks to data providers. It keeps one connection per provider,
stores every price in US dollars, and computes any pair as the ratio of two dollar prices. The web
app displays and formats. The forecaster has no database and no public port: once a day per asset
the API sends it two years of daily closes and stores the forecast it returns.

| Part | Technology |
|---|---|
| Web | React 19, TypeScript 6, Vite 8, Tailwind 4, TanStack Query, Recharts, react-i18next |
| API | ASP.NET Core 10 minimal APIs, SignalR, EF Core with Npgsql |
| Forecaster | Python 3.12, FastAPI, statsforecast, pandas |
| Database | PostgreSQL 17 |
| Tests | xUnit v3, Testcontainers, pytest, Vitest, Playwright, axe |
| Delivery | Docker Compose (4 services), nginx, GitHub Actions |

More detail is in [docs/architecture.md](docs/architecture.md), the seven decision records in
[docs/adr/](docs/adr/) and the [project guide](docs/project-guide.md). The architecture document
also describes a mobile app, accounts and price alerts. Those are not built: this repository holds
the web app, the API and the forecaster.

## Technical challenges

### Live prices for every viewer from one provider connection

Free provider plans allow one WebSocket per key, so browsers cannot each open their own stream. I
made the API hold the single upstream connection and fan prices out through a SignalR hub. A
client subscribes to the assets on its screen and receives at most one message per asset per
second, already converted to its display currency. The hub limits each connection to 50 assets
and each IP address to 5 connections. In the browser, a small store gives each table row its own
subscription, so a new price re-renders one row and leaves the rest of the page alone.

The code is in [QuoteBroadcaster.cs](services/api/Marketlens.Api/Quotes/QuoteBroadcaster.cs),
[QuotesHub.cs](services/api/Marketlens.Api/Quotes/QuotesHub.cs) and
[liveQuotes.ts](apps/web/src/api/liveQuotes.ts), and the design is written up in
[docs/features/live-quotes.md](docs/features/live-quotes.md).

### Running with no API keys, inside free-tier limits

I wanted `docker compose up` to work for someone who has no provider account. Currencies and
crypto come from two providers that need no key. Stocks need a Finnhub key, so without one a
sample feed supplies stock prices, and the interface labels them as sample data. Each provider
sits behind one adapter, and each worker retries with a delay that doubles from 1 second to
60 seconds, with 20% jitter, and never retries sooner than the provider's `Retry-After`.

The code is in [SampleStockFeed.cs](services/api/Marketlens.Api/MarketData/SampleStockFeed.cs)
and [ProviderBackoff.cs](services/api/Marketlens.Api/MarketData/ProviderBackoff.cs). The decision
is [ADR 0004](docs/adr/0004-provider-adapters.md), and
[docs/provider-terms.md](docs/provider-terms.md) lists each provider's limits.

### Forecast ranges that hold as often as they say

The first version used the statistical models' own intervals. On real coin prices the "80%" range
held 90% of the time, so it was too wide to be useful. I replaced it with a calibrated range: for
every past day, the code measures how far the price moved over the next one to seven steps,
divides by the volatility known on that day, and takes the 80% and 95% quantiles of those scores.
Today's volatility scales them back into a price range. On 52 out-of-sample weeks the 80% range
then held 79% of the time for coins and about 81% for currencies. I measured those figures on
2026-11-09 and recorded them in the forecast documentation. They are not recomputed in CI.

Calibration is measured the same way in production. An eight-week rolling backtest counts the
share of real closes that fell inside the 80% range, with each window calibrated only on earlier
closes, and compares the typical miss with the "no change" baseline. Once the app's own stored
forecasts cover those eight weeks, the track record comes from them.

The code is in [backtest.py](services/forecaster/forecaster/backtest.py),
[forecast.py](services/forecaster/forecaster/forecast.py) and
[ForecastEvaluator.cs](services/api/Marketlens.Api/Forecasts/ForecastEvaluator.cs). The decision
is [ADR 0005](docs/adr/0005-stateless-forecaster.md).

### Keeping three languages on one contract

The front end is TypeScript, the API is C# and the forecaster is Python, so a renamed field can
break a caller without a compile error. The API's OpenAPI document is committed as
[services/api/openapi/v1.json](services/api/openapi/v1.json). A test compares it with the document
the running API serves and fails on any difference. The TypeScript types in
[schema.ts](packages/shared/src/api/schema.ts) are generated from that file, and CI fails if the
generated file is stale. Between the API and the forecaster, both test suites read the same
recorded request and response in
[services/forecaster/tests/contract/](services/forecaster/tests/contract/).

The tests are [OpenApiContractTests.cs](services/api/Marketlens.Api.Tests/Http/OpenApiContractTests.cs)
and [ForecasterContractTests.cs](services/api/Marketlens.Api.Tests/Forecasts/ForecasterContractTests.cs).

### Crypto prices in real dollars

Binance quotes every coin in USDT, which drifts up to about 0.2% from the dollar. Counting 1 USDT
as 1 USD made prices differ from what other sites show. Ingestion now multiplies each Binance
price by Frankfurter's daily USDT rate before anything else reads it, and a migration re-priced
the stored history. The decision and the rejected alternatives are in
[ADR 0007](docs/adr/0007-usdt-priced-in-usd.md).

## Testing

| Level | What it covers | Tools | Tests |
|---|---|---|---|
| Unit, web | Live quote store, chart maths, keyboard focus, watchlist | Vitest | 27 |
| Unit, shared package | Number and date formatting, translations complete in 3 languages, design tokens | Vitest | 60 |
| Unit, forecaster | Baseline rule, calibrated coverage on simulated prices, HTTP contract | pytest | 24 |
| Unit and integration, API | Conversion maths, provider adapters against recorded responses, endpoints, the SignalR hub with a real client, the forecast schedule | xUnit v3, Testcontainers | 269 |
| Contract | Committed OpenAPI document equals the served one; shared forecaster fixtures | xUnit v3, pytest | counted above |
| End to end and accessibility | 13 user flows, and an axe scan of 9 pages in light and dark themes | Playwright, axe | 31 |

The API suite starts one PostgreSQL 17 container with Testcontainers and answers provider calls
from files in [Fixtures/](services/api/Marketlens.Api.Tests/Fixtures/), so it never calls a live
provider. The axe scans fail on any violation rated serious or critical.

How I checked these numbers on 2026-12-14:

- I ran the web, shared and forecaster suites locally. All 111 tests passed (27, 60 and 24).
- The 269 API tests need Docker, so their count comes from the latest CI run on `main` (commit
  `1ca5383`, 2026-12-05), where all 269 passed.
- The 31 Playwright tests are defined in [app.spec.ts](apps/web/e2e/app.spec.ts). They run
  against the Docker stack on a developer machine and are not part of CI.

CI ([ci.yml](.github/workflows/ci.yml)) runs four jobs on every pull request and push to `main`:
TypeScript (ESLint, Prettier, type check, tests, OpenAPI lint, generated files up to date), API
(`dotnet format`, build, tests), forecaster (Ruff, mypy, pytest) and a gitleaks secret scan. All
four passed on the latest run.

## Run it

There is no hosted demo. The free Finnhub and Twelve Data plans do not allow public display of
their data ([docs/provider-terms.md](docs/provider-terms.md)), so the app runs locally.

With [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed:

```sh
docker compose up --build
```

Then open <http://localhost:8080>. Compose starts four services: PostgreSQL, the API, the
forecaster, and nginx serving the web app. No API keys are needed. Price history and forecast
ranges fill in during the first few minutes. To add provider keys, copy `.env.example` to `.env`,
where every variable is described.

### Working on the code

You need Docker Desktop, [Node.js](https://nodejs.org/) 24+, the
[.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and
[uv](https://docs.astral.sh/uv/). Run the database in Docker and the rest locally, each in its own
terminal from the repository root:

```sh
docker compose up -d postgres
npm install

cd services/forecaster && uv run uvicorn forecaster.app:app --port 8001   # forecaster
cd services/api && dotnet run --project Marketlens.Api                    # API on :5080
npm run dev -w @marketlens/web                                            # web on :5173
```

`dotnet run` does not read `.env`, so set provider keys as environment variables in that terminal.

Requests to try against the API:

```sh
curl "localhost:5080/api/v1/conversions?from=crypto:BTC&to=fiat:TND&amount=0.25"
curl "localhost:5080/api/v1/quotes?keys=crypto:BTC,fiat:EUR,stock:AAPL&in=fiat:EUR"
curl "localhost:5080/api/v1/assets/crypto:BTC/history?range=1D"
curl "localhost:5080/api/v1/assets/crypto:BTC/forecast?in=fiat:EUR"
curl "localhost:5080/api/v1/status"
```

Error types are listed in [docs/api/problems.md](docs/api/problems.md), and each feature has a
walkthrough in [docs/features/](docs/features/README.md).

End-to-end tests run against the Docker stack:

```sh
docker compose up -d --build
npx playwright install chromium        # once
npm run test:e2e -w @marketlens/web
```

## Data sources and license

Exchange rates come from [Frankfurter](https://frankfurter.dev), crypto prices from Binance public
market data, coin logos from [CoinGecko](https://www.coingecko.com), stock prices, news and key
figures from [Finnhub](https://finnhub.io), stock history from
[Twelve Data](https://twelvedata.com), and annual revenue and net income from SEC EDGAR filings.
Each free tier has its own limits and terms, so check them before running a public instance.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) to contribute or report a
vulnerability. The code is MIT licensed: see [LICENSE](LICENSE).
