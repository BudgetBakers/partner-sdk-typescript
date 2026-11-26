# Changelog

All notable changes to this SDK are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
SDK adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Earlier versions were distributed only as downloads from the documentation
site.

## [Unreleased]

### Added

- `Connection.refreshState`: the state of the newest data fetch (`running`,
  `succeeded` or `failed`), `null` when none has been recorded.

## [0.3.0] - 2026-11-13

### Added

- `Connection.lastRefreshedAt` and `nextRefreshPossibleAt`: the last
  successful data fetch (create, reconnect or refresh) and the earliest time a
  manual refresh is accepted.
- `RefreshAccepted.connectionId`: the connection being refreshed.
- `EnrichmentCategory.categoryKey` and `subcategoryKey`: the stable technical
  keys of the category and subcategory (e.g. `food_and_drinks`,
  `food_and_drinks__groceries`). The names are now filled, in English.

### Changed

- `connections.create`, `refresh` and `reconnect`, `connectSessions.create`
  and `get`, and `partner.getConfig` read the `{"data": ...}` envelope the
  partner API now answers on `/v2`, and still accept the bare body, so this
  version works before and after the API change. Return types are unchanged.
- `RefreshAccepted.nextRefreshPossibleAt` is `null` after a refresh is
  accepted: the cooldown is known only once the refresh finishes. Read the
  connection after `ConnectionRefreshSuccess`.
- A transaction that was not enriched when it was ingested (enrichment
  disabled for the partner at that time) now has a null enrichment instead of
  an UNKNOWN category.
- `Merchant.name` may be `null` when the merchant's name is not known.
- The connection lifecycle actions (`connections.create`, `delete`, `refresh`,
  `reconnect`, `revoke`) call their `/v2` paths. Request bodies are unchanged.

## [0.2.1] - 2026-10-08

### Added

- Published on npm as `@budgetbakers/partner-sdk`: `npm install
  @budgetbakers/partner-sdk` replaces installing the downloaded artifact.
  Your code does not change, and the downloads stay available.
- Registry package metadata: `repository`, `homepage` and `bugs` fields,
  `LICENSE` in the tarball, and separate type declarations for CommonJS
  consumers (`dist/index.d.cts`) in `exports`.

### Changed

- README rewritten for partners: install, a worked example, webhook
  verification, runtime behavior and links to the documentation site.
- Documentation comments no longer refer to internal design notes.

The client API, webhook verification and error types are unchanged since
0.2.0.
