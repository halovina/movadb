*MovaDB Docs • Database Migrator*

# Cross-Engine Database Migrator Guide

Move schemas and data reliably across relational, analytical, and in-memory engines — **PostgreSQL, MySQL, SQLite, SQL Server (MSSQL), DuckDB, Parquet**, and **Redis / Valkey / Dragonfly / KeyDB** — with zero external CLI scripts.

<a id="migrator-routes"></a>

## 1. Supported Migration Routes

Open the **Migrate** workspace (two-way arrows icon in the Activity Rail) or right-click any table or database in SQL Studio / Redis Studio and choose **Compare / Migrate**.

| Migration Route | Community | Enterprise |
| :--- | :--- | :--- |
| **SQL Relational** (`MySQL ⇄ PostgreSQL ⇄ SQLite`) | Full 4-Step Wizard, schema + data, FK/index translation & `COUNT(*)` verification. | Adds streaming PII scrubbing, resumable checkpoints & Sign-Off PDF. |
| **SQL Server** (`MSSQL → PostgreSQL / MySQL`) | Up to 5 tables per run (without checkpoint). | Unlimited tables, checkpoints, topological FK sort, schema mapping, computed columns & identity sync. |
| **Analytics & Parquet** (`OLTP ⇄ DuckDB` & Parquet) | DuckDB Appender API & Direct Parquet Export / Ingest (≤ 5 tables). | Unlimited tables, checkpoints, Direct Parquet Directory Export & streaming PII scrubber. |
| **In-Memory RESP** (`Redis ⇄ Valkey ⇄ Dragonfly ⇄ KeyDB`) | Live key transfer, Prefix Remapping, TTL policies, Conflict strategy & Dry-Run Preview. | Included with audit trail & team governance policies. |

<a id="migrator-sql-wizard"></a>

## 2. Relational 4-Step Migration Wizard `Community`

1. **Configure Source & Target Connections**

   Select saved profiles or enter credentials for both endpoints. Use **Swap Direction** to flip `MySQL → PostgreSQL` to `PostgreSQL → MySQL` instantly, verify both endpoints with **Test Connection**, and continue.

2. **Select Databases, Tables & Migration Options**

   Pick your source and target databases (or create a new target DB/schema inline), filter tables, and set: **Target Table Strategy** (*Drop & Recreate*, *Truncate Existing*, or *Create If Not Exists + Append*), **Scope** (*Schema + Data*, *Schema Only*, or *Data Only*), **Sanitization** (`TINYINT(1) → BOOLEAN`, invalid `0000-00-00` dates → `NULL`), and **Concurrency** (`Parallel Tables` default `4`, `Batch Size` default `500`).

3. **Pre-Flight Check & DDL Preview**

   Review column-by-column type mappings (including `AUTO_INCREMENT ⇄ IDENTITY/SERIAL`, `ENUM`, `JSONB`, and `UUID`), inspect generated target `CREATE TABLE` DDL, and resolve any compatibility warnings before touching the target database.

4. **Live Execution & `COUNT(*)` Verification Report**

   Monitor overall progress, throughput (`rows/sec`), per-table phases (*Creating Schema*, *Copying Data*, *Building Indexes*, *Completed*), and live logs. At completion, MovaDB verifies `COUNT(*)` across source and target tables and lets you export logs (`.json` / `.txt`).

<a id="migrator-duckdb-parquet"></a>

## 3. Analytics Migration: `OLTP ⇄ DuckDB` & Direct Parquet

Build local analytical snapshots from production OLTP databases — or ingest curated Parquet datasets back into PostgreSQL, MySQL, or SQLite — without writing Python ETL glue:

- **High-Speed DuckDB Appender API:** Streams OLTP batches directly into DuckDB native columnar storage for dramatically faster ingestion than row-by-row `INSERT` statements.
- **Direct Parquet Export & Ingest:** Export tables straight to compressed `.parquet` files (or partitioned Parquet directories in `Enterprise`), or ingest Parquet files directly into relational tables.

<a id="migrator-resp"></a>

## 4. In-Memory RESP Migration `Community`

Transfer live keyspaces across **Redis, Valkey, Dragonfly, and KeyDB** with fine-grained control:

- **Filter Rules:** Narrow transfers by glob `Key Pattern` (e.g., `session:*`), data type (`STRING`, `HASH`, `LIST`, `SET`, `ZSET`, `STREAM`, `ReJSON-RL`), and max keys cap.
- **Prefix Remapping:** Strip source prefixes (`prod:`) and prepend target prefixes (`staging:`) automatically.
- **TTL & Conflict Handling:** Choose *Preserve Source TTL*, *Persist All*, or *Fixed TTL*; select *Overwrite*, *Skip If Exists*, or *Flush Target DB First*.
- **Dry-Run Preview:** Inspect a sample transformation table (`Source Key → Target Key`, Type, TTL) before writing a single key.

<a id="migrator-enterprise"></a>

## 5. Subset Cloning, Large-Scale Checkpoints & PII Scrubbing

#### Smart Production Subset Cloner `Pro`

Extract a compact, referentially intact slice of production rows (cycle-safe FK topological sort) with automatic deterministic PII scrubbing into local/staging databases or seed `.sql` files.

#### Cross-Env Table Data Diff `Pro`

Stream-compare two tables across connections via keyset merge without OOM, review `old → new` diffs, and generate safe transactional SQL patches.

#### Large-Scale Checkpoints `Enterprise`

Migrate unlimited tables (> 5 tables) with resumable checkpoints so interrupted transfers continue cleanly without restarting from zero — including MSSQL, DuckDB, and Parquet routes.

#### Streaming PII Scrubber & Sign-Off PDF `Enterprise`

Deterministically anonymize sensitive columns mid-stream while preserving foreign keys and `NOT NULL` constraints, then export an audit-ready **Migration Sign-Off PDF** with a deterministic verification digest.

<a id="migrator-faq"></a>

## Database Migrator FAQ

### Does MovaDB synchronize PostgreSQL sequences after migrating from MySQL or MSSQL?

Yes. After copying rows into `IDENTITY` or `SERIAL` tables, MovaDB advances target sequences automatically so subsequent application `INSERT` statements never hit duplicate-key errors.

### Does Streaming PII Scrubbing break foreign keys or joins?

No. Scrubbing is deterministic within a migration run, preserving join relationships, uniqueness, and `NOT NULL` constraints across parent and child tables.

---

**← Previous Guide:** [Redis / RESP Studio Guide](./redis.md) | **Next Guide →:** [Kaca AI & MCP Export Guide](./kaca-ai.md)

---

*Source: [https://halovina.com/products/movadb/docs/migrator/](https://halovina.com/products/movadb/docs/migrator/)*
