# Изобличи.ме — Specification

> ⚠️ **Clanker-generated.** This spec was written by an AI from the codebase and has not been fully human-reviewed. The codebase itself is largely clanker-generated too. Verify before relying on either.

## 1. Purpose
Turn Bulgarian public-procurement data into searchable, understandable information that people can share. Instead of showing raw rows, the platform surfaces suspicious **patterns** (near-threshold pricing, no-bid tenders, supplier dominance, repeated awards) for journalists, citizens, activists and institutions.

## 2. Architecture
```
raw_data/ (JSON) ──► scripts/load_data.py (ETL, Python + duckdb)
                         │
                         ▼
               data/procurement.duckdb
                         │
                         ▼
   Go API (gin, duckdb-go, squirrel) :8080  ── api.izoblichi.me
                         │
                         ▼
   SvelteKit 2 / Svelte 5 frontend (bun adapter, Tailwind 4, Leaflet) :3001 ── izoblichi.me
```
- nginx reverse-proxies both hosts (`deploy/nginx.conf`).
- systemd units: `deploy/izoblichi-backend.service` and `deploy/izoblichi-frontend.service`.
- CI/CD: `.github/workflows/deploy.yml`; server bootstrap: `deploy/setup.sh`.

## 3. Data
### 3.1 Sources
- **Legacy CSV-JSON (2020–2023):** JSON arrays where `row[0]` holds the headers.
- **OCDS 1.1 (2026):** `releases[]`.

### 3.2 Schema (DuckDB)
| Table | Key fields |
|---|---|
| `legacy_contracts` | source_year, contract_number/date, buyer_eik/name, supplier_eik/name, procurement_category, bid_count, value_at_signing, currency, eu_funded, is_sme |
| `legacy_annexes` | contract ref, value_before/after/change, amendment_description/reason |
| `ocds_releases` | release_id (PK), ocid, tender_title/status, procurement_method/category, tender_value_amount, bid_count, buyer_eik |
| `ocds_award_contracts` | ocid, contract_id, contract_value_amount, date_signed, has_amendments, supplier_eik |
| `parties` | eik (PK), legal/display name, locality, region, first/last_seen_date |
| view `contracts_unified` | merges legacy and OCDS data: data_source, row_key, ocid, year, buyer/supplier, value… |

### 3.3 ETL rules
- Strip spurious ASCII quotes but keep the Bulgarian „ “ quotes.
- Accept dates as `dd/mm/YYYY` or `YYYY-MM-DD`.
- Parse booleans and floats leniently.
- Run with: `python3 -u scripts/load_data.py`.

## 4. API (`/api/v1`)
| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check, including the DB |
| GET | `/` | Self-describing API guide |
| GET | `/stats`, `/stats/timeseries` | Aggregate statistics |
| GET | `/contracts` | Paginated, filtered contract list |
| GET | `/contracts/:source/:row_key` | Contract detail |
| GET | `/annexes` | Contract amendments |
| GET | `/buyers/:eik`, `/suppliers/:eik` | Profiles |
| GET | `/parties`, `/parties/:eik` | All parties (params: `q`, `page`, `per_page`) |
| GET | `/anomalies` | Paginated sections by `types` |
| GET | `/network/buyer/:eik`, `/network/supplier/:eik` | Relationship graph |
| GET | `/map/buyers` | Geo data for buyers |
| GET | `/search/autocomplete?q=` | Top 5 buyers, 5 suppliers and 5 contracts (q ≥ 2 chars) |
| GET | `/export/contracts`, `/export/anomalies/:type` | Data export |

Pagination: `page` defaults to 1; `per_page` defaults to 20, maximum 100. CORS allows `*`.

## 5. Anomaly detection (`src/bin/backend/src/anomalies.go`)
| Type | Rule |
|---|---|
| `near_threshold` | Value within 5% below the threshold: goods/services 70,000 BGN, works 264,033 BGN |
| `no_bid` | Tender with zero or one bids |
| `dominance` | One supplier holds ≥ 80% of a buyer's contracts |
| `repeated_award` | Same buyer→supplier pair with ≥ 3 wins across ≥ 2 years |

## 6. Frontend routes (`src/frontend/src/routes`)
- `/`: landing page with search and stats.
- `/contracts`: filterable list.
- `/anomalies`: sections for the four anomaly types.
- `/buyers`, `/buyers/[eik]`, `/suppliers`, `/suppliers/[eik]`, `/parties`, `/parties/[eik]`: profiles with graphs.
- `/map`: Leaflet map of buyers plus a panel explaining the anomaly criteria. Responsive on mobile.
- Amounts are shown in **EUR** (converted from BGN).

## 7. Non-functional
- Read-only public data; no auth.
- Pages must load fast; the target is "insight in five seconds".
- Mobile-responsive UI in Bulgarian.

## 8. Open items
- Anomaly filtering on the frontend is incomplete (noted in commits).
- Threshold constants are in BGN while the UI shows EUR; keep them consistent.
- There are no automated tests.
