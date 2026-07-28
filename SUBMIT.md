# RapidAPI — submission instructions

Real, self-serve, no code required — RapidAPI Studio lists an existing REST
API straight from its OpenAPI spec (Studio → "Add API Project" → import
OpenAPI). No connector code to write since Anakin is already a plain
HTTPS + JSON API; this is a metadata + spec submission, same shape as the
Power Platform connector.

## What's here

```
openapi.json   OpenAPI 3.0.0, 32 operations across 30 endpoint paths —
               full coverage of Anakin's 21 API capabilities: scrape, map,
               crawl, search, agentic search, Wire (discover/catalog/run/
               identities/login/build), monitoring, AI visibility, browser
               sessions, and browser automation
README.md      what it is, endpoint coverage, why OpenAPI 3.0
```

No `apiProperties.json`/connection-parameter file — RapidAPI doesn't use a
separate properties file the way Power Platform does. Studio derives the
security UI directly from `components.securitySchemes` in the OpenAPI
document itself, set during import.

## Import steps (needs the account owner — a RapidAPI account)

1. Go to `rapidapi.com/studio` (or `[your hub]/studio`) and sign in.
2. Click **Add API Project** → choose **Personal** (or a team) → give it a
   name (e.g. "Anakin") and category (AI / Data).
3. Under import options, pick **OpenAPI** and upload `openapi.json`.
   RapidAPI de-references local `$ref`s automatically; this spec uses only
   local refs (no remote `$ref`s — RapidAPI explicitly doesn't support
   those), so this should import cleanly.
4. Confirm the **base URL** RapidAPI pulls from `servers[0].url`
   (`https://api.anakin.io/v1`) on the Endpoints tab — override there if
   Studio doesn't read it automatically from a fresh import.
5. Confirm the **security scheme**: RapidAPI should read
   `components.securitySchemes.ApiKeyAuth` (`apiKey`, `in: header`,
   `name: X-API-Key`) and expose it as the project's auth configuration.
   Per RapidAPI's own docs, an OAS security policy is applied at the whole
   API-project level (not per-endpoint) — correct here since every
   operation in this spec requires the same `X-API-Key` header.
6. Fill in the Hub Listing tab: long description, anakin.io as the website
   link, terms-of-use link (`https://anakin.io/privacy` or a dedicated
   terms page), logo.
7. Set pricing plans (a free tier mirroring the 500-credit signup grant is
   the natural fit, then paid tiers) and **publish** to the marketplace.

## Verified, not assumed

- `openapi.json` parses as valid JSON
  (`python3 -c "import json; json.load(open('openapi.json'))"` — clean).
- The original 3 operations' field names, response shapes, and default
  values (`country: "us"`, `useBrowser`/`generateJson`/`forceFresh: false`,
  `limit: 5`, `useBrowser: true` for agentic search) are read from the
  SDK's own ground truth — `anakin-py/src/anakin/client.py` (`scrape`,
  `search`, `agentic_search` methods) and `anakin-py/src/anakin/models.py`
  — not guessed. This includes the one deliberate asymmetry carried over
  from the already-verified `power-platform-anakin/apiDefinition.swagger.json`:
  the scrape submit response uses `jobId` (camelCase) while the
  agentic-search submit response uses `job_id` (snake_case) — a real
  inconsistency in the live API across those two endpoints, not a typo.
- The 18 endpoints added for full coverage (map, crawl, all 7 Wire
  operations, all 4 monitoring operations, both AI-visibility operations,
  both browser-session operations, and browser automation) are sourced
  directly from `anakin-mcp`'s own REST client and tool implementations —
  `anakin-mcp/src/client.ts` (request bodies, defaults, response
  interfaces, endpoint paths) and `anakin-mcp/src/tools/{map,crawl,wire,
  monitor,ai-visibility,sessions,browser-task}.ts` (full parameter sets,
  including every `monitor_create` field). Fields whose real shape is
  untyped/free-form in the client (e.g. Wire catalog/identity responses,
  monitor-change entries) are modeled as open objects
  (`additionalProperties: true`) rather than invented — consistent with
  their `unknown`/`Record<string, unknown>` types in `client.ts`. Per the
  task's explicit instruction, `browser_task`'s `secret_values` field
  (credential injection) is intentionally NOT exposed in the spec, mirroring
  `anakin-mcp`'s own omission of it for the same reason (a secret passed
  through a tool call is compromised on entry).
- The RapidAPI-supported-OpenAPI-versions claim (`2.0, 3.0.0, 3.0.1,
  3.0.2`) and the Studio import flow (Add API Project → OpenAPI upload →
  Endpoints/base-URL tab → security scheme → Hub Listing → publish) were
  pulled live from `docs.rapidapi.com/v2.0/docs/add-an-api-basics` and
  `docs.rapidapi.com/docs/adding-and-updating-openapi-documents`, not
  assumed from general OpenAPI knowledge.
- Security-scheme import behavior — RapidAPI applies an OAS security
  policy at the whole-project level, and only local (not remote) `$ref`s
  are supported on import — is stated explicitly in RapidAPI's own docs,
  confirmed live; this spec avoids remote `$ref`s to stay compatible.
  All 106 `$ref`s in the extended spec (including nested schema-to-schema
  refs, e.g. `WireJobStatus` → `WireJobError`) resolve to a declared
  `components.schemas` entry — checked programmatically, not by eye.
- Every operation has a unique `operationId`, at least one tag drawn from
  the top-level `tags[]` list, and every response declares a
  `description` plus a `content.application/json.schema` — checked
  programmatically across all 32 operations / 30 paths.

## Not done

- **Never run through RapidAPI's own Studio import UI** — that requires a
  live RapidAPI account, which this session doesn't have. The full import
  → base-URL confirmation → security-scheme confirmation → publish flow
  above is documented from RapidAPI's own docs, not exercised end-to-end.
- **Not run through a dedicated OpenAPI schema linter** (e.g.
  `openapi-spec-validator`). Installing it was attempted twice for this
  extension — once via system pip (blocked by Homebrew's
  externally-managed-environment guard, PEP 668) and once via a throwaway
  venv (`pip install` hung well past its own `--timeout 15` for over two
  minutes with no output, then was killed) — the same network restriction
  hit by every other Python-packaging step this session. Verified instead
  by (1) well-formed-JSON parsing and (2) a custom structural-review
  script that walks the entire document, resolves every `$ref`, and
  confirms every operation/response is complete (see the bullet above) —
  a stronger manual check than the original 3-operation spec had, though
  still not a substitute for a real OpenAPI 3.0 schema validator.
- **No live request ever made against `api.anakin.io`** — schemas are
  derived from source (`anakin-py`'s `client.py`/`models.py` for the
  original 3 operations, `anakin-mcp`'s `client.ts`/`tools/*.ts` for the
  18 added here), not from observing real HTTP responses in this session.
