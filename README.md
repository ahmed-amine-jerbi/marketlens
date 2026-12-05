# Marketlens

![Marketlens: live prices, any conversion, clear charts](docs/images/banner.svg)

Marketlens shows live prices for currencies, cryptocurrencies, US stocks and world-index ETFs,
converts between any two of them, and charts their history. Every price says where it came from
and how old it is. It's for information only, not financial advice.

![Converting ETH to euros, opening Bitcoin, reading its seven-day forecast range and comparing two points on the chart](docs/images/marketlens-preview.webp)

https://github.com/user-attachments/assets/e1d4e504-5602-4c4c-a0a7-cd8dff833a9f

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/screenshot-home-dark.png">
  <img alt="The Marketlens home page: a watchlist with Bitcoin, Ethereum, the euro and an S&P 500 ETF, each with its live price, change and freshness, the day's biggest crypto moves, and a converter showing 1 BTC in US dollars." src="docs/images/screenshot-home-light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/screenshot-asset-dark.png">
  <img alt="The Bitcoin page: the live price with its 24-hour change, a one-month price chart that hands over to a shaded seven-day forecast range, the sentence saying how often past ranges held, and the converter." src="docs/images/screenshot-asset-light.png">
</picture>

## What it does

- Live prices for 161 currencies, 30 major coins plus Tether, and 50 US stocks and index ETFs.
  Crypto updates every second; currencies use the daily reference rates central banks publish.
- Convert any amount between any two assets: BTC → USD, EUR → JPY, ETH → BTC.
- Charts from one day to five years. Prices, charts and conversions show in the currency you pick.
- A seven-day forecast range on each asset page, with how often past ranges held and whether the
  model beat just assuming no change. See [how forecasts work](docs/features/forecasts.md).
- Key figures (market cap, ratios, five years of revenue and net income) and news on stock pages,
  plus a News page. Both need a Finnhub key.
- A watchlist saved in your browser, no account needed.
- English, French and German (picked from your browser, changeable any time), light and dark themes.
- Every price is labelled live, delayed, daily or sample data. Without stock API keys, stocks run
  on clearly marked sample data, so the app works with no keys at all.

Binance quotes every coin in USDT, which drifts up to about 0.2% off the dollar. Rather than count
1 USDT as 1 USD, I convert crypto prices at Frankfurter's daily USDT rate so they match what other
sites show ([ADR 0007](docs/adr/0007-usdt-priced-in-usd.md)).

## Architecture

```mermaid
graph LR
  Web["Web app<br/>React + Vite"] -- "REST + live updates (SignalR)" --> API
  API["API<br/>ASP.NET Core 10"] --> DB[("PostgreSQL 17")]
  API -- "daily closes" --> Forecaster["Forecaster<br/>Python, statsforecast"]
  API -- "one connection per provider" --> Providers["Frankfurter · Binance · CoinGecko<br/>Finnhub · Twelve Data · SEC EDGAR"]
```

The API is the only thing that talks to data providers. Free tiers allow one WebSocket per key, so
it keeps one upstream connection per provider, fans prices out to every viewer, and does every
conversion. The web app only displays and formats. In Docker, nginx serves the web app and puts
the API behind the same address.

The forecaster is a small internal Python service with no database and no public port. Once a day
per asset the API sends it the daily closes and stores the forecast it gets back. Price forecasts
are often no better than "no change", which is why it returns a range and a backtest against that
baseline instead of a single predicted price ([ADR 0005](docs/adr/0005-stateless-forecaster.md)).

If you're new to the code, the [project guide](docs/project-guide.md) walks through the
technologies and what each part does. There's more in [docs/architecture.md](docs/architecture.md)
and the decision records in [docs/adr/](docs/adr/).

## Repository layout

```text
apps/web/              web app (React, Vite, Tailwind)
packages/shared/       design tokens, UI strings, formatting and generated API types
services/api/          ASP.NET Core API and its tests (Marketlens.slnx)
services/forecaster/   Python forecasting service (FastAPI, statsforecast) and its tests
docs/                  architecture, decision records, feature walkthroughs, API errors
```

## Running it

You only need [Docker Desktop](https://www.docker.com/products/docker-desktop/):

```sh
docker compose up --build
```

Then open <http://localhost:8080>. The first build takes a few minutes. After that, currency and
crypto history fills in within a minute or two, and forecast ranges show up over the next few
minutes (coins first, about 240 assets in all). No API keys are needed; to add some, copy
`.env.example` to `.env`, where every variable is described.

### Working on the code

You'll need Docker Desktop, [Node.js](https://nodejs.org/) 24+, the
[.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and
[uv](https://docs.astral.sh/uv/) for the forecaster. Start the database in Docker and run the rest
locally, each in its own terminal from the repo root:

```sh
docker compose up -d postgres
npm install

cd services/forecaster && uv run uvicorn forecaster.app:app --port 8001   # forecaster
cd services/api && dotnet run --project Marketlens.Api   # API on http://localhost:5080
npm run dev -w @marketlens/web                           # web on http://localhost:5173
```

The Vite dev server proxies `/api` and `/hubs` to the API, the same way nginx does in Docker.
`dotnet run` doesn't read `.env`, so set provider keys as environment variables in that terminal.

Some requests to try against the API:

```sh
curl "localhost:5080/api/v1/conversions?from=crypto:BTC&to=fiat:TND&amount=0.25"
curl "localhost:5080/api/v1/quotes?keys=crypto:BTC,fiat:EUR,stock:AAPL&in=fiat:EUR"
curl "localhost:5080/api/v1/assets/crypto:BTC/history?range=1D"
curl "localhost:5080/api/v1/assets/crypto:BTC/forecast?in=fiat:EUR"
curl "localhost:5080/api/v1/status"
```

The full contract is [services/api/openapi/v1.json](services/api/openapi/v1.json), which the API
also serves at `/openapi/v1.json`, and a test fails if the two drift apart. After an intended API
change, run the API tests once with `MARKETLENS_UPDATE_OPENAPI=1` to rewrite the file, then
`npm run generate:api` for the TypeScript types. Error types are in
[docs/api/problems.md](docs/api/problems.md) and each feature has a walkthrough in
[docs/features/](docs/features/README.md).

## Checks

```sh
npm run lint && npm run typecheck && npm test                    # TypeScript (web + shared)
cd services/api && dotnet format --verify-no-changes && dotnet test
cd services/forecaster && uv run ruff check && uv run mypy && uv run pytest
```

The API tests start PostgreSQL with Testcontainers, so Docker has to be running. End-to-end and
accessibility tests (Playwright, with axe scans of every page in light and dark) run against the
Docker stack:

```sh
docker compose up -d --build
npx playwright install chromium        # once
npm run test:e2e -w @marketlens/web
```

CI runs the lint, type and unit checks for all three languages, checks that the generated API
types and token CSS are up to date, and runs a gitleaks secret scan, on pull requests and pushes
to main.

## Data sources

Exchange rates from [Frankfurter](https://frankfurter.dev), crypto prices from Binance public
market data, coin logos from [CoinGecko](https://www.coingecko.com), stock prices, news and key
figures from [Finnhub](https://finnhub.io), stock history from [Twelve Data](https://twelvedata.com)
and annual revenue and net income from SEC EDGAR filings. Each free tier has its own limits and
terms, so check them before running a public instance.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) if you want to contribute
or report a vulnerability. MIT licensed, see [LICENSE](LICENSE).
