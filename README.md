# JobRadar DB Schema

> Multi-tenant PostgreSQL schema for job tracking

## What it does

Normalized database schema for storing structured job data extracted by the LLM parser. Designed for multi-tenant use, idempotent writes, and eventual RLS enforcement.

## Tables

```
companies          — employer organizations (stable IDs, dedup by domain)
employers          — individual hiring contacts (HR, recruiters)
jobs               — job postings (one per unique role)
job_events         — append-only event log (application, interview, offer, rejection)
```

## Key design decisions

- **tenant_id on every table** — multi-tenant ready without schema changes
- **Idempotent upserts** — ON CONFLICT DO UPDATE; safe to re-run on retry
- **Append-only job_events** — full audit trail; never delete, only add events
- **Fuzzy dedup keys** — `job_thread_key`, `job_id_fuzzy` for soft deduplication signals
- **RLS stubs** — row-level security policies scaffolded but not yet enforced (single-user mode)

## Upsert pattern (CTE)

```sql
WITH upsert AS (
  INSERT INTO companies (tenant_id, domain, name)
  VALUES ($1, $2, $3)
  ON CONFLICT (tenant_id, domain) DO UPDATE SET name = EXCLUDED.name
  RETURNING id
)
SELECT id FROM upsert;
```

## Stack

`PostgreSQL 16` · `Docker` · `n8n Postgres node`

## Status

Production — running on Hetzner VPS
