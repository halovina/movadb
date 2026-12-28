*MovaDB Docs • AI & MCP*

# Kaca AI Agent & MCP Export Guide

Context-aware AI assistance built directly into MovaDB Studio — featuring specialized **DBA**, **Analyst**, and **Business** personas, **Persistent AI Memory**, Cloud BYOK or 100% **Local LLM (Ollama / OpenAI-Compatible)**, and strict read-only **MCP Export** for external AI clients.

<a id="kaca-personas"></a>

## 1. Kaca Chat Drawer & Specialized Personas

Click **Kaca** in the top toolbar (or press <kbd>⌘I</kbd> inside the SQL Editor for inline AI edit) to open the context-aware assistant. Kaca automatically understands your active connection dialect, open tables, and editor SQL without manual schema copy-pasting.

#### DBA Persona `Community`

Acts as your DBA & fullstack backend advisor: explains schemas, writes dialect-accurate SQL, reviews indexes, diagnoses lock contention, and flags risky DDL.

#### Analyst & Business Personas `Pro`

**Analyst** builds aggregations, CTEs, and DuckDB/SQL analytics queries; **Business** translates metrics and query results into concise executive summaries.

<a id="kaca-memory"></a>

## 2. Persistent AI Memory `Community`

Unlike stateless chat boxes, Kaca maintains a local **Persistent AI Memory** per workspace that remembers:

- **Business Rules:** e.g., *"Exclude test tenants and cancelled orders when calculating MRR."*
- **Schema Gotchas:** e.g., *"`orders.total_amount` is stored in minor units for IDR."*
- **Query Habits & Past Findings:** preferred join paths, partition keys, and prior index recommendations across sessions.

In `Enterprise`, teams share curated memories via **Team Git Sync (`.movadb`)** and surface them inline through the **Living Data Dictionary**.

<a id="kaca-providers"></a>

## 3. LLM Providers (Cloud BYOK & 100% Local / Intranet)

| Provider Mode | Tier | Details |
| :--- | :--- | :--- |
| **Cloud BYOK — Gemini** | `Community` | Bring your own Google AI Studio API key (stored encrypted in OS Vault). |
| **Cloud BYOK — OpenAI & Anthropic** | `Pro` | Connect your own OpenAI or Anthropic Claude API keys directly from MovaDB. |
| **Local & Self-Hosted LLM** | `Pro` | Run Kaca 100% locally or on your private intranet via **Ollama**, **vLLM**, **LM Studio**, **LocalAI**, or any OpenAI-Compatible endpoint — zero schema metadata leaves your network. |

<a id="kaca-diagnose"></a>

## 4. 1-Click Kaca AI Diagnose `Pro`

From any `EXPLAIN` plan, **Slow Queries** row, or DBA diagnostics panel, click **Ask Kaca / Diagnose** to send the execution plan and table index metadata directly to the Kaca DBA persona for concrete index recommendations and query rewrites.

<a id="kaca-mcp"></a>

## 5. Strict Read-Only MCP Export (`kacasql`) `Community`

Export your MovaDB connections (**PostgreSQL, MySQL, SQLite, and DuckDB**) to external AI clients — including **Claude Desktop**, **Cursor**, **Windsurf**, and **Antigravity** — through MovaDB's built-in strict read-only `kacasql` MCP server.

- **Strict Read-Only SQL Guard:** Blocks all write/DDL statements (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`) and enforces dialect-aware guards (including DuckDB read-only protections).
- **Workspace Scope:** Exports connections from the `Personal` workspace in Community, and supports multi-workspace isolation in `Enterprise`.
- For full MCP toolset and configuration reference, see the [KacaSQL MCP Documentation →](https://halovina.com/products/kacasql/docs/).

<a id="kaca-matrix"></a>

## 6. Kaca AI Capabilities by Edition

| Capability | Community | Pro | Enterprise |
| :--- | :--- | :--- | :--- |
| Kaca Chat Drawer & Local Persistent Memory | Included | Included | Included |
| Personas | DBA | DBA, Analyst, Business | All Personas |
| MCP Export (`kacasql` Read-Only) | Personal Workspace | Included | Multi-Workspace |
| Cloud BYOK — Gemini | Included | Included | Included |
| Cloud BYOK — OpenAI & Anthropic | — | Included | Included |
| Local / Self-Hosted LLM (Ollama, vLLM, LM Studio) | — | Included | Included |
| 1-Click Kaca AI Diagnose | — | Included | Included |
| Team Shared Memory, Living Dictionary & Air-Gapped Governance | — | — | Included |

---

**← Previous Guide:** [Cross-Engine Migrator Guide](./migrator.md) | **Next Guide →:** [Team & Enterprise Governance](./enterprise.md)

---

*Source: [https://halovina.com/products/movadb/docs/kaca-ai/](https://halovina.com/products/movadb/docs/kaca-ai/)*
