# Backend Knowledge Base — Example
Last updated: 2026-03-15
Entries: 3

> Example of a populated domain file.

---

## FastAPI Dependency Injection — Verified 2026-03
- **Key facts:** Use `Depends()` for shared logic (auth, DB sessions). Dependencies are resolved per-request by default. Use `yield` dependencies for cleanup (DB connections). Async dependencies supported natively. Sub-dependencies work — FastAPI resolves the full tree.
- **Source:** FastAPI official docs
- **Confidence:** HIGH
- **Notes:** For expensive shared state (ML models, connection pools), use lifespan events instead of dependencies.
- **Last validated:** 2026-03-12

## PostgreSQL JSONB vs JSON — Verified 2026-03
- **Key facts:** Use JSONB almost always. JSONB is binary, supports indexing (GIN), faster queries. JSON preserves formatting and key order but cannot be indexed. Only use JSON if you need exact text preservation. JSONB storage is slightly larger due to binary overhead.
- **Source:** PostgreSQL docs + benchmarks
- **Confidence:** HIGH
- **Last validated:** 2026-03-08

## Redis Key Expiration Patterns — Verified 2026-02
- **Key facts:** Use TTL for cache invalidation. EXPIRE is O(1). Keys with no TTL persist forever — common source of memory leaks in production. Use SCAN (not KEYS) to find orphaned keys. Redis 7.0+ supports per-key memory tracking with MEMORY USAGE.
- **Source:** Redis docs, confirmed via production debugging
- **Confidence:** HIGH
- **Notes:** Re-verify Redis version-specific features — behavior changes across major versions.
- **Last validated:** 2026-02-20
