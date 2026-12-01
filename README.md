<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query 400+ SaaS APIs Through Nango's Managed OAuth in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-nango/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-nango/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-nango/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-nango?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/nango/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-nango</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

[Nango](https://nango.dev) is an open-source unified API and managed-OAuth platform: it
holds and refreshes your users' credentials for 400+ APIs. This worker uses Nango as an
auth broker for DuckDB, read-only. You can audit the integration setup, read the records
Nango syncs stored, and call any brokered API through the Nango proxy. DuckDB only ever
holds your Nango secret key. Tokens stay in Nango.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/nango/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'nango' AS nango (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-nango'
);

-- The connections() result columns (binds only; create a nango secret and
-- drop LIMIT 0 for rows)
SELECT connection_id, provider_config_key, has_auth_error,
  credential_expires_at
FROM nango.main.connections()
LIMIT 0;

-- The proxy() result columns (binds only; create a nango secret and drop
-- LIMIT 0 for rows)
SELECT page, item_index, http_status, item
FROM nango.main.proxy('conn-1', 'github', '/user')
LIMIT 0;

-- Connections and broken (auth-error) connections per integration
SELECT provider_config_key, count(*) AS connections,
  count(*) FILTER (WHERE has_auth_error) AS broken
FROM nango.main.connections()
GROUP BY provider_config_key
ORDER BY connections DESC;
```

## Documentation

- **[Orchard: Query 400+ SaaS APIs Through Nango's Managed OAuth](https://query.farm/products/orchard/connectors/nango/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/nango/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (pushdown, schema typing, pagination, link safety, retries)
make test-sql                  # test/sql/nango.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
