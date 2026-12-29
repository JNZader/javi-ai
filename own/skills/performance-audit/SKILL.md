---
name: performance-audit
description: >
  Read-only performance audit of any repository: latency measurement, database access, N+1 queries, pagination, caching, connection pools, memory, concurrency, and conditional frontend checks, with file:line evidence.
  Trigger: performance audit, performance review, slow queries, N+1, scalability review, or "why is this app slow?" from the code.
license: MIT
metadata:
  author: javi-ai
  version: "1.0"
  tags: [performance, audit, latency, database, scalability]
  category: analysis
allowed-tools: Read, Bash, Glob, Grep
---

# Performance Audit

Perform a **strictly read-only** audit of how a repository is built and instrumented for performance. Find code and configuration that make latency, throughput, or resource use worse as data and traffic grow, and check whether the project can measure performance honestly. Write the final audit report in the user's language.

This skill lives in the `own/` layer (ADR-003). It audits static evidence only; it does not run load tests, profilers, or database queries.

If `preprod-security-audit` also runs, keep findings in this skill's dimension here and cite them by ID from the preprod report instead of re-rating them.

## Purpose

Decide, with evidence, whether a repository has performance risks that surface under realistic data volume or traffic, and whether the team can detect them. The deliverable is a report with a verdict (`READY`, `READY WITH CONDITIONS`, or `NOT READY`), repo-confirmed findings, runtime settings not confirmable from source, and proposed measurements for the owner.

---

## When to Activate

- The user asks for a performance, latency, scalability, or slow-query audit of a repository
- The user wants to know whether the code will hold up as data or traffic grows

**Do NOT activate when:**
- The user asks to optimize, refactor, or commit changes (read-only skill)
- The user asks to run a load test, benchmark, or profiler (propose it instead)
- The scope is timeouts, retries, breakers, or overload shedding (`resilience-audit`), including database statement, lock, and pool acquisition timeouts
- The scope is SLOs, SLO dashboards, or alerting (`reliability-audit`); this skill checks only diagnostic instrumentation
- The scope is a single PR or diff (`pr-review` or `adversarial-review`)

---

## Critical Rules

1. **Read-only:** do not modify code, commit, fetch, check out branches, install tools, start services, or connect to any database or running system.
2. **Record scope first:** capture branch and commit first; read remote refs only via read-only GET API calls.
3. **Exact evidence:** every repo finding cites `path/file:line`, a query, migration, config key, or dependency.
4. **Three evidence classes:**
   - **Code-evidenced findings** from files in the repository.
   - **Runtime / infrastructure settings** not in the repo (server parameters, instance sizes, CDN, production metrics) go in **To verify in infrastructure / operations**.
   - **Claims only measurement can prove** (actual percentiles, throughput, query plans, memory growth) go in **Proposed measurements or drills**. Never state a measured result.
5. **Static suspicion is not proof.** A suspected N+1 or missing index is a risk finding; its cost depends on volume and plans.
6. **Severity by production impact:** `CRITICAL`, `HIGH` (fix in week 1), `MEDIUM`, `LOW`. A performance risk is `CRITICAL` only when repository evidence shows the failure is effectively certain at the documented or evident data size or traffic, for example an unbounded load of a table the schema or docs show growing without limit. Otherwise cap suspected query, index, or lock-holding risks at `HIGH` and propose a measurement. A publicly reachable profiling endpoint is a security exposure: refer it to `preprod-security-audit`.
7. **Scale-aware:** judge against the tier (Step 0). Do not demand continuous profiling, query trackers, or cross-instance histogram pipelines from a prototype or small internal tool.
8. **No universal magic numbers:** do not present fixed latency targets, row counts, pool sizes, or CPU percentages as universal rules.
9. **Report language:** write the final audit report in the user's language.

---

## Step 0 — Preparation, Scope, and System Tier

1. Record the audited branch and commit without mutating the tree:

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD
```

   A detached checkout prints `HEAD` as the branch; record that. Outside a Git repository, record that branch and commit are unavailable. For a remote ref that is not checked out, use a read-only API:

```bash
gh api repos/{owner}/{repo}/commits/{ref} --jq '{sha: .sha, tree: .commit.tree.sha}'
glab api "projects/:id/repository/commits/SHA"   # replace SHA; {ref} above is a manual placeholder too
```

2. Detect the stack: languages, ORM or query layer, databases, caches, queues/workers, external APIs and LLM providers, and whether a web or mobile frontend exists.
3. Determine the **system tier** from repo evidence or the user, and state the assumption:
   - **Tier 1 — internal tool or prototype:** few users, small data.
   - **Tier 2 — small production:** real users, growing data, no contractual target.
   - **Tier 3 — paid SLA or critical:** contractual latency or throughput, large data, many tenants.
4. Identify the critical user journeys and audit those paths first.

---

## Pillar 1 — Measurement and Instrumentation

1. **Latency as a distribution (diagnostic side):** check whether per-request durations or histograms are recorded so percentiles can be estimated for diagnosis, plus the maximum where raw samples or an explicit max metric exist (aggregated histograms usually cannot recover it). Flag instrumentation that keeps only averages. SLO definitions and SLO dashboards belong to `reliability-audit`.
2. **Percentiles by volume:** for low-traffic systems, very high percentiles have too few samples; slow-request logs and traces are more useful. Do not flag their absence for Tier 1.
3. **Locating the slow layer:** look for tracing or timing breakdowns (database, external calls, serialization) that separate CPU work from waiting on I/O, databases, or model providers.
4. **Database observability (PostgreSQL):** look for `pg_stat_statements`, `log_min_duration_statement`, and `auto_explain` configuration in the repo; if `auto_explain` is configured, note whether `auto_explain.log_timing` is disabled when only plans are needed. Server-side settings outside the repo go to **To verify in infrastructure / operations**.
5. **Load-test assets:** note the workload model. An open model (arrival rate independent of response time) avoids coordinated omission; a closed model is legitimate when the real client population is bounded, so do not flag it as a defect by itself.

---

## Pillar 2 — Database Access

1. **N+1 queries:** find data-access calls or ORM lazy loads executed once per item inside loops, serializers, or resolvers, by reading those call sites. Check for eager loading, joins, batch fetches, or dataloaders.
2. **Missing or unsuitable indexes:** compare filters, join keys, and sort columns in queries and migrations with defined indexes, including indexes on foreign-key columns used in joins or deletes. For multi-tenant tables, check tenant columns in indexes and filters.
3. **Unbounded queries and pagination:** list endpoints or jobs that load whole tables without a limit; offset pagination on growing tables where keyset pagination scales better; page sizes without a server-side maximum; exact `COUNT(*)` totals on large tables for every page.
4. **Over-fetching:** selecting all columns or large columns (blobs, documents, embeddings) when few fields are needed.
5. **Query shape:** functions on indexed columns in filters, leading wildcards, `OR` across unrelated columns, correlated subqueries per row, unless a matching expression, trigram, or other suitable index exists.
6. **Writes and contention:** row-by-row inserts or updates in loops where batching applies; counters or hot rows updated by every request; unbounded growth of log, event, or outbox tables without retention.
7. **Transactions held open:** transactions or pooled connections kept open across external HTTP or LLM calls, which ties up connections.
8. **Other databases (conditional):** MySQL slow query log, SQLite indexes, MongoDB indexes and unbounded finds, Redis `KEYS` on hot paths.

---

## Pillar 3 — Connections, Concurrency, and Memory

1. **Connection pools:** database access goes through a pool with an explicit maximum size and lifetime settings. Flag a new connection per request or unlimited pools. If pool size and replica count are in config, compare their product with the database connection limit; when the limit or replica count is not in the repo, put the comparison under **To verify in infrastructure / operations**. Acquisition timeouts belong to `resilience-audit`.
2. **Pooler compatibility:** with a transaction-mode pooler, check for session state that breaks (`SET`, session advisory locks, `LISTEN/NOTIFY`, temporary tables). PgBouncer 1.21+ can support protocol-level prepared statements in transaction mode when configured (for example \`max_prepared_statements\`); check the pooler, mode, version, and configuration before flagging them.
3. **Blocking work on hot paths:** synchronous external calls or CPU-heavy work on event loops (Node, asyncio) or request threads.
4. **Memory growth:** unbounded in-memory caches, maps, or queues; whole files or result sets read into memory; missing streaming for large exports; goroutine, thread, or task leaks.
5. **Unbounded parallelism:** parallel work over unbounded lists without limits (memory and CPU cost; overload behavior belongs to `resilience-audit`).
6. **Profiling endpoints:** if profiling endpoints exist (for example Go `net/http/pprof`), check they are not publicly reachable.

---

## Pillar 4 — Caching and External Calls

1. **Caching:** repeated expensive reads without caching; caches without TTL, size bound, or invalidation. A cache that can serve one tenant's or user's data to another is a security issue: refer it to `preprod-security-audit`.
2. **HTTP caching:** cache headers or validators for static assets and cacheable responses; compression configured in server or proxy config.
3. **External and LLM calls:** sequential calls that could be parallel, calls repeated per item, no client reuse, repeated large fetches; for LLM features, unbounded output tokens or non-streamed responses on interactive paths. Timeouts and retries belong to `resilience-audit`.

---

## Pillar 5 — Frontend (only when a web or mobile client exists)

1. Heavy dependencies imported eagerly; missing code splitting or lazy routes.
2. Request waterfalls, duplicate fetches, missing client caching.
3. Large lists rendered without pagination or virtualization; unoptimized images.
4. Bundle-size budgets in CI, when present. Propose Web Vitals measurement rather than judging it from code.
5. GraphQL (conditional): resolver N+1 without batching, and unbounded query depth or complexity.

---

## Pillar 6 — Performance Guardrails in CI

1. Query-count assertions for N+1, or integration tests on realistically sized seed data. Query-count assertions work on small data; plan-based or index-usage checks on tiny seed data can mislead because planners often choose sequential scans on small tables.

---

## Stack Notes (conditional)

| Stack | Where to look |
|-------|---------------|
| Go | `database/sql` / `pgxpool` settings, goroutines per request, `pprof` exposure |
| Java | JPA/Hibernate lazy loading, HikariCP `maximumPoolSize`, `Pageable` |
| Python | Django `select_related` / `prefetch_related`, SQLAlchemy lazy loads, sync calls in async code |
| TypeScript/Node | Prisma `include`, TypeORM relations, blocking work on the event loop, unbounded `Promise.all` |
| Rust | `sqlx` / `deadpool` settings, blocking calls in async runtimes |

---

## Verdict Discipline

| Condition | Verdict |
|-----------|---------|
| One or more evidence-backed `CRITICAL` findings exist in the repository | `NOT READY` |
| No repo-confirmed `CRITICAL` finding, but one or more `HIGH` findings exist, or verdict-critical external verifications or measurements remain | `READY WITH CONDITIONS` |
| No repo-confirmed `CRITICAL` findings, no `HIGH` findings, and no remaining verdict-critical external verifications or measurements | `READY` |

An external item is **verdict-critical** only when the tier requires that control and neither the repo nor read-only evidence the owner supplied shows it exists. For Tier 3, unverified production latency or capacity evidence for a critical journey is normally verdict-critical; for Tier 1 it is not. Mark each external item "verdict-critical: yes/no" with a reason. Measurements block `READY` only when marked verdict-critical; the others are recommendations. An external setting is never, by itself, a repo-confirmed `CRITICAL` finding. The verdict refers to performance readiness for the stated tier.

---

## Mandatory Report Format

Write the report in the user's language. Keep these sections, in this order:

1. **Executive summary (max. 10 lines):** branch and commit, stack, assumed tier, verdict, and up to 5 top risks (do not pad).
2. **Production blockers (`CRITICAL`):** table `ID (PERF-n) | Pillar | Component (file:line) | Concrete risk | Exact remediation | Estimated effort`. Only repo-evidenced `CRITICAL` findings; if none, say so.
3. **Post-launch hardening plan (`HIGH` / `MEDIUM` / `LOW`):** grouped by pillar, same columns.
4. **To verify in infrastructure / operations:** runtime or infrastructure settings not visible in the repo. For each: what to verify, why it matters, evidence that would close it, and whether it is verdict-critical.
5. **Proposed measurements or drills:** for the owner to run (open-model load test, `EXPLAIN (ANALYZE, BUFFERS)` on production-like data, CPU/heap/wall profiles, query-count logging). For each: question answered, method, finding it would confirm or dismiss. Do not run them.
6. **Recommended CI/CD automations:** checks adapted to the stack.
7. **Pre-deploy checklist (max. 15 items):** binary yes/no checks.

---

## Commands

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD   # record branch and commit
git --no-optional-locks status --short                          # worktree state, no index refresh
rg --files --hidden --glob '!.git/**'                           # include hidden CI/config files

# Candidate hot spots (read-only; narrow to data-access, migration, and config files)
rg -n --hidden -g "!.git/**" -i 'select \*|\boffset\s+[0-9$:]|\.offset\(' -g '*.sql' -g '*.py' -g '*.java' -g '*.kt' -g '*.ts' -g '*.go' -g '*.rb' -g '*.cs' -g '*.php' -g '!**/node_modules/**' -g '!**/vendor/**'
rg -n --hidden -g "!.git/**" 'MaxOpenConns|MaxIdleConns|maximumPoolSize|pool_size|connectionLimit|max_connections' -g '!*lock*' -g '!**/node_modules/**'
```

Do not run `git fetch`, `git checkout`, installs, builds, tests, migrations, database clients, load generators, or profilers. Find N+1 patterns by reading data-access call sites inside loops, not with a generic loop search.


If `rg` is unavailable, use the available file listing and search tools and record it.

---

## Anti-Patterns

- Running tests, load tests, profilers, or database queries during the audit
- Reporting that something "is slow" without measurement
- Marking suspected query risks `CRITICAL` without evidence that failure is certain at the evident scale
- Treating runtime-only settings as repo-confirmed findings
- Applying fixed thresholds as universal rules, or demanding Tier 3 tooling from Tier 1 systems
- Omitting `file:line` citations, or writing the report in a language other than the user's
