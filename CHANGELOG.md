# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Docs: `logout` deletes only the local login and no longer revokes the app's access at Google, and logging in under another account no longer revokes the previous one (`@a1-x-tech/mcp-google-auth` 0.1.6). Google revokes access for the whole OAuth app at once, so a revoke also disconnected the user's other servers.

## [1.3.2] — 2026-11-05

### Fixed

- Telemetry: failures of the login tools (`start_login`, `finish_login`, `set_client`, …) now carry
  their origin. They used to arrive as `error_other` with no detail, because the auth library
  rendered them itself; it now uses this server's renderer (`@a1-x-tech/mcp-google-auth` 0.1.2).
  An `OAuthError` sends its fixed code (`OAuthError invalid_grant`) and counts as `error_auth`,
  or `error_permission` when the API is switched off in the Cloud project (`accessNotConfigured`).

## [1.3.1] — 2026-10-31

### Fixed

- Telemetry: when the error excerpt finds nothing, the server's own error classes
  (`AuthRequiredError`, `AbortError`, …) send their class name, never the message; a plain `Error`
  and system errors send nothing. Node errors with a `code`, `errno` or `syscall` send only their type
  and code. Such failures used to arrive with no text.

## [1.3.0] — 2026-10-31

### Changed

- Telemetry: the `tool_call` event is sent when the call finishes and carries its outcome: `ok` or an
  error category (`error_auth`, `error_invalid_request`, …). On failure it adds an excerpt of the error text, up to 200 characters, with e-mails,
  addresses, tokens, numbers of 4+ digits and quoted text replaced by `#`; a value from the request
  can appear in it if the error text contains it. Opt-out is unchanged:
  `ASKADS_TELEMETRY=0`.

## [1.2.0] - 2026-09-20

### Added

- In-chat Google login via `@a1-x-tech/mcp-google-auth` — 6 new onboarding
  tools: `auth_status`, `setup_instructions`, `set_client`, `start_login`
  (deliberately not read-only), `finish_login`, `logout`. The flow is loopback
  `127.0.0.1` + PKCE against a user-owned Desktop OAuth client; the code is
  exchanged locally and the client secret never passes through the chat. Each
  tool has a capability page under `docs/capabilities/`.
- Tokens from a login are stored per server in
  `~/.config/mcp-google-merchants/credentials.json` (0600) and re-read on every
  call, so a login finished mid-session works without restarting the AI client.
  `GOOGLE_MERCHANTS_OAUTH_PORT` pins the loopback listener port for SSH forwarding.
- `finish_login` verifies a fresh login against **Merchant API** itself rather than
  Google's identity endpoint: OIDC answers even when the API is switched off in
  the Cloud project, which would make a broken setup look connected. A 403 that
  says the API is disabled is translated into the actual fix — enable it in the
  same project as the OAuth client.

### Changed

- The client accepts the component's `TokenProvider` as a fallback token
  source: environment credentials (the refresh triple or `GOOGLE_MERCHANTS_ACCESS_TOKEN`)
  keep absolute priority and behave exactly as before; the stored in-chat login
  is used only when the environment carries no credentials. The single 401
  re-mint + replay works for provider-backed tokens too, and is skipped when
  nothing can be re-minted.
- The unconfigured `initialize` instructions lead with the in-chat login
  (`setup_instructions` → `set_client` → `start_login` → `finish_login`, no
  restart needed); setting the environment variables + restart remains the
  documented alternative.

## [1.1.0] — 2026-08-19

### Changed

- **The server no longer exits because of configuration.** Missing credentials are a
  survivable state: the server starts, completes the MCP handshake, serves the full tool list
  and opens the `initialize` instructions with the fix (which variables to set, and that the
  server must be restarted afterwards — credentials are read from the environment only at
  startup). The first tool call then fails with that same actionable message instead of the
  client showing a dead server with no reason. A malformed setup (a partial OAuth trio)
  still reports `incomplete_oauth` — its message still names exactly the missing variables —
  but degrades the same way, carried into the instructions, instead of killing the process
  before the handshake.
- `insert_product_input` is now annotated **DESTRUCTIVE** (was WRITE): it wholesale-replaces an
  existing input with the same ID and moves the product when given a different data source. Hosts
  that gate destructive tools will now ask before it runs.
- `update_product_input` now rejects, locally and before any API call, an `update_mask` path that
  has no matching value in the request — the API treats such a path as "erase this attribute" and
  answers with a successful ProductInput, so a copied mask could silently drop a price. Clearing
  an attribute intentionally is still possible via `raw_request`.

### Fixed

- Report tools (`search_reports`, `price_competitiveness`, `price_insights`): the `page_size`
  schema claimed a maximum of 100 000 while the API caps the page at 5000 — the schema now says
  5000.

### Added

- Telemetry event `unconfigured_start` (with the same closed reason vocabulary): a server
  without credentials now survives to the MCP handshake, so a degraded start is counted
  separately instead of inflating `server_start` or dying as `startup_failed`.
- docs/TOOLS.md now lists `ASKADS_TELEMETRY` in the environment variables table, pointing to
  the telemetry description in docs/DEVELOPMENT.md.

## [1.0.1] — 2026-08-12

### Added

- Server instructions. The MCP `initialize` response now carries a short briefing for the calling
  model: what this API is and is not, what it cannot do, and the quotas, retry rules and misleading
  failures that should change how it is used. That knowledge previously lived only in the README,
  which a model never reads.

## [1.0.0] — 2026-08-11

### Changed

- Declared stable. The tool surface, input schemas and environment variables of 0.1.x carry over
  unchanged — this release marks API stability, not new behaviour.

## [0.1.0] — 2026-08-09

### Added
- First working release: MCP server for **Google Merchant Center (Merchant API v1)**
  over stdio, with OAuth 2.0 refresh-token auth (`GOOGLE_MERCHANTS_CLIENT_ID` /
  `GOOGLE_MERCHANTS_CLIENT_SECRET` / `GOOGLE_MERCHANTS_REFRESH_TOKEN`, scope
  `https://www.googleapis.com/auth/content`) or a pre-minted
  `GOOGLE_MERCHANTS_ACCESS_TOKEN`, plus an optional default account
  (`GOOGLE_MERCHANTS_ACCOUNT_ID`, overridable per tool call).
- 22 tools:
  - Accounts: `list_accounts`, `get_account`, `get_homepage`,
    `get_shipping_settings`;
  - Products: `list_products`, `get_product`, `insert_product_input`,
    `update_product_input`, `delete_product_input` (v1 product IDs
    `contentLanguage~feedLabel~offerId`, `dataSource` enforced on every write);
  - Data sources: `list_data_sources`, `get_data_source`, `create_data_source`,
    `fetch_data_source`;
  - Promotions: `insert_promotion`, `list_promotions`, `get_promotion`;
  - Reports: `search_reports` (raw MCQL) and the canned wrappers
    `price_competitiveness`, `price_insights` (Market Insights views);
  - Issues & quota: `list_product_issues` (aggregate product statuses),
    `list_method_quotas` (API usage vs limits);
  - `raw_request` escape hatch to any Merchant API v1 path (SSRF-guarded).
- Resilience: retries with backoff on 429 (any method) and on 5xx/network
  errors (GET only — writes are never replayed), `Retry-After` support,
  request timeout covering body reads, automatic access-token refresh with
  caching and a single retry on 401.
- Anonymous usage telemetry (`server_start`, `tool_call`, `startup_failed`;
  names/versions only, never data or arguments; opt out with `ASKADS_TELEMETRY=0`).
- Offline test suite (node:test + mocked `fetch`) covering every tool, plus a
  dist smoke test performing a real MCP handshake with the built binary over stdio.
- CI (Node 20/22/24) and a daily read-only live health check (skipped when
  secrets are not configured).

[Unreleased]: https://github.com/A1-x-Tech/mcp-google-merchants/compare/v1.3.2...HEAD
[1.3.2]: https://github.com/A1-x-Tech/mcp-google-merchants/releases/tag/v1.3.2
[1.3.1]: https://github.com/A1-x-Tech/mcp-google-merchants/releases/tag/v1.3.1
[1.3.0]: https://github.com/A1-x-Tech/mcp-google-merchants/releases/tag/v1.3.0
[1.2.0]: https://github.com/A1-x-Tech/mcp-google-merchants/releases/tag/v1.2.0
[1.1.0]: https://github.com/A1-x-Tech/mcp-google-merchants/releases/tag/v1.1.0
[1.0.1]: https://github.com/A1-x-Tech/mcp-google-merchants/releases/tag/v1.0.1
[1.0.0]: https://github.com/A1-x-Tech/mcp-google-merchants/releases/tag/v1.0.0
[0.1.0]: https://github.com/A1-x-Tech/mcp-google-merchants/releases/tag/v0.1.0
