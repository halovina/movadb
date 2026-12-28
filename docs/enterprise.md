*MovaDB Docs • Team & Enterprise Governance*

# Team Collaboration & Enterprise Governance Guide

Scale MovaDB safely across engineering teams, consultancies, and regulated enterprises — with zero-server **Team Git Sync (`.movadb`)**, multi-workspace isolation, **Living Data Dictionary**, executive PDF reporting, **PII Masking Firewall**, **Tamper-Evident Audit Logs**, and **Strict Air-Gapped Mode**.

<a id="ent-team"></a>

## 1. Team Collaboration & Multi-Project Workspaces `Enterprise`

#### Multiple Workspaces & Client Isolation

Create isolated workspaces per team, product, or client — each with its own connection profiles, Kaca AI memory store, custom accent color, and workspace logo so environments never bleed together.

#### Team Git Sync (`.movadb`)

Sync connection profiles, workspace rules, and shared Kaca AI memories via Git repositories or shared folders with no central vendor cloud required, protected by authenticated passphrase encryption and on-focus conflict detection.

#### Living Data Dictionary

Displays rich table and column documentation directly inside the Table Browser and SQL Editor by combining database comments with curated business rules and schema gotchas from Team Memory.

#### 1-Click Executive & DBA Health PDF Reports

Generate workspace-branded PDF reports in one click covering DBA Health, PostgreSQL diagnostics, Redis memory & Valkey readiness, and MySQL InnoDB deadlock analysis.

<a id="ent-policy"></a>

## 2. Organization Policy / MDM `Enterprise`

Deploy cryptographically signed organization policy bundles via your existing MDM or configuration management tool to enforce baseline controls across every developer workstation:

- **Connection & Write Guardrails:** Enforce read-only mode on tagged production endpoints and require TLS on remote connections.
- **AI Mode Controls:** Restrict Kaca AI to `local_llm_only` (Ollama / intranet server) or disable AI features completely in regulated environments.
- **Policy Violation Auditing:** Blocked actions are recorded automatically in the local tamper-evident audit log.

<a id="ent-pii"></a>

## 3. PII Masking Firewall & Break-Glass Unmask `Enterprise`

Protect sensitive customer data from shoulder-surfing, screen-sharing leaks, and accidental CSV exports:

- **Automatic PII Detection & Masking:** Detects and masks sensitive fields — including email addresses, phone numbers, payment card numbers, and national identity numbers — directly inside query results and table grids.
- **Controlled Break-Glass Unmask:** Authorized engineers can temporarily reveal masked values when debugging an incident; every break-glass unmask event is logged in the audit trail.

<a id="ent-audit"></a>

## 4. Tamper-Evident Audit Log & SIEM Export `Enterprise`

Every security-relevant action — executed queries, DDL changes, data exports, break-glass PII unmasks, database migrations, and policy violations — is recorded in a locally stored, hash-chained audit trail with checkpoint integrity verification.

| Export Format | Recommended Integration |
| :--- | :--- |
| **JSON** | Elastic / OpenSearch, Datadog, Loki, custom compliance pipelines. |
| **CSV** | Internal audit reviews, GRC evidence packages, spreadsheet analysis. |
| **CEF (Common Event Format)** | Enterprise SIEM platforms (Splunk, Microsoft Sentinel, QRadar, ArcSight). |

<a id="ent-airgapped"></a>

## 5. Strict Air-Gapped Mode `Enterprise`

For classified, banking, healthcare, or zero-egress networks, **Strict Air-Gapped Mode** blocks all outbound internet traffic from MovaDB — including telemetry and external cloud LLM endpoints — while allowing only explicitly allowlisted intranet CIDRs and internal domains (such as private database subnets and self-hosted Ollama/vLLM inference servers).

> **Need an Enterprise Evaluation or Custom MDM Deployment?**
>
> Compare Community, Pro, and Enterprise capabilities on the [MovaDB Pricing page](https://halovina.com/products/movadb/pricing/) or contact our team for a guided Enterprise trial.

---

**← Previous Guide:** [Kaca AI & MCP Guide](./kaca-ai.md) | **Back to Hub →:** [MovaDB Documentation Home](./README.md)

---

*Source: [https://halovina.com/products/movadb/docs/enterprise/](https://halovina.com/products/movadb/docs/enterprise/)*
