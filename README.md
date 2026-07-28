# rapidapi-anakin

[RapidAPI](https://rapidapi.com) listing for [Anakin](https://anakin.io) —
web scraping, AI-powered search, and multi-stage agentic research over
hundreds of popular sites. Built as a **Studio import**: RapidAPI Studio can
list an existing REST API directly from an OpenAPI spec, no proxy code
required, since Anakin's API is already a plain HTTPS + JSON REST service.

## What's here

```
openapi.json   OpenAPI 3.0.0 spec — 5 operations across 3 endpoint pairs
SUBMIT.md      exact Studio import steps + what's verified vs not
```

## Endpoints covered

- **`POST /url-scraper`** (submit) + **`GET /url-scraper/{jobId}`** (poll) —
  extract a page as markdown or AI-structured JSON.
- **`POST /search`** — AI-powered web search with citations. Synchronous,
  no polling.
- **`POST /agentic-search`** (submit) + **`GET /agentic-search/{jobId}`**
  (poll) — multi-stage AI research pipeline: search, scrape citations,
  extract structured data.

Anakin also exposes `/map`, `/crawl`, `/sessions`, and `/holocron` (Wire)
endpoints — out of scope for this first listing, matching the same 3-endpoint
baseline every other single-purpose integration built this session covers.

## Authentication

`X-API-Key` header, wired in the spec as an OpenAPI 3.0 `apiKey`-type
security scheme (`components.securitySchemes.ApiKeyAuth`, applied globally
via the root `security` array). Get a free key at
[anakin.io/dashboard](https://anakin.io/dashboard) — 300 credits, no card
required.

## Base URL

`https://api.anakin.io/v1` — set in `servers[0].url`.

## Why OpenAPI 3.0 (not Swagger 2.0)

RapidAPI's own docs (`docs.rapidapi.com/v2.0/docs/add-an-api-basics`,
confirmed live) list supported OpenAPI import versions as `2.0, 3.0.0,
3.0.1, 3.0.2` — both Swagger 2.0 and OpenAPI 3.0.x work. OpenAPI 3.0.0 was
chosen as the safer, more current baseline (3.0.x has cleaner
`requestBody`/`components.securitySchemes` handling than 2.0's `body`
parameter style, and 3.0.0 is the exact version string RapidAPI's docs
name first). Modeled on the already-verified Swagger 2.0 spec at
`../power-platform-anakin/apiDefinition.swagger.json` (same 3 endpoint
pairs, same field names) and converted to OpenAPI 3.0 shape rather than
reused verbatim.
