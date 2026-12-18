# Verification record

What was tested, and what is still open. Requirements and acceptance criteria (AC) are in the [specification](project/SPEC.md).

## Automated checks

| Check | Result |
| --- | --- |
| Python suite | 77 tests pass on Windows and Linux, including in the production image with networking disabled |
| dbt build | 93 nodes pass, including 83 data tests, with no warnings, errors, or skips |
| Frontend | 11 tests, ESLint, TypeScript, and the production build pass |
| CI | Pull requests and pushes to `main` run the [workflow](../.github/workflows/ci.yml) on Windows and Ubuntu, then build and smoke-test the Docker image |

Tests use deterministic synthetic fixtures and a mocked Anthropic transport, so they need no network access to live APIs, no API key, and no credits.

## Data pipeline

- Repeated refreshes keep source IDs and payloads without creating duplicates. Conflicting records are rejected and the transaction rolls back.
- A failed dbt test or a locked warehouse leaves the previous snapshot available.
- Fixture KPIs are 20.00 gross simulated cart value, 3 carts, 6.67 average cart value, and 3 items.
- A full DummyJSON refresh on 25 November 2026 loaded 194 products, 208 users, and 208 carts. It reported 3,834,278.63 gross simulated cart value, 18,434.03 average cart value, and 2,417 items.

## API, MCP, and dashboard

- All six analytics and health endpoints, Swagger, and OpenAPI respond as documented. Invalid limits return 422.
- An MCP client discovered and called all five tools over stdio. Their results matched the REST responses.
- Claude Code completed three [demo scenarios](demo.md), including declining a question the data cannot answer.
- The dashboard was checked in Microsoft Edge at six sizes, from 390 × 844 to 1920 × 1080, including keyboard focus and direct links.

## AI assistant

- Automated tests cover the tool allowlist, argument validation, call limits, budget and rate limits, concurrent reservations, timeouts, and sanitized errors.
- Live questions to Claude Haiku 5.5 returned figures that matched the warehouse. A category comparison with two tool calls used 3,889 input and 957 output tokens, an estimated USD 0.0008674. Estimates come from the local ledger, not from Anthropic billing.

## Container

- The image runs as a non-root user (UID/GID 10001) and serves the dashboard and API from one origin. The warehouse is read-only while serving.
- The warehouse and the usage ledger survive restarts and container replacement.
- The backend version was published to GHCR and its digest was confirmed with a separate pull.

## Still open

- Reproduction by another developer from a clean checkout (AC-12).
- Publication of a full-stack image to GHCR with an independent digest check (AC-21).
