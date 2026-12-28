*MovaDB Docs • Database Drivers*

# MySQL & MariaDB Driver Guide

Connect natively to **MySQL 5.7.8 – 9.x** (8.0 & 8.4 LTS recommended) and **MariaDB 10.2.7 – 11.x** with zero JDBC setup. Supports `caching_sha2_password`, `utf8mb4` collations, InnoDB properties, `performance_schema` slow query profiling, and visual InnoDB deadlock parsing.

<a id="mysql-overview"></a>

## Supported Versions & Cloud Services `MySQL 5.7 – 9.x · MariaDB 10.2 – 11.x`

- **Engines:** MySQL 8.0, 8.4 LTS, 9.x, 5.7.8+, and MariaDB 10.2.7–11.x via native MySQL wire protocol and `information_schema` introspection.
- **Authentication:** `caching_sha2_password`, `mysql_native_password`, SSH bastion tunneling, and `Pro` Cloud IAM (AWS RDS/Aurora IAM & GCP Cloud SQL IAM).
- **Managed Cloud Targets:** AWS RDS & Aurora MySQL, Google Cloud SQL for MySQL, Azure Database for MySQL, PlanetScale, DigitalOcean Managed MySQL, Railway, and local Docker / Homebrew instances.

<a id="mysql-setup"></a>

## 1. Setting Up a MySQL / MariaDB Connection

1. **Open New Database Connection**

   Click <kbd>+</kbd> in the Navigator header or press <kbd>^⇧N</kbd>, then select **MySQL / MariaDB** (default port `3306`).

2. **Enter Host Details or Quick-Paste a Connection URI**

   Paste a standard MySQL connection URI into **Quick Paste Connection URI /.env** and click <kbd>Parse</kbd> (then enter your password in the OS Vault password field):

   ```
   mysql://app_user@127.0.0.1:3306/ecommerce_mysql?sslmode=prefer
   ```

3. **Configure Safety Tag & Connect**

   Assign `DEV`, `STAGING`, or `PROD`, enable **Read-Only Lock** for production replicas, click <kbd>Test Connection</kbd>, then click <kbd>Save & Connect</kbd>.

<a id="mysql-settings"></a>

### Connection Settings Reference

| Field | Default / Example | Notes |
| :--- | :--- | :--- |
| **Host & Port** | `127.0.0.1` · `3306` | Use mapped host ports (e.g., `3308`) when connecting to local Docker MySQL containers. |
| **Database** | Optional | Leave blank to browse all accessible schemas on the server, or pick a default database. |
| **SSL / TLS Mode** | `Prefer` / `Require` | Powered by native `rustls`. Use `Require` or `Verify-Full` for RDS, Cloud SQL, and PlanetScale. |
| **SSH Tunnel** | Optional Bastion | Route MySQL traffic securely over an SSH jump host using private key or password authentication. |
| **Cloud IAM Auth** | `Pro` | Ephemeral token authentication for AWS RDS/Aurora MySQL and GCP Cloud SQL with automatic TLS. |

<a id="mysql-objects"></a>

## 2. Navigator & MySQL Database Objects

Because MySQL treats a *Database* and a *Schema* as equivalent, MovaDB uses a flat, compact database-focused tree without unnecessary nesting. Switch databases via the single-row dropdown or toggle **All Databases Tree** when comparing multiple schemas side by side.

```text
MySQL / MariaDB Server (127.0.0.1:3306)
├─ [ Database Switcher ▾ ]  [ + DB ]
├─ Tables (with row estimates & InnoDB data + index footprint)
├─ Views
├─ Indexes (schema-wide overview)
├─ Routines & Automation (Stored Procedures, Functions, Triggers, Events)
└─ Server & Admin (Users & Grants, Variables / Status, Engine & System Info)
```

<a id="mysql-properties"></a>

## 3. InnoDB Table Properties & Staged DDL

Press <kbd>F4</kbd> on any MySQL table to inspect MySQL-native metadata without PostgreSQL clutter:

- **Telemetry Strip:** Displays estimated rows, Data + Index size, Storage Engine (`InnoDB` / `MyISAM`), default collation (e.g., `utf8mb4_0900_ai_ci`), and current `AUTO_INCREMENT` counter.
- **Column Details:** Shows full types (`varchar(255)`, `int unsigned`, `ENUM` values popover, generated columns), per-column collation, `AUTO_INC`, and column comments.
- **Maintenance Actions:** Run `OPTIMIZE TABLE`, `TRUNCATE TABLE`, or `DROP TABLE` safely with staged SQL preview and production guardrails.

<a id="mysql-diagnostics"></a>

## 4. Performance Tuning & InnoDB Deadlock Parser

#### Slow Query Profiler `Pro`

Inspects heaviest statements from MySQL `performance_schema` alongside visual `EXPLAIN` Before/After diffing (*Pin as Baseline*) and 1-Click Kaca AI Diagnose.

#### Zero-Downtime DDL Linter `Pro`

Flags table-locking `ALTER TABLE` operations in Schema Diff scripts and exports safe `up.sql` / `down.sql` migration bundles.

#### MySQL InnoDB Deadlock Parser `Enterprise`

Parses `SHOW ENGINE INNODB STATUS` directly from a live connection or raw error log into a clear breakdown of transactions, locks held/waiting, and the rolled-back victim.

#### Live Process & Lock Manager `Community`

Monitors active sessions from `SHOW FULL PROCESSLIST` with auto-refresh and safe query termination for stuck connections.

<a id="mysql-faq"></a>

## MySQL & MariaDB FAQ

### Does MovaDB support MySQL 8.4 LTS `caching_sha2_password`?

Yes. Both `caching_sha2_password` and legacy `mysql_native_password` work natively over TLS and local connections.

### Can I migrate directly between MySQL and PostgreSQL?

Yes. Right-click any database or table and choose **Compare / Migrate** to launch the 4-Step Cross-Engine Migrator with automatic `AUTO_INCREMENT ⇄ IDENTITY` conversion, date sanitization (`0000-00-00`), and final `COUNT(*)` verification.

---

**← Previous Driver:** [PostgreSQL Driver Guide](./README.md#pg-driver) | **Next Driver →:** [SQLite Driver Guide](./sqlite.md)

---

*Source: [https://halovina.com/products/movadb/docs/mysql/](https://halovina.com/products/movadb/docs/mysql/)*
