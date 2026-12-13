## 🚀 MovaDB v2.0.1 (Community Edition)

**MovaDB** is a fast, lightweight desktop database workbench built with **Rust + Tauri v2**, uniting a full-featured **SQL Studio**, **Redis Insight Studio**, **Cross-Engine Migrator**, and **Kaca AI Agent** in a single native application.

> **Platform Note:** This release focuses on **macOS** installers (Apple Silicon `aarch64` and Intel `x64`).

---

### ✨ Key Features in v2.0.1

#### 1. SQL Studio (PostgreSQL, MySQL / MariaDB & SQLite)
- **Multi-Tab SQL Editor:** Powered by CodeMirror 6 with SQL syntax highlighting, schema-aware autocomplete, and a quick **Command Palette**.
- **Table Data Management:** Inline table browsing/editing, filtering, data import/export, **Mock Data Generator**, and **Backup & Restore**.
- **Deep PostgreSQL & MySQL Administration:**
  - Visual DDL builders for Tables, Columns, Indexes, Foreign Keys, Constraints, Triggers, Partitions, Views, Foreign Tables, and PostgreSQL **RLS Policies**.
  - PostgreSQL Server Properties, Admin Objects, and **PgJobs (`pg_cron`)** management.
  - MySQL Server Properties, System Info, and **Users & Grants** editor.

#### 2. Visual & Diagnostic Tools
- **ERD Viewer:** Interactive Entity-Relationship Diagrams with image/PDF export.
- **Explain Plan Viewer:** Inspect query execution plans directly inside the Studio.
- **Schema Diff:** Compare database schemas across environments and inspect structural differences.
- **Observability Dashboard:** Monitor live server metrics and database health.

#### 3. Redis Insight Studio (Redis, Valkey, Dragonfly & KeyDB)
- Dedicated **Redis Workspace** for browsing, inspecting, and managing keys and server operations across Redis-compatible engines without needing a separate desktop client.

#### 4. Cross-Engine Migrator
- **4-Step Zero-Config Migration Wizard:** Connection setup → Database/Schema selection → Preflight checks → Live progress tracking.
- **Bidirectional SQL Migration (`MySQL ⇄ PostgreSQL`):**
  - Automated schema & data-type translation (`TINYINT(1)` ⇄ `BOOLEAN`, `JSON` ⇄ `JSONB`, `BLOB` ⇄ `BYTEA`, `ENUM` ⇄ `VARCHAR + CHECK`, `AUTO_INCREMENT` ⇄ `IDENTITY` with sequence sync, invalid date sanitization).
  - High-throughput async Rust streaming (`tokio` + `sqlx`), checkpointing, post-load index/FK creation, and automatic final `COUNT(*)` verification.
- **Cache Migration:** Supports **Redis ⇄ Valkey ⇄ Dragonfly**.

#### 5. Kaca AI Agent (ADK + MCP Integration)
- **Context-Aware AI Drawer:** Integrated AI assistant powered by the `kacasql` MCP toolset with schema-aware inspection and safe read-only query execution.
- **Multi-Persona Routing:** Tailored assistance across technical and business workflows.
- **Persistent Local Memory:** Learns schema context and user preferences over time via local SQLite memory (`Kaca Memory View`).
- **MCP Export:** Export your configured database connections for external AI coding agents.

#### 6. Security & Connectivity
- **SSH Tunneling** & **SSL/TLS (`rustls`)** support for cloud-managed databases (AWS RDS/Aurora, Google Cloud SQL/AlloyDB, Supabase, Neon, Railway, DigitalOcean, Docker/Localhost).
- **Local Encrypted Vault:** Credentials protected with **AES-256-GCM** encryption.
- **Offline Ed25519 License Verification:** Built-in licensing foundation for Community activation.

---

### 📦 Installation (macOS)
1. Download the `.pkg` installer matching your Mac architecture:
   - **Intel Mac:** `MovaDB_2.0.1_x64_Installer.pkg` -> https://github.com/halovina/movadb/releases/download/v2.0.1/MovaDB_2.0.1_x64_Installer.pkg
2. Run the installer to install **MovaDB** into `/Applications/MovaDB.app`.
