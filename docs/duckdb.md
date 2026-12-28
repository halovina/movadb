*MovaDB Docs • Analytics Drivers*

# DuckDB Studio & MotherDuck Cloud Guide

Zero-setup native **DuckDB** analytics studio bundled directly inside MovaDB — open local `.duckdb`/`.ddb` files, run lock-safe **Read-Only** sessions, **Quick Open** Parquet/CSV/JSON files in `:memory:`, manage extensions visually, and connect to **MotherDuck Cloud (`md:`)**.

<a id="duckdb-setup"></a>

## 1. Connection Modes & Quick Open Analytics `OLAP · Parquet / CSV / JSON`

MovaDB bundles `libduckdb` natively — no external CLI, Python environment, or JDBC driver installation required. Choose from four connection workflows:

| Mode | URI / Target | Best For |
| :--- | :--- | :--- |
| **Local Database File** | `duckdb:///path/to/analytics.duckdb` | Persistent `.duckdb` or `.ddb` analytical databases built by dbt, Python, or Polars. |
| **Read-Only Mode (`RO`)** | Toggle **Read-Only** in Connection Modal | Lock-safe inspection of a `.duckdb` file while another Python/Jupyter/CLI process holds a session. |
| **In-Memory & Quick Open** | `:memory:` + `.parquet`, `.csv`, `.tsv`, `.json`, `.ndjson` | Instant ad-hoc SQL exploration and `SUMMARIZE` profiling on raw data files without creating a database first. |
| **MotherDuck Cloud** `Pro` | `md:` or `md://my_cloud_db` | Hybrid cloud analytics authenticated with your MotherDuck Service Token encrypted in OS Vault. |

```
-- Instant Quick Open query & column statistics in DuckDB
SUMMARIZE SELECT * FROM read_parquet('/data/orders_2026.parquet');
```

<a id="duckdb-navigator"></a>

## 2. Object Explorer, Nested Types & Query Cancel

```text
DuckDB Connection  [DUCKDB]  analytics.duckdb  [RO]
├─ Catalogs (main + attached local / OLTP / md: catalogs)
│   └─ Schemas (main, staging, ...)
│       ├─ Tables & Views (with 1-click SUMMARIZE profiling)
│       ├─ Macros & Sequences
├─ Quick Files (registered .parquet, .csv, .tsv, .json, .ndjson)
└─ Extensions (interactive install / load manager)
```

- **Nested Type Decoding:** Cleanly renders DuckDB analytical types — `LIST`, `STRUCT`, `MAP`, `ARRAY`, `HUGEINT`, and `UUID` — in both the Data Grid and JSON Inspector.
- **1-Click `SUMMARIZE`:** Profile min, max, approx unique, nulls, and quartiles for any table or Quick Open Parquet file.
- **Native Query Cancellation:** Abort multi-million-row scans instantly via DuckDB's native interrupt handle without freezing the UI.

<a id="duckdb-extensions"></a>

## 3. Interactive Extensions Manager & External `ATTACH`

#### Interactive Extensions Manager `Community`

Browse, install, and load official DuckDB extensions with one click: `httpfs`, `parquet`, `json`, `spatial`, `iceberg`, `excel`, `postgres`, `sqlite`, `mysql`, `fts`, and `vss`.

#### External Catalog `ATTACH` / `DETACH` `Community`

Attach external DuckDB/SQLite files or live PostgreSQL/MySQL OLTP databases via a guided wizard to join production tables with local Parquet files in one SQL query.

<a id="duckdb-pro"></a>

## 4. Visual Profiler, MotherDuck Cloud & OLTP ⇄ DuckDB

- **Visual `EXPLAIN ANALYZE (FORMAT JSON)` Profiler** `Pro`: Inspect operator timings, cardinality estimates, and pipeline bottlenecks visually inside the SQL Editor.
- **MotherDuck Cloud (`md:`) Analytics** `Pro`: Store your MotherDuck Service Token safely in OS Vault, install/load the `motherduck` extension automatically, and attach cloud `md:` catalogs alongside local files.
- **`OLTP ⇄ DuckDB` & Direct Parquet Migrator:** Stream tables between PostgreSQL/MySQL/SQLite/MSSQL and DuckDB using the high-speed **DuckDB Appender API** or export directly to Parquet directories (≤ 5 tables in `Community`; unlimited tables with checkpoints & PII scrubbing in `Enterprise`).
- **Read-Only MCP Export:** Connect local DuckDB analytics databases safely to AI clients via MovaDB's strict read-only `kacasql` MCP server.

<a id="duckdb-faq"></a>

## DuckDB FAQ

### How do I avoid "Conflicting lock is held" errors on `.duckdb` files?

DuckDB enforces a single-writer lock per database file. Enable **Read-Only Mode** in MovaDB's connection modal whenever another process (such as dbt, Jupyter, or a Python script) has the file open.

---

**← Previous Driver:** [SQL Server (MSSQL) Driver](./mssql.md) | **Next Driver →:** [Redis / RESP Studio Guide](./redis.md)

---

*Source: [https://halovina.com/products/movadb/docs/duckdb/](https://halovina.com/products/movadb/docs/duckdb/)*
