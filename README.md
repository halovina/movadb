## MovaDB v2.2.0 — Community Edition

MovaDB v2.2.0 focuses on making your daily **SQL Studio** workflow faster, smoother, and more ergonomic — bringing interactive result analytics, reusable parameterized queries, spreadsheet-grade inline editing, two-way Foreign Key exploration, and focused ERD navigation to all Community users.

---

### 📦 Installation (macOS)

Download the installer:
- **macOS (x64 / Intel & Apple Silicon via Rosetta 2):** `MovaDB_2.2.0_x64_Installer.pkg` https://github.com/halovina/movadb/releases/download/v2.2.0/MovaDB_2.2.0_x64_Installer.pkg

Run the installer to install or upgrade MovaDB in `/Applications/MovaDB.app`.

---

### ✨ What's New in Community Edition

#### 1. Result Grid Power-Ups
- **Instant Selection Stats**: Select multiple cells or columns in the SQL result grid to instantly view live summary statistics (`Count`, `Sum`, `Avg`, `Min`, `Max`) directly in the result footer.
- **Result Snapshot & Diff View**: Pin any query result as a baseline snapshot and compare subsequent runs side-by-side to validate query refactors or data changes.
- **Lightweight Quick Chart (SVG)**: Visualize query results directly inside the result pane with fast, zero-bloat SVG charts.

#### 2. Query Parameters Bar & Cursor-Aware Snippets
- **Interactive Parameters Bar**: Automatically detects `:param` and `{{param}}` placeholders (safely ignoring string literals, SQL comments, and PostgreSQL `::type` casts) with remembered last-used values.
- **Cursor-Aware Snippet Insertion**: Inserting saved bookmarks or SQL snippets now inserts cleanly at the current cursor position instead of overwriting the entire editor, plus custom snippet autocomplete.

#### 3. Table Browser — Staged Edits Polish
- **Inline Diff Tooltip (`old → new`)**: Hover over any staged cell to preview the original vs. modified value with a one-click **Revert Cell** action.
- **Granular Row Revert**: Revert staged updates, deletions, or draft inserts per individual row without discarding your other pending edits.
- **Spreadsheet Bulk Paste (`Cmd+V` / `Ctrl+V`)**: Paste multi-cell TSV/CSV ranges directly from Excel or Google Sheets into the Table Browser as staged edits.

#### 4. Two-Way Foreign Key Navigation
- **FK Quick Peek Drawer**: `Alt+Click` (or click the peek icon) on a foreign key cell to inspect the referenced record in a slide-over drawer without losing your current tab context.
- **Reverse Foreign Keys (*Referenced By*)**: Discover which tables reference the current row/table directly from the inspector.

#### 5. Visual ERD — Focus Mode & SVG Export
- **Subgraph Focus Mode (`All | 1 Hop | 2 Hops`)**: Isolate directly related tables on large schemas (50–100+ tables) — auto-layout, Mermaid output, and exports all follow the active focus.
- **Fit-to-Screen & Vector Export**: Added one-click **Fit-to-Screen** viewport reset and crisp **Export SVG** alongside PNG/JPG/PDF.

---

### ⚡ Architecture & Performance Improvements
- **Modular SQL Studio Refactor**: Refactored core Studio views (`SqlQueryTabView`, `TableTabView`, `ErdTabView`, `StudioWorkspace`, `NewViewTabView`, `NewForeignTableTabView`) into smaller, memory-efficient submodules for snappier tab switching and grid interactions.
- **Native Runtime & Packaging Improvements**: Upgraded bundled runtime infrastructure to native compiled binaries (Rust & Go) with cleaner macOS `.pkg` and Windows `.msi` / `.exe` / `.msix` packaging.

---

### ✅ Included in Community Edition (Free Forever)
- **SQL Studio**: PostgreSQL, MySQL/MariaDB, and SQLite browser, visual filter, staged inline edits, ERD viewer, query bookmarks, result diff & charts.
- **Redis Insight**: Key browser, TTL manager, value editors (String, Hash, List, Set, ZSet, Stream, JSON), and CLI console.
- **Cross-Engine Migrator**: Bidirectional MySQL ⇄ PostgreSQL and Redis ⇄ Valkey ⇄ Dragonfly migrations.

> Looking for **Kaca AI Agent**, **Production Safety Guard**, **DDL Linter**, **PostgreSQL Lock/Index Hunter**, **RLS Simulator**, **Redis Memory Analyzer**, or **Team / Enterprise** governance? Upgrade anytime in-app via **License Settings**.
