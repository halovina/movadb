# MovaDB — Community Edition

**All-in-One SQL Studio, DuckDB Analytics, Redis Insight, Cross-Engine Migrator & Kaca AI Agent.**

[![Latest Release](https://img.shields.io/github/v/release/halovina/movadb?label=release&color=f97316)](https://github.com/halovina/movadb/releases/tag/v2.3.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Website](https://img.shields.io/badge/website-halovina.com-09090b)](https://halovina.com/products/movadb/)
[![Docs](https://img.shields.io/badge/docs-installation%20guide-2563eb)](https://halovina.com/products/movadb/docs/)

**MovaDB Community Edition** is a fast, lightweight, **100% local-first** native desktop database workspace built with **Rust + Tauri** — no heavy Electron runtime, no cloud credential lock-in, and free forever for individual daily development.

- 🌐 **Product Page:** [halovina.com/products/movadb](https://halovina.com/products/movadb/)
- 📖 **Documentation & Install Guide:** [halovina.com/products/movadb/docs](https://halovina.com/products/movadb/docs/)
- 🎬 **Video Walkthrough:** [Watch Official Demo on YouTube](https://www.youtube.com/watch?v=DC4zKaBzKjM)
- 💎 **Editions & Pricing:** [halovina.com/products/movadb/pricing](https://halovina.com/products/movadb/pricing/)

---

## ✨ What's New in v2.3.0

MovaDB **v2.3.0** expands multi-engine database management and local analytics with full **Microsoft SQL Server (MSSQL)** and **DuckDB** support right out of the box in **Community Edition**:

- **🗄️ SQL Server (MSSQL) Studio & Migration:** SSMS-style Object Explorer (Databases, Schemas, Tables, Views, Programmability: Stored Procedures, Functions, Triggers, Sequences, Synonyms, Types), T-SQL autocomplete & `GO` batch execution, Table Properties Inspector, inline CRUD, Backup/Restore & SQL script generator, plus `MSSQL → PostgreSQL / MySQL` migration (up to 5 tables).
- **🦆 DuckDB Studio & Quick Open Analytics:** Connect to `.duckdb`/`.ddb` files, `:memory:` sessions, and lock-safe **Read-Only** mode. Open `.parquet`, `.csv`, `.tsv`, `.json`, and `.ndjson` files directly with **Quick Open**, inspect column stats with `SUMMARIZE`, decode nested types (`LIST`, `STRUCT`, `MAP`, `HUGEINT`), manage extensions via UI, `ATTACH`/`DETACH` external catalogs, run `EXPLAIN (FORMAT JSON)`, stream `OLTP ⇄ DuckDB` & Direct Parquet workflows, and connect DuckDB to external AI clients via **Kaca MCP Export (`kacasql`)**.

See the full changelog on the [v2.3.0 Release Page](https://github.com/halovina/movadb/releases/tag/v2.3.0).

---

## 📦 Download & Installation

Official installers are served directly from [GitHub Releases](https://github.com/halovina/movadb/releases) with zero registration required.

### System Requirements

| Operating System | Minimum Version | Architecture |
| :--- | :--- | :--- |
| **macOS** | macOS 12 Monterey or newer | Universal Binary — Apple Silicon (`arm64`, native) & Intel (`x86_64`) · *No Rosetta 2 required* |
| **Windows** | Windows 10 (64-bit) / Windows 11 | `x64` / `ARM64` *(see Releases for latest Windows build availability)* |

### macOS Installation (v2.3.0)

1. Download the Universal Installer (`.pkg`) from the latest release:
   - Direct download: [`MovaDB_2.3.0_universal_Installer.pkg` (v2.3.0)](https://github.com/halovina/movadb/releases/download/v2.3.0/MovaDB_2.3.0_universal_Installer.pkg)
   - All releases & `SHA256SUMS.txt`: [github.com/halovina/movadb/releases](https://github.com/halovina/movadb/releases)
2. Double-click **`MovaDB_2.3.0_universal_Installer.pkg`** and follow the installer wizard (*Continue → Install*). MovaDB will be installed automatically to `/Applications/MovaDB.app`.
3. Launch **MovaDB** from **Applications**, **Launchpad**, or **Spotlight** (`⌘ + Space`).

> **Note on macOS Gatekeeper:** Because MovaDB Community Edition is distributed directly outside the Mac App Store, macOS may block the `.pkg` installer on first open:
> 1. Click **Done** (do **not** click *Move to Trash*).
> 2. Open **System Settings → Privacy & Security**.
> 3. Under **Security**, click **Open Anyway** next to the MovaDB installer notice, then confirm with Touch ID or your Mac password.
>
> *(Alternatively, Control-click the `.pkg` file and choose **Open**.)*
>
> For detailed macOS & Windows (SmartScreen) instructions, see the [Official Installation Guide](https://halovina.com/products/movadb/docs/).

## 🛠️ Supported Database Engines

Tested on **localhost**, **Docker**, and managed cloud services (**AWS RDS/Aurora**, **Google Cloud SQL**, **AlloyDB**, **ElastiCache/MemoryDB**, **Supabase**, **Neon**, **Upstash**, **Railway**, **DigitalOcean**, and self-hosted servers) over **SSH Tunneling** and **SSL/TLS**.

| Engine | Supported Versions / Formats | Coverage in Community Edition |
| :--- | :--- | :--- |
| **PostgreSQL** | 10 – 17 | Full SQL Studio, Visual DDL, ERD, Schema Diff, `EXPLAIN`, Observability, Backup/Restore, Migrator, Kaca AI & MCP |
| **MySQL / MariaDB** | MySQL 5.7.8+, 8.0, 8.4 LTS, 9.x · MariaDB 10.2.7+ – 11.x | Full SQL Studio, Visual DDL, Users/Grants, ERD, Schema Diff, `EXPLAIN`, Observability, Backup/Restore, Migrator, Kaca AI & MCP |
| **SQLite** | SQLite 3 | Local file browser, SQL Editor, inline CRUD, Visual Table Designer, Import/Export, Migrator, Kaca AI & MCP |
| **SQL Server (MSSQL)** | SQL Server | SSMS-style Object Explorer, T-SQL & `GO` batch execution, Table Properties, inline CRUD, Backup/Restore, `MSSQL → PG/MySQL` migration |
| **DuckDB** | `.duckdb`, `.ddb`, `:memory:`, `.parquet`, `.csv`, `.tsv`, `.json`, `.ndjson` | Quick Open analytics, `SUMMARIZE`, nested types, Extensions Manager, `ATTACH`/`DETACH`, `EXPLAIN (FORMAT JSON)`, `OLTP ⇄ DuckDB`, Parquet workflows, Kaca MCP |
| **Redis & Valkey** | Redis 6 / 7+ · Valkey 7 / 8+ | Key Browser & CRUD, TTL controls, CLI Workbench, Live Pub/Sub, Monitor Stream, RediSearch & RedisJSON, Export/Import, Migrator |
| **Dragonfly & KeyDB** | Dragonfly · KeyDB | Full RESP Studio support, JSON document inspection, TTL management, and cross-engine migration |

---

## ✅ Included in Community Edition (Free Forever)

All core tools for everyday individual database development, analytics, and migration:

### 1. SQL Studio (PostgreSQL, MySQL/MariaDB, SQLite, SQL Server, DuckDB)
- **Database Navigator & Schema Explorer:** Browse Tables, Views, Functions, Triggers, Indexes, Foreign Tables, and Roles/Users.
- **SQL Query Editor:** Multi-tab editor with smart autocomplete, SQL formatting, bookmarks & cursor-aware snippet insertion, interactive **Parameters Bar** (`:param`, `{{param}}`), query history, open/save `.sql` files, manual `BEGIN` / `COMMIT` / `ROLLBACK` transaction control, and visual **`EXPLAIN` plan**.
- **Result Grid Power-Ups:** Instant selection statistics (`Count`, `Sum`, `Avg`, `Min`, `Max`), **Result Snapshot & Diff View** to compare query refactors side-by-side, and lightweight **SVG Quick Charts**.
- **Table Data Browser & Inline CRUD:** Virtualized grid with visual filter & sort, staged edits with inline diff tooltip (`old → new`) and per-row/per-cell revert, **Spreadsheet Bulk Paste** (`Cmd+V` / `Ctrl+V`), two-way **Foreign Key Navigation** (FK Quick Peek Drawer & *Referenced By*), Cell/JSON Inspector, and Import/Export (`CSV`, `JSON`, `SQL`).
- **Visual Table Designer & Maintenance:** Create/Alter Table visually, Table Maintenance, and SQL Dump Backup & Restore.
- **Visual ERD & Basic Schema Diff:** Interactive ER Diagram with **Subgraph Focus Mode** (`All | 1 Hop | 2 Hops`), Fit-to-Screen, Export (`SVG`, `PNG`, `JPG`, `PDF`, Mermaid), plus Basic Schema Diff with standard sync SQL generation.
- **Basic Observability:** Live Dashboard Metrics, Session Manager (view & kill sessions), and Lock Manager.
- **SQL Server (MSSQL) Studio:** SSMS-style Object Explorer (Databases, Schemas, Tables, Views, Stored Procedures, Functions, Triggers, Sequences, Synonyms, Types), T-SQL autocomplete, `GO` batch execution, Table Properties Inspector, and SQL script generator.
- **DuckDB Studio & Quick Open Analytics:** Local `.duckdb`/`.ddb` & `:memory:` sessions, lock-safe Read-Only mode, zero-import **Quick Open** for `.parquet`/`.csv`/`.tsv`/`.json`/`.ndjson`, `SUMMARIZE` column statistics, nested type decoding (`LIST`/`STRUCT`/`MAP`/`HUGEINT`), native query cancel, **Interactive Extensions Manager** (`httpfs`, `parquet`, `json`, `spatial`, `iceberg`, `excel`, `postgres`, `sqlite`, `mysql`, `fts`, `vss`), **External Catalog `ATTACH`/`DETACH` Wizard**, and `EXPLAIN (FORMAT JSON)`.

### 2. Redis / RESP Insight Studio (Redis, Valkey, Dragonfly, KeyDB)
- Server Overview dashboard and visual **Key Browser & CRUD** (String, Hash, List, Set, Sorted Set, Stream, JSON) with granular TTL management.
- Interactive **CLI Workbench**, **Live Pub/Sub**, **Monitor Stream**, **RediSearch & RedisJSON Inspector**, and **Export/Import Bundle**.

### 3. Cross-Engine Database Migrator (Standard)
- Guided **4-step wizard** (*Connect → Select → Preflight Check → Stream & Verify*) with automatic type mapping, sequence sync, and row-count verification.
- **Relational SQL:** Bidirectional `MySQL ⇄ PostgreSQL ⇄ SQLite`.
- **SQL Server Route:** `MSSQL → PostgreSQL / MySQL` (up to 5 tables without checkpoint).
- **Analytical & Parquet Routes:** `OLTP ⇄ DuckDB` (powered by DuckDB Appender API) and **Direct Parquet Export / Parquet → OLTP Ingest** (up to 5 tables).
- **In-Memory RESP:** `Redis ⇄ Valkey ⇄ Dragonfly ⇄ KeyDB` with TTL preservation and prefix remapping.

### 4. Kaca AI Agent (Community)
- **Kaca Chat Drawer** with the **DBA** persona (*DBA & fullstack backend advisor*) aware of your active schema and SQL editor context.
- **Local Persistent AI Memory:** Remembers business rules, schema gotchas, query habits, and past findings locally across sessions.
- **Cloud BYOK — Gemini:** Bring your own Google AI Studio (Gemini) API key.
- **MCP Export (`kacasql`):** Export connections from your `Personal` workspace (**PostgreSQL, MySQL, SQLite, and DuckDB** in strict read-only mode with `DuckDbDialect` SQL guard) to external AI clients such as **Claude Desktop**, **Cursor**, **Windsurf**, and **Antigravity**.

### 5. Workspace & Local-First Security
- **100% Local-First Privacy:** Your connection strings, credentials, schemas, queries, and table contents stay strictly on your machine — never collected or transmitted by Halovina.
- **Connectivity & Vault:** 1 Workspace (`Personal`), built-in **SSH Tunneling**, **SSL/TLS**, and credentials encrypted locally in the OS Vault (`AES-256-GCM`).

---

## 🔄 Community vs. Pro vs. Enterprise

Start free with **Community Edition**, and upgrade anytime in-app via **License Settings** if you need production guardrails, advanced tuning, cloud analytics, or team governance.

| Capability | Community (Free) | Pro | Enterprise |
| :--- | :---: | :---: | :---: |
| **SQL Studio** (PG, MySQL/MariaDB, SQLite, MSSQL, DuckDB) | ✅ | ✅ | ✅ |
| **Redis / RESP Studio** (Redis, Valkey, Dragonfly, KeyDB) | ✅ | ✅ | ✅ |
| **Standard Cross-Engine Migrator** (`MSSQL` / `DuckDB` / `Parquet` ≤ 5 tables) | ✅ | ✅ | ✅ |
| **Kaca AI Drawer (`DBA` persona, Local Memory, BYOK Gemini, MCP `kacasql`)** | ✅ (`Personal`) | ✅ | ✅ (Multi-Workspace) |
| **Production Safety Guard & Zero-Downtime DDL Linter** | — | ✅ | ✅ |
| **Kaca AI Pro** (`Analyst` & `Business` personas, OpenAI/Anthropic BYOK, **Local LLM / Ollama**, 1-Click Diagnose) | — | ✅ | ✅ |
| **Advanced Diagnostics** (PG Lock Tree & Unused Index Hunter, RLS Simulator, Slow Query Profiler & `EXPLAIN` Diff, Redis Memory & Valkey Readiness) | — | ✅ | ✅ |
| **Data Productivity & Cloud** (Mock Data Seeder, Cross-Env Table Data Diff, Smart Production Subset Cloner, Cloud IAM Auth, **MotherDuck `md:`**) | — | ✅ | ✅ |
| **Team Collaboration** (Multi-Workspace Branding, Encrypted Team Git Sync `.movadb`, Living Data Dictionary, Executive/DBA PDF Reports, MySQL Deadlock Parser) | — | — | ✅ |
| **Security & Governance** (Org Policy/MDM, PII Masking Firewall, Tamper-Evident Audit Log & SIEM Export, Strict Air-Gapped Mode) | — | — | ✅ |
| **Enterprise Migration Suite** (Unlimited tables > 5 with checkpoint/resume, Streaming PII Scrubber, Migration Sign-Off PDF) | — | — | ✅ |

👉 View full tier details at [halovina.com/products/movadb/pricing](https://halovina.com/products/movadb/pricing/).

---

## 🤝 Support & Feedback

- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/halovina/movadb/issues)
- **Installation & Troubleshooting:** [MovaDB Documentation](https://halovina.com/products/movadb/docs/)
- **MCP Server Ecosystem:** [KacaSQL](https://halovina.com/products/kacasql/)

## 📄 License

This repository's contents are licensed under the [MIT License](./LICENSE).
