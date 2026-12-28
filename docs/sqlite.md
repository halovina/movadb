*MovaDB Docs • Database Drivers*

# SQLite Driver Guide

A clean, file-centric workspace for **SQLite 3** (`.db`, `.sqlite`, `.sqlite3`) — zero server boilerplate, instant `PRAGMA` visibility, safe transactional table rebuild previews, and strict read-only MCP export.

<a id="sqlite-setup"></a>

## 1. Opening a SQLite Database File `Embedded File Engine`

1. **Select SQLite in New Database Connection**

   Press <kbd>^⇧N</kbd>, choose **SQLite**, and browse to any local `.db`, `.sqlite`, or `.sqlite3` file — or paste a file URI directly:

   ```
   sqlite:///Users/developer/projects/app/erp.db
   ```

2. **Optional Read-Only Lock & Save**

   Enable **Read-Only Lock** when inspecting a live app or mobile simulator database so MovaDB never modifies the file. Click <kbd>Save & Connect</kbd>.

<a id="sqlite-navigator"></a>

## 2. File-Centric Navigator & Live PRAGMA Strip

Unlike server databases, SQLite has no multi-schema server hierarchy. MovaDB renders your tables directly beneath a live **File & PRAGMA Info Strip** so you immediately see file size, journal mode (`WAL` / `DELETE`), and foreign key enforcement status (`FK: ON/OFF`) without running manual `PRAGMA` queries.

```text
Local SQLite DB  [SQLITE]  erp.db
├─ 📄 erp.db  •  14.2 MB  •  WAL  •  FK: ON    ← Clickable PRAGMA status strip
├─ Tables (with live row counts)
├─ Views
├─ Indexes
├─ Triggers
├─ Virtual Tables (shown when FTS5 / R-Tree tables exist)
├─ Attached DBs (shown when ATTACH DATABASE is active)
└─ File & Pragmas (Journal mode, Page size, VACUUM, Integrity Check, Reveal in Finder)
```

<a id="sqlite-properties"></a>

## 3. SQLite Table Properties & Safe Rebuild Table SQL

MovaDB's Table Properties inspector adapts natively to SQLite's capabilities and constraints:

- **SQLite-Native Chips:** Displays `STRICT` and `WITHOUT ROWID` flags when defined on the table, plus `AUTOINC` primary key markers.
- **Safe Rebuild Table Preview:** Standard SQLite `ALTER TABLE` does not support in-place column type changes or certain constraint modifications. When you stage such edits, MovaDB generates a transparent transactional rebuild script inside **Preview SQL**: `BEGIN; CREATE TABLE "_new_invoices" (...); INSERT INTO "_new_invoices" SELECT... FROM "invoices"; DROP TABLE "invoices"; ALTER TABLE "_new_invoices" RENAME TO "invoices"; COMMIT;`
- **Clear Rows vs Truncate:** Because SQLite has no `TRUNCATE TABLE` statement, MovaDB provides **Clear Rows (DELETE)** with clear confirmation instead of running invalid SQL.

<a id="sqlite-maintenance"></a>

## 4. Maintenance, Migration & Read-Only MCP

#### File Maintenance `Community`

Run `VACUUM` to reclaim disk space, `ANALYZE` to refresh query planner stats, `PRAGMA integrity_check`, or **Reveal in Finder** right from *File & Pragmas*.

#### Relational Migration `Community`

Migrate seamlessly between **SQLite ⇄ PostgreSQL ⇄ MySQL** when graduating a local prototype to a production server database.

#### Kaca AI & MCP Export `Community`

Expose local SQLite connections in strict read-only mode to Claude Desktop, Cursor, Windsurf, or Antigravity via MovaDB's built-in `kacasql` MCP exporter.

#### Data Grid & Export `Community`

Filter, sort, stage inline cell edits (<kbd>⌘S</kbd>), and export query results to `CSV`, `JSON`, or `SQL INSERT`.

<a id="sqlite-faq"></a>

## SQLite FAQ

### Why does SQLite show `FK: OFF` on some databases?

SQLite disables foreign key enforcement per connection by default unless `PRAGMA foreign_keys = ON;` is set. MovaDB surfaces this status directly in the Navigator info strip so you are never surprised by silent FK bypasses.

---

**← Previous Driver:** [MySQL & MariaDB Driver](./mysql.md) | **Next Driver →:** [SQL Server (MSSQL) Driver](./mssql.md)

---

*Source: [https://halovina.com/products/movadb/docs/sqlite/](https://halovina.com/products/movadb/docs/sqlite/)*
