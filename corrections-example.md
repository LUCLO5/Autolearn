# Corrections Log — Example
Last updated: 2026-03-15
Entries: 2

> Example of a populated corrections file. In production, this only grows.

---

## 2026-03-15 — PostgreSQL Connection Pooling
- **What I said:** Recommended setting max_connections to 200 for a 50-user app
- **What is actually true:** PostgreSQL performs poorly above ~100 connections. Use PgBouncer for connection pooling instead of raising max_connections.
- **Source:** PostgreSQL documentation + user correction after testing showed degraded performance
- **Why I was wrong:** Applied a generic "more connections = more throughput" assumption without considering PostgreSQL's process-per-connection model
- **Rule going forward:** Always recommend connection pooling (PgBouncer/pgpool) before suggesting max_connections increases. Check current connection count vs. active queries first.

## 2026-03-10 — Next.js App Router Caching
- **What I said:** Stated that fetch requests in Server Components are cached by default and need explicit opt-out
- **What is actually true:** As of Next.js 15, fetch requests are NOT cached by default. This was changed from Next.js 14 behavior.
- **Source:** Next.js 15 release notes, confirmed via web search
- **Why I was wrong:** Training data reflected Next.js 14 behavior. Did not verify against current version before answering.
- **Rule going forward:** Always check the user's Next.js version before giving caching advice. Search for current default behavior — this has changed across versions.
