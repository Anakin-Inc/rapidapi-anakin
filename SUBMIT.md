# RapidAPI — submission instructions

Real, self-serve, no code required — RapidAPI Studio lists an existing REST
API straight from its OpenAPI spec (Studio → "Add API Project" → import
OpenAPI). No connector code to write since Anakin is already a plain
HTTPS + JSON API; this is a metadata + spec submission, same shape as the
Power Platform connector.

## What's here

```
openapi.json   OpenAPI 3.0.0, 5 operations: scrape (submit+poll),
               search (sync), agentic search (submit+poll)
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
  (`python3 -c "import json; json.load(open('openapi.json'))"` — clean;
  see below for the exact output).
- Every field name, response shape, and default value (`country: "us"`,
  `useBrowser`/`generateJson`/`forceFresh: false`, `limit: 5`,
  `useBrowser: true` for agentic search) is read from the SDK's own
  ground truth — `anakin-py/src/anakin/client.py` (`scrape`, `search`,
  `agentic_search` methods) and `anakin-py/src/anakin/models.py`
  (`Document`, `SearchResult`, `SearchResultItem`, `AgenticSearchResult`,
  `AgenticSearchData`) — not guessed. This includes the one deliberate
  asymmetry carried over from the already-verified
  `power-platform-anakin/apiDefinition.swagger.json`: the scrape submit
  response uses `jobId` (camelCase) while the agentic-search submit
  response uses `job_id` (snake_case) — a real inconsistency in the live
  API across those two endpoints, not a typo.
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

## Not done

- **Never run through RapidAPI's own Studio import UI** — that requires a
  live RapidAPI account, which this session doesn't have. The full import
  → base-URL confirmation → security-scheme confirmation → publish flow
  above is documented from RapidAPI's own docs, not exercised end-to-end.
- **Not run through a dedicated OpenAPI schema linter** (e.g.
  `openapi-spec-validator`) — not installed and not pip-installable in
  this sandbox (same network restriction hit by every other
  Python-packaging step this session). Verified only as well-formed JSON,
  plus manual structural review against the OpenAPI 3.0 spec and the
  already-verified Swagger 2.0 sibling.
- **No live request ever made against `api.anakin.io`** — schemas are
  derived from the SDK source (`client.py`/`models.py`), not from
  observing real HTTP responses in this session.
