*MovaDB Docs • In-Memory RESP Studio*

# Redis / RESP Studio Guide

A dedicated native workspace for **Redis**, **Valkey**, **Dragonfly**, and **KeyDB** — featuring multi-engine auto-detection, production-safe `SCAN` key browsing, visual editors for every RESP data structure, CLI Workbench with Quick Playbooks, Live Pub/Sub, Monitor Stream, and Memory Breakdown & Valkey Readiness diagnostics.

<a id="redis-engines"></a>

## 1. Multi-Engine Auto-Detection `Redis · Valkey · Dragonfly · KeyDB`

Switch to the **Redis** workspace (lightning icon) in MovaDB's left Activity Rail. Upon connecting, MovaDB inspects server metadata via `INFO` to detect the exact RESP engine and unlock engine-specific capabilities automatically:

| Engine | Auto-Detected Capabilities |
| :--- | :--- |
| **Redis** | Full RESP data structures (`STRING`, `HASH`, `LIST`, `SET`, `ZSET`, `STREAM`), Redis 7.4+ field TTL (`HEXPIRE`), RediSearch & RedisJSON, `SLOWLOG`, and `MEMORY USAGE`. |
| **Valkey** | Detects `valkey_version`, Valkey server metrics, and native **Field TTL** (`HEXPIRE` / `HTTL`) on Valkey 8.0+. |
| **Dragonfly** | Detects `dragonfly_version`, native `ReJSON-RL` (`JSON.GET` / `JSON.SET`), and Dragonfly thread & memory telemetry. |
| **KeyDB** | Detects `keydb_version` and native **Subkey TTL** (`EXPIREMEMBER` / `PTTL`) on `HASH`, `SET`, and `ZSET`. |

**Cloud & Managed Targets:** AWS ElastiCache & MemoryDB, Google Cloud Memorystore, Upstash, Redis Cloud, DigitalOcean Managed Redis, Railway, and local Docker / Homebrew instances.

<a id="redis-setup"></a>

## 2. Setting Up a RESP Connection

1. **Enter Endpoint Details or Paste a URI**

   Configure `Host` (default `127.0.0.1`), `Port` (default `6379`), optional Redis 6+ ACL `Username`, `Password` (stored encrypted in OS Vault), and logical DB index (`db0` – `db15`) — or parse a connection URI:

   ```
   rediss://default@cache.example.com:6379/0
   ```

2. **Enable TLS, SSH Tunnel & Environment Tag**

   Toggle TLS (powered by native `rustls`) for cloud caches such as Upstash, ElastiCache, or Memorystore, optionally tunnel through an SSH bastion host, and assign an environment tag (`DEV` / `STAGING` / `PROD` + **Read-Only Lock**).

3. **Live Telemetry Bar & Keyspace Switcher**

   Once connected, the header displays real-time **Used Memory**, **Ops/sec**, **Hit Rate %**, **Connected Clients**, and **Total Keys**, alongside a 1-click **Keyspace Switcher (`db0`–`db15`)**.

<a id="redis-browser"></a>

## 3. Key Browser, Namespace Tree & Visual Editors `Community`

MovaDB scans keys safely using incremental `SCAN` cursors — never running blocking `KEYS *` commands against production instances.

```text
Keyspace [db0]  •  Filter: user:*  •  Type: ALL
├─ 📁 user (1,420 keys)
│   ├─ 📁 1001 (3 keys)
│   │   ├─ [HASH]   user:1001:profile     TTL: ∞       412 B
│   │   ├─ [JSON]   user:1001:prefs       TTL: 3540s   890 B
│   │   └─ [ZSET]   user:1001:activity    TTL: 86320s  2.1 KB
├─ 📁 session (8,910 keys)
└─ 📁 rate_limit (312 keys)
```

- **Tree View (`:`) vs Flat View:** Group flat keys automatically into virtual namespace folders split by `:` (with key counts and namespace bulk actions), or switch to Flat View to sort by type, TTL, and byte size.
- **Rich Data Type Editors:**
  - `STRING` / `JSON`: Auto-pretty JSON formatting and safe updates with `KEEPTTL` so existing expiration timers are preserved.
  - `HASH`: Inline `Field: Value` CRUD plus native **Field/Subkey TTL** (`HEXPIRE` on Valkey 8+/Redis 7.4+, `EXPIREMEMBER` on KeyDB).
  - `LIST` (`LPUSH`/`RPUSH`/`LSET`/`LREM`), `SET` (`SADD`/`SREM`), `ZSET` (live score updates), and `STREAM` (JSON entry inspector, `XADD`/`XDEL`).
- **RediSearch & RedisJSON Inspector:** Browse search indexes, inspect index schemas via `FT.INFO`, and view/edit structured JSON documents.
- **Export / Import Bundle:** Snapshot selected namespaces or key sets into portable bundles for local debugging and staging reproduction.

<a id="redis-workbench"></a>

## 4. CLI Workbench, Live Pub/Sub & Monitor Stream `Community`

#### Interactive CLI Workbench

Run single or multi-line RESP commands (<kbd>⌘↵</kbd>) with structured output, execution latency (`ms`), and engine-aware **Quick Playbooks** tailored to Redis, Valkey, Dragonfly, or KeyDB.

#### Live Pub/Sub & Monitor Stream

Subscribe to channels in real time, publish test payloads (`PUBLISH <channel> <msg>`), and inspect live server traffic via the Monitor stream with pause/filter controls.

```
# Example multi-command diagnostic playbook in Workbench
PING
INFO memory
SLOWLOG GET 10
CLIENT LIST
```

<a id="redis-memory"></a>

## 5. Memory Breakdown, Slowlog & Valkey Readiness `Pro`

Pinpoint cache bloat, unbounded keys, and engine migration blockers before they impact production latency:

| Diagnostic Tool | What It Analyzes |
| :--- | :--- |
| **Memory Breakdown per Prefix** | Samples keyspaces to rank top memory-consuming prefixes (e.g., `session:*`, `cache:catalog:*`) and data-type distribution. |
| **No-TTL Key Hunter** | Detects keys stored without an expiration (`TTL = -1`) that cause silent memory leaks in caches. |
| **Valkey & Dragonfly Readiness** | Audits modules, commands, and configuration to verify drop-in migration readiness from Redis to Valkey or Dragonfly. |
| **Bulk TTL & Delete Dry-Run** | Simulates bulk `EXPIRE` or `DEL` operations on a glob pattern and previews exact matched keys before modifying live data. |
| **Slowlog & Connected Clients** | Inspects slowest commands from `SLOWLOG GET` (in `µs`) and active client connections from `CLIENT LIST`. |

<a id="redis-migration"></a>

## 6. Cross-Engine RESP Migration (`Redis ⇄ Valkey ⇄ Dragonfly ⇄ KeyDB`)

Click **Migrate** in the Activity Rail and select **In-Memory RESP** to copy keys directly between any two RESP servers with:

- **Key Pattern & Data Type Filtering:** Target specific prefixes (e.g., `session:*`) and data types.
- **Prefix Remapping:** Strip source prefixes (`prod:`) and add target prefixes (`staging:`) on the fly.
- **TTL & Conflict Policies:** Preserve source TTL, persist all, or set fixed TTL; choose *Overwrite*, *Skip If Exists*, or *Flush Target DB*.
- **Dry-Run Preview:** Verify transformed key mappings (`Source Key → Target Key`) before starting live transfer.

<a id="redis-faq"></a>

## Redis / RESP Studio FAQ

### Is browsing keys safe on a busy production Redis cluster?

Yes. MovaDB uses cursor-based `SCAN` with bounded batch sizes instead of `KEYS *`, so it never blocks the Redis event loop.

### Does editing a `STRING` or `JSON` key reset its TTL?

No. MovaDB saves updates with `KEEPTTL` enabled by default so your existing expiration timer remains intact unless you explicitly change the TTL.

---

**← Previous Driver:** [DuckDB & MotherDuck Guide](./duckdb.md) | **Next Guide →:** [Cross-Engine Migrator Guide](./migrator.md)

---

*Source: [https://halovina.com/products/movadb/docs/redis/](https://halovina.com/products/movadb/docs/redis/)*
