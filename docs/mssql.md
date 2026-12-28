*MovaDB Docs • Database Drivers*

# SQL Server (MSSQL) Driver Guide

A fast, native desktop workspace for **Microsoft SQL Server (2017 – 2022)** and **Azure SQL Database** — zero ODBC/JDBC driver setup, SSMS-familiar Object Explorer, T-SQL `GO` batch execution, and a built-in **MSSQL → PostgreSQL / MySQL** migrator.

<a id="mssql-setup"></a>

## 1. Setting Up a SQL Server Connection `SQL Server · Azure SQL`

Open **New Database Connection** (<kbd>^⇧N</kbd>) and pick **SQL Server** (default port `1433`), or paste either a URI or ADO.NET connection string into **Quick Paste Connection URI /.env**:

```
sqlserver://sa@127.0.0.1:1433/ecommerce_mssql?sslmode=prefer
Server=127.0.0.1,1433;Database=ecommerce_mssql;User Id=sa;
```

> **Figure 1.** SQL Server connection dialog in MovaDB showing Host/Port, OS Vault masked password, SSL Mode, **Trust Server Certificate** (for Docker / self-signed TLS), **Named Instance** (e.g., `SQLEXPRESS`), and SSH Tunnel support.

<a id="mssql-settings"></a>

### Connection Settings Reference

| Field | Default / Example | Description |
| :--- | :--- | :--- |
| **Host & Port** | `127.0.0.1` · `1433` | TCP endpoint of SQL Server or Azure SQL (`*.database.windows.net`). |
| **Named Instance** | `SQLEXPRESS` (optional) | Connect to named SQL Server instances without manually resolving dynamic ports. |
| **TLS / SSL Mode** | `Strict (TDS 8.0)` / `Mandatory` / `Prefer` | Encrypted TDS transport via native `rustls`. Enable **Trust Server Certificate** for local Docker or self-signed dev servers. |
| **Authentication** | SQL Auth / `Pro` Azure Entra ID | Standard SQL Server login (stored in OS Vault) or passwordless **Azure Entra ID** token authentication for Azure SQL. |
| **SSH Tunnel** | Optional Bastion | Tunnel TDS traffic through an SSH jump host to reach private VPC SQL Server instances. |

<a id="mssql-navigator"></a>

## 2. SSMS-Style Object Explorer

MovaDB mirrors the muscle memory of SSMS and Azure Data Studio while keeping system noise tucked away. Toggle between **Flat** (`dbo.Orders`, `sales.Invoices`) and **By Schema** views directly in the Navigator header, and reveal system databases (`master`, `model`, `msdb`, `tempdb`) only when needed.

```text
SQL Server Connection  [MSSQL]  127.0.0.1:1433
├─ Databases (active database + lazy-loaded peer databases)
│   ├─ Schemas (dbo, sales, hr, ...)
│   ├─ Tables (Columns, Keys, Constraints, Indexes, Triggers)
│   ├─ Views
│   └─ Programmability
│       ├─ Stored Procedures
│       ├─ Functions (Scalar & Table-Valued)
│       ├─ Database Triggers
│       ├─ Sequences, Synonyms & User-Defined Types
└─ System Databases (hidden by default via toggle)
```

<a id="mssql-tsql"></a>

## 3. T-SQL Query Editor, `GO` Batches & Properties

- **T-SQL Autocomplete & `GO` Batch Execution:** Write multi-batch T-SQL scripts separated by `GO` and execute them cleanly with <kbd>⌘↵</kbd>.
- **Table Properties Inspector & Inline CRUD:** Inspect columns, `IDENTITY` seeds, indexes, foreign keys, and constraints; stage inline cell edits with T-SQL `UPDATE [dbo].[Table]` preview before committing (<kbd>⌘S</kbd>).
- **Backup, Restore & SQL Script Generator:** Generate clean T-SQL DDL/DML scripts or run backup/restore workflows directly from the right-click context menu.

```
-- Multi-batch T-SQL example with GO separator
SELECT TOP 20 o.id, o.status, o.total_amount
FROM [dbo].[orders] o
ORDER BY o.ordered_at DESC;
GO

EXEC sp_help '[dbo].[orders]';
GO
```

<a id="mssql-migrator"></a>

## 4. Migrating SQL Server to PostgreSQL or MySQL

Right-click any SQL Server database or table and select **Compare / Migrate** to open MovaDB's built-in cross-engine migration pipeline:

#### Standard Migration `Community`

Migrate up to 5 tables per run from `MSSQL → PostgreSQL / MySQL` with automatic T-SQL type mapping (`NVARCHAR`, `UNIQUEIDENTIFIER`, `DATETIME2`, `BIT`).

#### Large-Scale & PII Scrubbing `Enterprise`

Unlimited tables with resumable checkpoints, topological FK sort, schema mapping, computed columns, identity sequence sync, streaming PII anonymization, and Migration Sign-Off PDF.

<a id="mssql-faq"></a>

## SQL Server FAQ

### Why does my Docker SQL Server container fail TLS verification?

Official SQL Server Docker images ship with a self-signed certificate by default. Enable **Trust Server Certificate** in the connection modal for local Docker instances; keep it disabled in production with a trusted CA.

---

**← Previous Driver:** [SQLite Driver Guide](./sqlite.md) | **Next Driver →:** [DuckDB & MotherDuck Guide](./duckdb.md)

---

*Source: [https://halovina.com/products/movadb/docs/mssql/](https://halovina.com/products/movadb/docs/mssql/)*
