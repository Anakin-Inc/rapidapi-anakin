# rapidapi-anakin

[RapidAPI](https://rapidapi.com) listing for [Anakin](https://anakin.io) —
web scraping, site mapping/crawling, AI-powered search and deep research,
Wire (hundreds of pre-built site automations), website change monitoring,
AI-visibility comparison, browser sessions, and AI browser automation. Built
as a **Studio import**: RapidAPI Studio can list an existing REST API
directly from an OpenAPI spec, no proxy code required, since Anakin's API is
already a plain HTTPS + JSON REST service.

## What's here

```
openapi.json   OpenAPI 3.0.0 spec — 32 operations across 30 endpoint paths,
               covering all 21 of Anakin's API capabilities
SUBMIT.md      exact Studio import steps + what's verified vs not
```

## Endpoints covered

Full coverage of Anakin's public REST API — every capability the
[anakin-mcp](https://github.com/Anakin-Inc/anakin-mcp) server exposes:

- **Scrape** — `POST /url-scraper` (submit) + `GET /url-scraper/{jobId}`
  (poll): extract a page as markdown or AI-structured JSON.
- **Map** — `POST /map` (submit) + `GET /map/{jobId}` (poll): discover a
  site's URL structure.
- **Crawl** — `POST /crawl` (submit) + `GET /crawl/{jobId}` (poll):
  bulk-fetch markdown across many pages of a site.
- **Search** — `POST /search`: synchronous AI-powered web search with
  citations, no polling.
- **Agentic Search** — `POST /agentic-search` (submit) +
  `GET /agentic-search/{jobId}` (poll): multi-stage AI research — search,
  scrape citations, extract structured data.
- **Wire** — `GET /wire/resolve`, `GET /wire/catalog[/{slug}]`,
  `POST /wire/task` + `GET /wire/jobs/{jobId}`, `GET /wire/identities`,
  `POST /wire/login`, `POST /wire/build-request`: discover, run, and manage
  hundreds of pre-built read/write automation actions across sites like
  Amazon, Walmart, LinkedIn, and Airbnb.
- **Monitoring** — `POST /monitors`, `GET /monitors[/{id}]`,
  `GET /monitors/{id}/changes`, `POST /monitors/{id}/pause|resume|run`,
  `DELETE /monitors/{id}`: scheduled page/site/Wire-action watchers with
  webhook/email alerting.
- **AI Visibility** — `GET /ai-visibility/sources`,
  `POST /ai-visibility/search` + `GET /ai-visibility/search/{search_id}`:
  compare how multiple AI answer engines respond to the same question.
- **Browser Sessions** — `GET /sessions`, `DELETE /sessions/{id}`: saved
  encrypted login states reused by Scrape, Crawl, Monitoring, and Browser
  Automation.
- **Browser Automation** — `POST /ai/evaluate` (submit) +
  `GET /ai/jobs/{workflow_id}` (poll): natural-language AI agent driving a
  real cloud browser.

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
name first). The original 3-endpoint-pair baseline was modeled on the
already-verified Swagger 2.0 spec at
`../power-platform-anakin/apiDefinition.swagger.json` and converted to
OpenAPI 3.0 shape rather than reused verbatim; the 18 endpoints added since
follow that same field-naming and response-shape convention, sourced
directly from `anakin-mcp`'s own client/tool implementation
(`src/client.ts`, `src/tools/*.ts`) rather than re-derived independently.
