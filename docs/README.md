*MovaDB v2.3.0 Docs • PostgreSQL Driver & Studio*

# MovaDB Documentation & PostgreSQL Driver Guide

Official documentation for **MovaDB** — the native desktop workspace (Rust + Tauri) unifying **SQL Studio** (PostgreSQL, MySQL, SQLite, SQL Server, DuckDB), **Redis / RESP Studio**, **Cross-Engine Migrator**, and **Kaca AI Agent**.

<a id="ringkasan"></a>

## Overview

MovaDB is built as a lightweight, native desktop binary without heavy Electron runtimes. It combines everyday database browsing, safe staged inline editing, schema design, live DBA diagnostics, cross-engine migrations, and context-aware AI assistance in one keyboard-first interface.

#### SQL Database Studio `Community`

Native drivers for PostgreSQL, MySQL/MariaDB, SQLite, SQL Server (MSSQL), and DuckDB with Navigator, Data Grid, Table Properties, SQL Editor, ERD, and Schema Diff.

#### Redis / RESP Studio `Community`

Key Browser with namespace tree (`:`), CLI Workbench, Live Pub/Sub, RediSearch/JSON inspector, and Memory Breakdown for Redis, Valkey, Dragonfly, and KeyDB.

#### Cross-Engine Migrator `Community+`

Guided migrations across PostgreSQL, MySQL, SQLite, MSSQL, DuckDB, Parquet, and RESP engines, with large-scale checkpoints and deterministic PII scrubbing in Enterprise.

#### Kaca AI & MCP Export `Community / Pro`

Schema-aware DBA, Analyst, and Business personas with local persistent memory, Cloud BYOK or Local LLM (Ollama), plus read-only MCP export for external AI clients.

> **Free Community Edition**
>
> All core SQL Studio, Redis Studio, standard Migrator, and Kaca AI DBA features work out-of-the-box on **macOS** and **Windows** with zero registration required. Features labeled `Pro` or `Enterprise` unlock additional production safety, tuning, cloud IAM, team sync, and governance capabilities.

<a id="persyaratan"></a>

## System Requirements

| Operating System | Minimum Version | Supported Architectures |
| :--- | :--- | :--- |
| **macOS** | macOS 12 Monterey or newer | **v2.3.0 (Latest):** Universal Binary — Apple Silicon (`arm64`, native) & Intel (`x86_64`) · *No Rosetta 2 required* |
| **Windows** | Windows 10 (64-bit) / Windows 11 | Coming soon for `v2.3.0` (macOS only for the latest release) |

<a id="unduh"></a>

## Download Official Installers (v2.3.0)

MovaDB **v2.3.0** ships as a macOS **Universal Binary** (native on Apple Silicon `arm64` & Intel `x86_64`, no Rosetta 2 required). Download the official Universal Installer (`MovaDB_2.3.0_universal_Installer.pkg`) or inspect releases & `SHA256SUMS.txt` on GitHub:

[Download macOS v2.3.0 (.pkg)](https://halovina.com/download/movadb?os=macos&arch=universal&version=v2.3.0&utm_source=docs) [v2.3.0 Release Notes (GitHub) →](https://github.com/halovina/movadb/releases/tag/v2.3.0)

<a id="instalasi-macos"></a>

## macOS Installation

MovaDB **v2.3.0** is distributed as a Universal macOS Installer package (`MovaDB_2.3.0_universal_Installer.pkg`). Double-click the `.pkg` installer and follow the wizard (*Continue → Install*) — MovaDB installs automatically to `/Applications/MovaDB.app` and runs natively on both Apple Silicon (M1–M4) and Intel Macs with **no Rosetta 2 required**.

<a id="macos-gatekeeper"></a>

### Allowing MovaDB in macOS Gatekeeper

Because MovaDB Community Edition is distributed directly outside the Mac App Store, macOS Gatekeeper may prompt on first open. Allow it in 4 quick steps:

1. **Open the Installer, then Click “Done”**

   Double-click `MovaDB_2.3.0_universal_Installer.pkg` in **Downloads**. If a security dialog appears, click <kbd>Done</kbd> (do not click **Move to Trash**).

2. **Open System Settings → Privacy & Security**

   Click the Apple icon (<kbd></kbd>) → **System Settings** → **Privacy & Security**.

3. **Click “Open Anyway” under Security**

   Click <kbd>Open Anyway</kbd> next to the MovaDB notice.

4. **Confirm & Launch MovaDB**

   Authenticate with **Touch ID** or your Mac password, complete the installer, then open **MovaDB** from **Applications** or Spotlight (<kbd>⌘ + Space</kbd>).

<a id="instalasi-windows"></a>

## Windows Installation

MovaDB supports **Windows 10** and **Windows 11** (64-bit x64 & ARM64) as a self-contained native package.

1. **Download & Open the Windows Installer**

   Double-click the downloaded `.msix` package in **Downloads** to open it with Windows **App Installer**.

2. **If Windows SmartScreen Appears**

   Click <kbd>More info</kbd> → then click <kbd>Run anyway</kbd> to proceed with installation.

3. **Complete Setup & Launch**

   Click **Install**, then launch **MovaDB** from the Start Menu.

<a id="pg-driver"></a>

## PostgreSQL Driver Guide `PostgreSQL 10 – 18`

MovaDB includes a built-in, zero-dependency native Rust PostgreSQL driver — no external JDBC/ODBC driver downloads or Java runtimes required. It supports PostgreSQL **10 through 18** (recommended 12–18), `SCRAM-SHA-256` and `md5` authentication, multi-schema navigation (`database.schema`), `JSONB`, `UUID`, `GENERATED AS IDENTITY`, and `pg_catalog` introspection.

**Compatible Managed & Cloud Services:** AWS RDS & Aurora PostgreSQL, Google Cloud SQL & AlloyDB, Azure Database for PostgreSQL Flexible Server, Supabase, Neon, Railway, DigitalOcean Managed Databases, Crunchy Postgres, and Docker / Localhost instances.

<a id="pg-setup"></a>

### 1. Setting Up a PostgreSQL Connection

Follow these steps to create your first PostgreSQL connection in MovaDB Studio:

1. **Open the New Database Connection Modal**

   In the left **Navigator** header, click the <kbd>+</kbd> icon or press <kbd>^⇧N</kbd>.

2. **Select PostgreSQL or Quick-Paste a Connection URI**

   Click the **PostgreSQL** driver card (default port `5432`), or paste a standard connection string directly into **Quick Paste Connection URI /.env** and click <kbd>Parse</kbd> to auto-fill every field:

   ```
   postgres://app_user@127.0.0.1:5432/ecommerce_db?sslmode=prefer
   ```

3. **Tag Your Environment & Test Connection**

   Assign a clear **Connection Name** and environment tag (`DEV`, `STAGING`, or `PROD`). For production databases, enable **Read-Only Lock** to prevent accidental writes. Click <kbd>Test Connection</kbd> to verify server version and latency (`ms`), then click <kbd>Save & Connect</kbd>.

> **Figure 1.** New Database Connection modal showing Quick Paste URI parsing, PostgreSQL driver selection (Port 5432 · PG 12–18), environment tags, and Production Safety controls.

<a id="pg-connection-settings"></a>

### 2. PostgreSQL Connection Settings Reference

Each PostgreSQL connection profile supports the following parameters:

| Field | Default / Example | Description |
| :--- | :--- | :--- |
| **Connection URI (Quick Paste)** | `postgres://app_user@host:5432/db` | Automatically parses standard libpq URIs or `DATABASE_URL=...` lines from `.env` files. |
| **Host** | `127.0.0.1` or `db.example.com` | Hostname or IP address of your PostgreSQL server (or remote endpoint reachable via SSH tunnel). |
| **Port** | `5432` | TCP port PostgreSQL listens on (e.g., `5432` standard, or custom Docker mapped port such as `5345`). |
| **Database** | `postgres` (optional) | Initial database to connect to. You can switch between all accessible databases on the server directly from the Navigator switcher. |
| **Username & Password** | Role credentials | Supports `SCRAM-SHA-256` and `md5`. Passwords are stored encrypted in your native **OS Vault** (macOS Keychain / Windows Credential Manager) — never in plain text. |
| **Environment Tag & Safety** | `DEV` / `STAGING` / `PROD` | Adds visual color cues and optional **Read-Only Lock** + destructive write confirmations (`Pro` Production Safety Guard). |
| **SSL Mode** | `Prefer` | Controls TLS encryption negotiation (`Disable`, `Prefer`, `Require`, `Verify-CA`, `Verify-Full`). |

<a id="pg-security"></a>

### 3. Secure Connection Configurations (SSL/TLS, SSH Tunnel & Cloud IAM)

MovaDB secures PostgreSQL traffic and credentials across local, VPC, and managed cloud environments:

| Security Layer | Tier | Configuration & Behavior |
| :--- | :--- | :--- |
| **SSL / TLS Encryption** | `Community` | Powered by native `rustls`. Choose `Require` for cloud-hosted PostgreSQL (AWS RDS, Cloud SQL, Supabase, Neon) or supply a custom Root CA / client certificate for `Verify-CA` / `Verify-Full`. |
| **SSH Bastion Tunneling** | `Community` | Connect to private PostgreSQL servers inside VPCs through a jump host using SSH private keys (with optional passphrase) or password authentication. |
| **OS Vault Credential Storage** | `Community` | Database passwords, SSH passphrases, and cloud tokens are encrypted by your operating system's native keychain/vault and never written to plain-text config files. |
| **Cloud IAM & Passwordless Auth** | `Pro` | Generate short-lived ephemeral auth tokens automatically for **AWS RDS / Aurora IAM**, **GCP Cloud SQL IAM**, and **Azure Entra ID** with in-memory token caching and automatic SSL/TLS enforcement — zero static database passwords. |

<a id="pg-objects"></a>

### 4. Database Navigator & PostgreSQL Objects

Once connected, MovaDB renders a driver-native PostgreSQL Navigator designed to keep nesting shallow and readable. A single-row **Database & Schema Switcher** sits directly beneath the connection header (for example, `ecommerce_mssql_e2e` and `public`), eliminating unnecessary tree indentation while letting you switch databases or schemas in one click.

> **Figure 2.** Live PostgreSQL 16 connection in MovaDB Navigator showing the compact Database & Schema switcher, table disk-size badges (`40K`–`2.4M`), and organized object categories.

**Supported PostgreSQL Object Hierarchy:**

```text
Server Connection (PostgreSQL 10–18)
├─ [ Database Switcher ▾ ]  [ Schema Switcher ▾ ]   ← Switch DB/Schema or create + New Schema
├─ Tables (with live disk size & row estimates)
│   ├─ Columns (data type, NOT NULL, IDENTITY, DEFAULT, comments)
│   ├─ Constraints (Primary Keys, Unique, Check, Exclusion)
│   ├─ Foreign Keys & Incoming References
│   ├─ Indexes (B-Tree, GIN, GiST, BRIN, Hash, Partial)
│   └─ Triggers, RLS Policies, Rules & Permissions
├─ Views & Materialized Views
├─ Indexes (schema-wide overview)
├─ Functions & Aggregate Functions
├─ Sequences
├─ More Objects (Foreign Tables, Custom Data Types / Enums, Partitions)
└─ Server & Admin (Extensions, Roles & Users, Event Triggers, Storage, Settings)
```

> **Fast Prefix Filtering & Quick Open**
>
> Use the Navigator search bar with type prefixes — `t:` for tables, `v:` for views, `f:` for functions, and `i:` for indexes — or press <kbd>⌘K</kbd> anywhere to launch the **Quick Open Palette** across all open PostgreSQL objects and actions.

<a id="pg-data-browser"></a>

## Table Data Browser & Staged Inline CRUD `Community`

Click any PostgreSQL table (such as `public.orders`) in the Navigator to open its virtualized **Data Grid**. MovaDB streams paginated results smoothly even on multi-million-row tables, showing total rows, query latency, and editable cell indicators in the footer bar.

> **Figure 3.** Browsing `public.orders` in PostgreSQL: visual Filters, SQL / natural-language `WHERE` bar, Foreign Key relational jump (`↗`) to `customers`, and quick Import / Seed / Export actions.

- **Visual Filters & AI Query Bar:** Build multi-condition filters (`=`, `!=`, `>`, `<`, `ILIKE`, `IN`, `IS NULL`), write raw SQL `WHERE` clauses, or prefix with `?` to filter using natural language.
- **Safe Staged Inline Editing:** Double-click any cell to edit values inline, click **+ Row** to insert a record, or delete rows. All edits remain *staged locally* until you review **Preview SQL** and commit with <kbd>⌘S</kbd>.
- **Foreign Key Relational Jump (`↗`) & Row Preview:** Columns with PostgreSQL foreign keys automatically render a quick-preview eye icon and jump arrow (`↗`) to inspect the referenced parent row without writing a manual `JOIN`.
- **Cell / JSONB Inspector:** Inspect and pretty-format PostgreSQL `jsonb`, arrays, and long text payloads cleanly in a side inspector.
- **Import, Export & Seeding:** Import or export filtered table rows to `CSV`, `JSON`, or `SQL INSERT` statements. With `Pro` **Mock Data Generator / Seeder**, click **Seed** to generate realistic synthetic rows (UUID, email, names, dates, JSON) matched to each column's PostgreSQL type.

<a id="pg-table-properties"></a>

## Table Properties & Visual Table Designer `Community`

Switch to the **Properties** tab (or press <kbd>F4</kbd> on any table) for a complete, PostgreSQL-native schema inspector. The compact header strip displays table identity, estimated row count, disk footprint, PostgreSQL **OID**, and **RLS status** (`RLS: On/Off`), with one-click **Copy DDL** and **Table Settings**.

> **Figure 4.** PostgreSQL Table Properties for `public.orders` showing inline badges (`IDENTITY`, `PK`, `FK → customers`, `IDX`, `GEN · STORED`), grouped sidebar categories with live counts, and **Simulate RLS**.

The Properties sidebar organizes PostgreSQL metadata into three groups:

- **Structure:** `Columns` (with quick filter pills: *All*, *Keys*, *Indexed*, *Not Null*), `Constraints`, `Foreign Keys`, `Indexes`, and `Partitions`.
- **Automation & Security:** `Triggers`, `Policies (RLS)`, `Rules`, and `Permissions` (role grants).
- **Insights & Meta:** `References` (incoming foreign keys), `Dependencies`, `Statistics`, and `Virtual` metadata.

### Visual Create Table Designer

Click **+ Table** in the Navigator toolbar to design a new PostgreSQL table visually with Primary Key, `GENERATED BY DEFAULT AS IDENTITY` (AI), Nullable, Unique, and Default expression controls. MovaDB renders a **Live SQL DDL Preview** in real time so you can verify exact PostgreSQL syntax before executing.

> **Figure 5.** Visual Create Table modal for PostgreSQL with live `CREATE TABLE` DDL preview using `BIGINT GENERATED BY DEFAULT AS IDENTITY` and `TIMESTAMPTZ`.

<a id="pg-sql-editor"></a>

## SQL Query Editor, Transactions & EXPLAIN `Community`

Click **>_ SQL** (or **+ SQL** in the tab bar) to open a multi-tab PostgreSQL editor bound to your active database and schema context:

- **Schema-Aware Autocomplete & Formatting:** Suggests tables, columns, schemas, and PostgreSQL keywords as you type. Click **Format** to auto-indent complex CTEs and joins.
- **Execution & Manual Transactions:** Execute the active statement or selection with <kbd>⌘↵</kbd>. Run explicit `BEGIN;`, `COMMIT;`, and `ROLLBACK;` transaction blocks safely when testing data fixes.
- **Saved Bookmarks, History & `.sql` Files:** Open or save local `.sql` scripts, bookmark recurring queries in the right sidebar, and browse timestamped query history across sessions.
- **Inline Results & Charts:** View query results in a fast virtualized grid, switch to quick Charts, or export directly to `CSV`, `JSON`, or `SQL`.

```
-- Example: PostgreSQL revenue aggregation with CTE & EXPLAIN ANALYZE
EXPLAIN (ANALYZE, BUFFERS)
SELECT
  o.status,
  o.currency,
  COUNT(*) AS total_orders,
  ROUND(SUM(o.total_amount), 2) AS gross_revenue
FROM public.orders o
WHERE o.ordered_at >= NOW() - INTERVAL '30 days'
GROUP BY o.status, o.currency
ORDER BY gross_revenue DESC;
```

<a id="pg-explain-profiler"></a>

### EXPLAIN Visualizer, Before/After Diff & Slow Query Profiler `Pro`

Click **Explain** in the SQL Editor to inspect PostgreSQL execution plans (Seq Scan vs Index Scan, cost, rows, and buffer reads). In **Pro**, you can:

- **Pin as Baseline (Before/After EXPLAIN Diff):** Pin a slow query's execution plan, add an index, re-run `EXPLAIN`, and compare latency & cost improvements side by side.
- **Slow Query Profiler:** Inspect top resource-consuming queries directly from `pg_stat_statements` inside the DBA workspace.
- **1-Click Kaca AI Diagnose:** Send any `EXPLAIN` plan or slow query directly to the Kaca AI DBA persona for tailored PostgreSQL index and rewrite recommendations.

<a id="pg-erd"></a>

## Interactive ER Diagram (ERD) `Community`

Click **ERD** in the toolbar (or press <kbd>^⇧↵</kbd>) to generate an interactive Entity-Relationship Diagram from PostgreSQL foreign key constraints.

> **Figure 6.** Interactive ER Diagram for PostgreSQL showing 5 tables and 4 foreign keys with drag-and-drop cards, `All / 1 Hop / 2 Hops` focus filters, and one-click Mermaid export.

- **Hop Filtering & Highlight:** Focus large schemas by selecting a table and toggling **1 Hop** or **2 Hops** to isolate direct parent/child relationships.
- **Export for Documentation:** Click **Copy Mermaid** to paste a valid `erDiagram` directly into GitHub READMEs or architecture docs, or export the canvas image.

<a id="pg-backup-diff"></a>

## Backup, Restore, Schema Diff & Safe Migrations

#### SQL Dump Backup & Restore `Community`

Export selected PostgreSQL tables with configurable `Schema DDL`, `Data INSERTs`, and `DROP TABLE IF EXISTS`. Restore `.sql` dumps inside a transaction with *Stop on First Error* protection.

#### Schema Diff & DDL Linter `Community / Pro`

Compare schemas across two PostgreSQL databases (or cross-engine). In **Pro**, the **Zero-Downtime DDL Linter** flags table-locking operations and exports safe `up.sql` / `down.sql` migration bundles.

#### Cross-Env Table Data Diff `Pro`

Stream-compare table rows between Staging and Production via keyset merge without OOM, inspect `old → new` diffs, and generate transactional patch SQL.

#### Production Subset Cloner `Pro`

Extract a referentially intact subset of PostgreSQL rows (FK-aware topological sort) with automatic deterministic PII scrubbing into local or staging environments.

<a id="pg-dba-tools"></a>

## PostgreSQL Observability, Lock Tree & Visual RLS Simulator

Click **DBA** in the Navigator toolbar to open MovaDB's live PostgreSQL operations suite — combining real-time storage telemetry, session control, lock analysis, and Row-Level Security testing.

> **Figure 7.** PostgreSQL DBA workspace showing live storage footprint, row counts, active vs idle sessions, Top Tables by Storage Size, and dedicated tabs for Session Manager, Lock Manager, Slow Queries, and PG Lock Tree & Unused Indexes.

| DBA Tool | Tier | What It Does in PostgreSQL |
| :--- | :--- | :--- |
| **Dashboard Metrics** | `Community` | Shows PostgreSQL server version, total storage footprint, estimated row counts, active vs idle connections, and Top Tables by disk size. |
| **Session Manager** | `Community` | Live view of `pg_stat_activity` with auto-refresh, state filtering, and safe `pg_cancel_backend` / `pg_terminate_backend` actions. |
| **Lock Manager** | `Community` | Detects active lock contention, displays locked relations and offending queries, and allows terminating the blocking PID. |
| **PG Lock Tree & Unused Index Hunter** | `Pro` | Visualizes full blocking chains via `pg_blocking_pids()`, identifies zero-scan or bloated indexes, and generates safe `DROP INDEX CONCURRENTLY` scripts. |
| **Slow Queries Profiler** | `Pro` | Ranks heaviest queries from `pg_stat_statements` by total/mean execution time, calls, and rows, with 1-click Kaca AI optimization. |
| **Visual RLS Simulator** | `Pro` | Accessible directly from the **Simulate RLS** button in any table view. Tests PostgreSQL Row-Level Security policies using `SET LOCAL ROLE` and custom JWT claims inside a rolled-back `BEGIN... ROLLBACK` transaction (100% read-only safe). |

<a id="shortcuts"></a>

## Keyboard Shortcuts

MovaDB is built for keyboard-first database workflows on macOS (substitute <kbd>Ctrl</kbd> for <kbd>⌘</kbd> on Windows):

| Shortcut | Action |
| :--- | :--- |
| <kbd>⌘K</kbd> | Open **Quick Open Command Palette** (jump to tables, views, queries, or actions) |
| <kbd>⌘↵</kbd> | Run active SQL query in **SQL Query Editor** |
| <kbd>⌘S</kbd> | Apply staged inline CRUD changes or save active SQL script |
| <kbd>^⇧N</kbd> | Open **New Database Connection** modal |
| <kbd>^⇧↵</kbd> | Open **Interactive ER Diagram** for the active database |
| <kbd>F4</kbd> | Open **Table Properties** (Columns, Constraints, Indexes, RLS) for selected table |
| <kbd>F2</kbd> / <kbd>F5</kbd> | Rename selected table (<kbd>F2</kbd>) / Refresh Navigator or Grid (<kbd>F5</kbd>) |

<a id="docs-roadmap"></a>

## Documentation Roadmap (Other Drivers & Features)

PostgreSQL is our first complete driver reference. Below is the structured rollout plan for documenting every remaining MovaDB driver, AI workflow, migrator route, and enterprise governance feature:

| Phase | Documentation Module | Key Topics Covered | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1** | **PostgreSQL Driver & Studio Core** | Connection URI, SSL/TLS, SSH, Cloud IAM, Navigator, Data Grid, Table Properties, SQL Editor, ERD, Backup/Diff, Lock Tree, Slow Profiler, Visual RLS Simulator. | `Published` |
| **Phase 2** | **Other SQL Drivers** ([MySQL](./mysql.md), [SQLite](./sqlite.md), [MSSQL](./mssql.md), [DuckDB](./duckdb.md)) | MySQL InnoDB Deadlock Parser; SQLite File & PRAGMA strip; SQL Server SSMS Explorer & `GO` batches; DuckDB Quick Open (Parquet/CSV/JSON), Extensions Manager, External `ATTACH`, and MotherDuck Cloud (`md:`). | `Published` |
| **Phase 3** | **[Redis / RESP Studio](./redis.md)** | Redis, Valkey, Dragonfly & KeyDB auto-detection, Namespace Tree (`:`), CLI Workbench, Live Pub/Sub, RediSearch/JSON Inspector, Memory Breakdown & Valkey Readiness. | `Published` |
| **Phase 4** | **[Cross-Engine Database Migrator](./migrator.md)** | SQL ⇄ SQL (PG/MySQL/SQLite), MSSQL → PG/MySQL, OLTP ⇄ DuckDB & Direct Parquet Export/Ingest, RESP ⇄ RESP migrations, Large-Scale Checkpoints, Streaming PII Scrubber, and Migration Sign-Off PDF. | `Published` |
| **Phase 5** | **[Kaca AI Agent & MCP](./kaca-ai.md)** & **[Team & Enterprise Governance](./enterprise.md)** | DBA/Analyst/Business personas, Persistent Memory, Cloud BYOK & Local LLM (Ollama), Read-Only MCP Export, Multi-Workspace Isolation, Team Git Sync (`.movadb`), Living Data Dictionary, Executive PDF Reports, Org Policy/MDM, PII Masking Firewall, Tamper-Evident Audit Log (JSON/CSV/CEF), and Strict Air-Gapped Mode. | `Published` |

<a id="faq"></a>

## Frequently Asked Questions (FAQ)

### Do I need to install PostgreSQL JDBC drivers or `pg_dump` separately?

No. MovaDB bundles a native Rust PostgreSQL driver and built-in SQL Dump/Restore engine directly inside the desktop binary. No Java runtime, JDBC download, or external CLI installation is required.

### Which SSL mode should I use for Supabase, Neon, AWS RDS, or Google Cloud SQL?

Use **Require** (or **Verify-Full** with the provider's CA certificate). MovaDB's `rustls` TLS layer works out of the box with all major managed PostgreSQL providers.

### How do I enable the Slow Query Profiler for PostgreSQL?

Ensure the `pg_stat_statements` extension is enabled on your PostgreSQL server (`CREATE EXTENSION IF NOT EXISTS pg_stat_statements;`) and listed in `shared_preload_libraries`. Once active, MovaDB's **Slow Queries** tab reads metrics automatically.

### Do I need a separate build for Apple Silicon vs Intel Mac?

No. MovaDB **v2.3.0** ships as a single **Universal Binary** installer (`MovaDB_2.3.0_universal_Installer.pkg`) that runs natively on both Apple Silicon (M1–M4) and Intel Macs — no Rosetta 2 required.

### Will macOS keep blocking MovaDB after I allow it once?

No. Clicking **Open Anyway** in Privacy & Security is a one-time step. Once installed in **Applications**, MovaDB opens normally like any other macOS app.

### Need more help?

If you run into any connection or installation issue, visit our repository at [github.com/halovina/movadb](https://github.com/halovina/movadb) or reach out via our [contact page](https://halovina.com/#mulai).

---

*Source: [https://halovina.com/products/movadb/docs/](https://halovina.com/products/movadb/docs/)*
