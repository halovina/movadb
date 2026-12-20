## 🚀 MovaDB v2.1.0 (Community Edition)

**MovaDB** is a fast, lightweight desktop database workbench built with **Rust + Tauri v2**, uniting **SQL Studio**, **Redis Insight Studio**, **Cross-Engine Migrator**, and **Kaca AI Agent** in a single native application.

**v2.1.0** upgrades the built-in AI database engine to **KacaSQL v2.0.0**, bringing native **SSH Bastion**, **declarative TLS**, **SQLite read-only support**, **1-Click MCP Connect** for external AI clients, and major performance & efficiency upgrades to **Kaca AI Agent**.

> **Platform Note:** This release provides the **macOS (`x64`)** installer (`MovaDB_2.1.0_x64_Installer.pkg`), which runs natively on Intel Macs and is also compatible with Apple Silicon Macs via **Rosetta 2**.

---

### ✨ What's New in v2.1.0 (Community Edition)

#### 1. KacaSQL v2.0.0 Integration (SSH Bastion, TLS & SQLite)
- **Native SSH Bastion Forwarding:** Kaca AI and exported MCP configs now connect directly through SSH bastions (password & OpenSSH private keys, including passphrase-encrypted keys) without manual `ssh -L` terminals or plaintext secrets in YAML.
- **Declarative TLS Support:** Automatic TLS configuration (`disable`, `prefer`, `require`) for PostgreSQL and MySQL connections.
- **SQLite Read-Only Support:** Ask Kaca and MCP export now work with local SQLite databases in strict read-only mode (`mode=ro`).
- **Expanded MCP Toolsets (`core` + `analytics`):** Includes KacaSQL v2.0 tools such as `check_connections`, `sample_rows`, `profile_table`, and `check_freshness`, plus compact JSON responses and default credential table protection.

#### 2. 1-Click MCP Connect (`movadb-kacasql`)
- Connect or disconnect your active read-only MovaDB database binding directly to **Claude Desktop**, **Gemini CLI**, and **Antigravity IDE** in one click.
- Includes live connection status detection (`Connected` / `Update Available` / `Not Connected`), atomic config writes, and automatic rotated backups.

#### 3. Faster & Smarter Kaca AI Agent (v2 Engine)
- **DBA Mode + Gemini BYOK + Local Memory (Free in Community):** Upgraded with smart Intent Routing, Schema Caching, Tool Output Compression, Session Compaction, Verified SQL Recipes, and SQL Dialect Guardrails for faster responses and lower token usage.
- **Automatic Re-Binding:** Switching databases, schemas, TLS modes, or SSH tunnel credentials cleanly re-binds Kaca without stale context.

#### 4. SQL Studio, Schema Diff & Reliability Improvements
- Improved **Schema Diff** accuracy and synchronization stability across PostgreSQL and MySQL.
- Refined SQL Editor insertion, autocomplete, and connection management reliability.
- **Safer macOS Upgrades:** The `.pkg` installer cleanly replaces `/Applications/MovaDB.app` and clears ephemeral runtime files while preserving your saved connections, encrypted vault, settings, and Kaca memory.

---

### 💎 Included in Community Edition (Free Forever)
- **SQL Studio (PostgreSQL, MySQL / MariaDB & SQLite):** Multi-tab CodeMirror 6 SQL editor, schema navigator, inline CRUD, visual DDL & table designer, ERD viewer, Explain Plan viewer, Schema Diff, SQL Dump Backup & Restore, and basic Observability (Metrics, Sessions, Locks).
- **Redis Insight Studio (Redis, Valkey, Dragonfly & KeyDB):** Key browser, CLI workbench, live Pub/Sub, Monitor stream, RediSearch & RedisJSON inspector, and bundle export/import.
- **Cross-Engine Migrator:** Bidirectional `MySQL ⇄ PostgreSQL ⇄ SQLite` and `Redis ⇄ Valkey ⇄ Dragonfly ⇄ KeyDB` migration with async Rust streaming and row-count verification.
- **Kaca AI Agent (Community):** DBA persona, local persistent memory, Gemini BYOK, and 1-Click MCP Connect for your `Personal` workspace.
- **Security & Connectivity:** SSH Tunneling, SSL/TLS, and local AES-256-GCM encrypted vault.

> **Looking for Pro or Enterprise?** Production Safety Guard, Zero-Downtime DDL Linter, Multi-Persona & Local LLM (Ollama / OpenAI-Compatible), PostgreSQL Lock/Index Hunter & RLS Simulator, Redis Memory Analyzer, Multi-Workspace Isolation, Team Git Sync, PII Masking Firewall, and Tamper-Evident Audit Logs are built right into MovaDB and can be unlocked via offline license activation.

---

### 📦 Installation (macOS)
1. Download the installer:
   - **macOS (`x64` / Intel & Apple Silicon via Rosetta 2):** `MovaDB_2.1.0_x64_Installer.pkg` -> https://github.com/halovina/movadb/releases/download/v2.1.0/MovaDB_2.1.0_x64_Installer.pkg
2. Run the installer to install or upgrade **MovaDB** in `/Applications/MovaDB.app`.
