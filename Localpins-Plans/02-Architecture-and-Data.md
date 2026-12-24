# 02 | Architecture and data

Start with a modular Python application and a worker sharing PostgreSQL. Give each module a testable input and output. A new source should require a connector and fixture without changing search logic.

| Pillar | Input | Output |
|---|---|---|
| Acquisition | Webhook, export, feed or page | Validated content version and user interaction when applicable |
| Enrichment | Version plus permitted evidence | Proposed places, dishes, prices and claims with evidence references |
| Intelligence | Reviewed observations and preferences | Eligible offers, freshness and ranking features |
| Discovery | User intent and location context | Search results, pins, digests and later itineraries |

## Common connector contract

A connector normalizes one payload into zero or more records. A shared service owns persistence, deduplication and job scheduling. Polling connectors additionally manage cursors. Push receivers authenticate their request before normalization.

~~~json
{
  "schema_version": 1,
  "source_id": "pilot-source",
  "platform": "instagram",
  "external_id": "example-media-id",
  "acquisition_method": "direct_message",
  "content_type": "reel",
  "url": null,
  "title": "Example dinner roundup",
  "body": null,
  "author": null,
  "published_at": null,
  "collected_at": "2026-12-24T15:00:00Z",
  "metadata": {}
}
~~~

This fictional internal record illustrates missing fields. Preserve nulls. A stable external ID may be absent for an unresolved share. Use an event-scoped provisional key until identity is confirmed. Validate timestamps with timezone offsets and store UTC. Keep local timezones for recurring offers.

## Acquisition schema

| Table | Identity and rules |
|---|---|
| sources | Registry ID, platform, account or feed, city, permitted method, interval, cursor and health. |
| ingestion_events | Unique platform + receiver + external message ID for DMs. Record receipt, sanitized evidence reference and processing state. Split batched messages. |
| content | Canonical platform + content ID when known. Fall back to a normalized stable URL. Never merge items on title alone. |
| content_versions | Content ID + evidence hash. Ignore temporary URL tokens and collection timestamps in the hash. Preserve provenance and original publication date. |
| media_assets | Version, media type, access status, permitted reference and expiry. Restrict retention to authorized material. |
| user_interactions | User, event, content and action. A second deliberate share is a new interaction. A delivery retry is not. |
| processing_jobs | Version, task, processor revision, state, attempt count, lease and next retry. Unique work key prevents duplicate jobs. |

Use a join table for events delivering multiple items or repeated discoveries of one item. Track the publisher separately from the sender. Keep collected, published and processed timestamps distinct.

## Downstream schema

- **Places** represent physical branches. Store address, provider ID and coordinates when permitted. Require review for ambiguous branches.
- **Observations** link a version to a branch, claim, evidence excerpt or timestamp, confidence, extractor version and review decision. Roundups create many observations.
- **Offers** reference claims and include integer minor currency units, unit basis, validity, local weekdays, time windows and eligibility. Keep regular menu prices separate from temporary promotions.
- **Events** separate venues from occurrences. **Preferences** distinguish stated rules from behavioral signals. Add embeddings only once retrieval tests justify them.

## Implementation boundaries

Use Python 3.12, uv, FastAPI, Pydantic, HTTPX, SQLAlchemy and Alembic. Start with Docker Compose and a PostgreSQL job table. Use pytest, Ruff and GitHub Actions. Instrument workers with structured logs and OpenTelemetry. Defer PostGIS, pgvector, Next.js and a MapLibre or Mapbox frontend until their features enter scope.

Keep API handlers in src/api, source adapters in src/acquisition/connectors and transactional writes in src/database. Separate enrichment, intelligence, search, workers and core configuration. Keep migrations, synthetic fixtures, evaluation labels and docs outside runtime modules. Never commit live credentials or raw personal data.

**Prototype migration.** Import each SQLite source into content and version records, convert saved flags to interactions and map reviewed dishes to observations. Preserve original IDs for audit. Compare counts and replay the fictional query tests before switching storage. Keep the SQLite copy intact until reconciliation passes.
