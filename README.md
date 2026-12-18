# Intelligent E-Commerce Data Platform

[![CI](https://github.com/nastja4/intelligent-ecommerce-data-platform/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nastja4/intelligent-ecommerce-data-platform/actions/workflows/ci.yml)

An end-to-end analytics platform for synthetic shopping cart data. It loads data from an API, transforms and tests it with dbt, and serves the results through a REST API, a React dashboard, and an AI assistant that answers questions using MCP tools.

It answers three questions: which products and categories contribute most to cart value, which customers have the most cart activity, and which products are running low on stock.

![Business overview with four KPI cards, a category ranking, and low-stock alerts](docs/screenshots/overview.png)

## Highlights

- **Safe data refresh.** Each refresh builds a new database file and publishes it only if all dbt tests pass. If a test fails, the previous data stays available.
- **Medallion architecture.** Raw JSON (Bronze), typed and validated views (Silver), and business tables (Gold), with 83 dbt data tests.
- **One source for every metric.** The REST API, the MCP server, and the AI assistant all use the same read-only queries.
- **AI assistant with limits.** It can call only five predefined tools, shows which ones it used, and stops at a fixed budget.
- **Tested delivery.** GitHub Actions tests on Windows and Linux, then builds and smoke-tests one Docker image.

## AI assistant

![AI assistant comparing the top three categories in a table](docs/screenshots/ai-assistant_3.png)

The assistant is optional and turned off by default. [More screenshots](docs/screenshots/README.md)

## Architecture

```mermaid
flowchart LR
    Source["DummyJSON API or synthetic fixtures"] --> Extract["Python extraction and transactional load"]
    subgraph Candidate["Candidate DuckDB file"]
        Bronze["Bronze · raw JSON tables"] --> Silver["Silver · typed dbt views"]
        Silver --> Gold["Gold · dbt analytical tables"]
    end
    Extract --> Bronze
    Gold --> Gate{"dbt tests and relation checks"}
    Gate -->|"Pass · replace file"| Published["Published DuckDB snapshot"]
    Gate -->|"Fail · discard candidate"| Previous["Previous snapshot stays available"]
    Published --> Queries["Shared read-only Python queries"]
    Queries --> REST["FastAPI · JSON and Swagger"]
    Queries --> MCP["MCP server · stdio"]
    MCP --> Claude["Claude Code"]
    REST --> Dashboard["React dashboard"]
    Dashboard --> Chat["FastAPI chat · optional"]
    Chat --> Ledger["SQLite usage ledger"]
    Chat <-->|"bounded Messages calls"| Provider["Anthropic · Claude Haiku 5.5"]
    Chat -->|"official MCP client"| MCP
```

| Area | Technology |
| --- | --- |
| Data pipeline | Python 3.12, HTTPX, DuckDB, dbt |
| API and AI | FastAPI, Pydantic, MCP Python SDK, Anthropic SDK, SQLite |
| Frontend | React, TypeScript, Vite |
| Quality and delivery | pytest, ESLint, Docker Compose, GitHub Actions, GHCR |

## Quick start

You need Docker with Compose (Docker Desktop, or Docker Engine 28 or newer). No API key is required.

```shell
git clone https://github.com/nastja4/intelligent-ecommerce-data-platform.git
cd intelligent-ecommerce-data-platform
docker compose --env-file .env.example build app
docker compose --env-file .env.example run --rm --no-deps refresh
docker compose --env-file .env.example up --detach app
```

Open the [dashboard](http://127.0.0.1:8000) or the [API documentation](http://127.0.0.1:8000/docs). This loads a very small test dataset. To see the data in the screenshots, [load the full dataset](docs/docker.md#load-the-full-dataset).

Stop the app with `docker compose --env-file .env.example down`. Your data is kept.

## Design decisions

- **DuckDB instead of a database server.** The dataset is small and read-only while serving, so one local file is enough and keeps setup simple. The [cloud portability notes](docs/cloud-portability.md) describe a move to a cloud warehouse.
- **Metrics live in dbt.** Business calculations are defined and tested once, not repeated in the API or the prompt.
- **The assistant has no free SQL access.** It calls fixed, parameterized queries through MCP, so its figures can be checked against the tool results.
- **Budget is reserved before each AI call.** The estimated cost is stored in SQLite first, so restarts or parallel requests cannot bypass the limit.

## Limitations

- The data is synthetic and covers one snapshot. Values are pre-discount cart values, not sales or revenue, and there are no trends over time.
- Refreshing is a manual step, and the app must be stopped while it runs.
- The app is meant for local use. Public hosting would need authentication, TLS, and managed secrets.

## Documentation

| Topic | Document |
| --- | --- |
| Run and develop | [Docker](docs/docker.md) · [Native development](docs/development.md) · [Frontend](frontend/README.md) |
| Data and API | [Data model](docs/data-model.md) · [REST API and MCP](docs/api-and-mcp.md) |
| AI | [Assistant](docs/ai-assistant.md) · [Claude Code demo](docs/demo.md) |
| Delivery | [CI/CD and releases](docs/ci-cd.md) · [Verification record](docs/verification.md) |
| Planning | [Specification](docs/project/SPEC.md) · [Implementation plan](docs/project/PLAN.md) |
