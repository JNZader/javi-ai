---
name: resilience-audit
description: >
  Read-only resilience audit of any repository: timeouts, retries with backoff and jitter, retry budgets, circuit breakers, bulkheads, concurrency limits, load shedding, queue backpressure, idempotency of retried operations, and graceful degradation, with file:line evidence.
  Trigger: resilience audit, fault tolerance review, retry review, timeout review, circuit breaker pattern in application code, overload protection, or "what happens when a dependency fails or traffic spikes?".
license: MIT
metadata:
  author: javi-ai
  version: "1.0"
  tags: [resilience, audit, retries, timeouts, overload, fault-tolerance]
  category: analysis
allowed-tools: Read, Bash, Glob, Grep
---

# Resilience Audit

Perform a **strictly read-only** audit of how a repository behaves when dependencies fail or slow down, or traffic exceeds capacity, and whether failures stay contained instead of spreading or amplifying. Write the final audit report in the user's language.

This skill lives in the `own/` layer (ADR-003). It audits static evidence only; it does not inject faults, run chaos experiments, or generate load.

The existing `circuit-breaker` skill is a runtime protocol for stopping runaway coding sub-agents. It is unrelated to the circuit breaker stability pattern reviewed here. `preprod-security-audit` (Pillar 4) screens outbound timeouts and bulkheads briefly; this skill is the deeper audit.

If `preprod-security-audit` also runs, keep findings in this skill's dimension here and cite them by ID from the preprod report instead of re-rating them.

## Purpose

Decide, with verifiable evidence, whether a repository contains failures at integration points and protects itself from overload. The deliverable is a report with a verdict (`READY`, `READY WITH CONDITIONS`, or `NOT READY`), repo-confirmed findings, infrastructure controls that cannot be confirmed from source, and proposed fault or load experiments for the owner to run.

---

## When to Activate

- The user asks for a resilience, fault-tolerance, retry, timeout, circuit breaker, or overload-protection audit
- The user wants to know what happens when an external API, database, queue, or model provider fails or slows down, or when traffic spikes

**Do NOT activate when:**
- The user asks to implement resilience patterns or commit changes (read-only skill)
- The user asks to run chaos experiments, fault injection, or load tests (propose them instead)
- The scope is query efficiency, pool sizing for throughput, or latency (`performance-audit`)
- The scope is SLOs, telemetry, or alerting (`reliability-audit`)
- The scope is backups, failover topology, or disaster recovery (`recovery-availability-audit`)
- The scope is runaway coding agents (`circuit-breaker`)

---

## Critical Rules

1. **Read-only:** do not modify code, commit, fetch, check out branches, install tools, start services, or send traffic to any system.
2. **Record scope first:** capture branch and commit before reading further; read remote refs only with a read-only API (GET only).
3. **Exact evidence:** every repo finding cites `path/file:line`, a client construction, retry configuration, middleware, queue setting, or manifest entry.
4. **Three evidence classes:**
   - **Code-evidenced findings** from files in the repository.
   - **Infrastructure controls** not in the repo (gateway rate limits, service mesh retries, provider quotas) go in **To verify in infrastructure / operations**.
   - **Claims only experiments can prove** (behavior under dependency failure, overload, or retry storms) go in **Proposed measurements or drills**. Never state an observed result.
5. **Library defaults matter:** many HTTP clients, SDKs, and drivers have no timeout, or retry automatically. Check the construction and the documented defaults for the version in the manifest.
6. **Severity by production impact:** `CRITICAL`, `HIGH` (fix in week 1), `MEDIUM`, `LOW`. A missing timeout or unbounded retry is `CRITICAL` only on an integration in a critical user journey, where repository evidence shows the failure can exhaust shared resources (threads, connections, workers) or duplicate harmful effects, and no bulkhead or fallback limits it. The same gap on an optional integration is at most `HIGH`. Inbound load balancer or gateway timeouts do not bound outbound calls.
7. **Scale-aware:** judge against the tier (Step 0) and the cost of an outage. Do not demand adaptive concurrency, shuffle sharding, or hedging from a small internal tool.
8. **No universal magic numbers:** do not present fixed timeouts, retry counts, or backoff caps as universal rules. Judge whether values exist, are bounded, and fit interactive vs background work.
9. **Report language:** write the final audit report in the user's language.

---

## Step 0 — Preparation, Scope, and System Tier

1. Record the audited branch and commit without mutating the tree:

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD
```

   A detached checkout prints `HEAD`; outside Git, record metadata as unavailable. For a remote ref not checked out:

```bash
gh api repos/{owner}/{repo}/commits/{ref} --jq '{sha: .sha, tree: .commit.tree.sha}'
glab api "projects/:id/repository/commits/SHA"   # replace SHA; {ref} above is a manual placeholder too
```

2. Inventory **integration points**: outbound HTTP/gRPC clients, databases and caches, queues and workers, object storage, email/SMS, payment or mapping providers, LLM and embedding providers, and inbound and outbound webhooks.
3. Determine the **system tier** from repo evidence or the user, and state the assumption:
   - **Tier 1 — internal tool or prototype:** occasional outages tolerated.
   - **Tier 2 — small production:** real users, several external dependencies.
   - **Tier 3 — paid SLA or critical:** contractual availability, many tenants, traffic spikes.
4. Classify workloads as **interactive** (a user waits) or **background** (jobs, consumers, scheduled tasks).

---

## Pillar 1 — Timeouts and Deadlines

1. **Every integration point has a bounded wait:** each outbound call needs an effective bound appropriate to the client and protocol, such as an overall request timeout or deadline, or phase timeouts (connect, read/idle) where supported. Do not flag a client that has one effective bound but not every phase timeout. Flag clients built with defaults that mean no timeout (for example Go `&http.Client{}`, or `http.Get`/`http.DefaultClient` when the global client is not configured elsewhere; trace injected or global client setup before flagging). A default bound far above the interactive budget, such as Node `fetch` defaults of several minutes, does not count as an effective bound.
2. **Database waits:** pool acquisition timeout, and statement and lock timeouts where set in code or config (connection options, session settings, ORM options). Server or role defaults outside the repo go to **To verify in infrastructure / operations**. Unbounded waits let one slow dependency exhaust handlers.
3. **Server-side timeouts:** inbound read, write, header, and idle timeouts.
4. **Deadline budget:** per-call timeouts and retries fit inside the overall request deadline, with cancellation propagated (contexts, abort signals, gRPC deadlines).
5. **Streaming and long calls:** LLM streaming, transfers, and long polling need idle timeouts rather than short total timeouts.

---

## Pillar 2 — Retries

1. **Retry only transient failures:** timeouts, connection errors, 429, and transient server errors such as 502, 503, and 504. Do not retry validation, authorization, or deterministic application errors.
2. **Retry only safe operations:** retrying non-idempotent writes can duplicate effects. Check for idempotency keys or retries limited to idempotent operations. Idempotency split: this skill owns whether duplicates can arrive (retries, redelivery, webhook repeats) and whether the call site or handler is guarded; `correctness-audit` owns whether stored data stays correct if a duplicate lands.
3. **Retry layers:** map every layer that retries (SDK, service, gateway, job runner) and check that combined attempts cannot multiply load.
4. **Bounded attempts, backoff, jitter, cap:** maximum attempts or total retry time, exponential backoff, jitter, and a cap.
5. **Server signals:** honor `Retry-After` on 429/503.
6. **Retry budget:** for dependencies that can be overloaded, check for a retry budget or token bucket limiting retries relative to requests.
7. **Client-side throttling:** outbound rate limiting toward providers with quotas.
8. **Interactive vs background:** background workers may use longer caps; interactive requests need short caps or fast failure with fallback.

---

## Pillar 3 — Circuit Breakers, Bulkheads, and Fallbacks

1. **Breakers per dependency:** scoped per dependency and operation, not one global breaker that turns a partial failure into a total one; state changes observable.
2. **Fallbacks:** cached or default response, reduced feature, queued work, or clear error. Flag fallbacks that silently return wrong or empty data as success.
3. **Bulkheads:** separate pools, executors, or concurrency limits per dependency or workload type.
4. **Concurrency limits:** prefer bounded concurrency over binary breakers for partial failures, because it degrades gradually.

---

## Pillar 4 — Overload Protection and Queues

1. **Server-side limits:** concurrency limits, rate limits, or admission control on expensive endpoints. Abuse-prevention aspects of rate limiting belong to `preprod-security-audit`.
2. **Load shedding:** reject excess work cheaply and early (for example 503 with `Retry-After`) instead of queueing without bound.
3. **Bounded queues:** in-memory queues, channels, and worker queues with limits and a full policy (overload side; memory growth belongs to `performance-audit`).
4. **Message queues:** consumer concurrency, prefetch, retry limits, dead-letter queues, and poison-message handling. Check job maximum runtime against visibility, acknowledgement, or poll-interval timeouts (for example Kafka `max.poll.interval.ms`), which otherwise cause redelivery.
5. **Backpressure:** producers slow down or reject when downstream queues grow past a threshold.
6. **Tenant isolation (conditional):** per-tenant quotas or concurrency limits. Shuffle sharding is a large-scale option, not a requirement for small systems.
7. **Inbound webhooks:** check whether repeated deliveries are guarded at the handler, and whether slow processing moves off the request path.

---

## Pillar 5 — Graceful Degradation and Lifecycle

1. **Non-critical features** fail independently without breaking the core journey.
2. **Startup and shutdown:** graceful shutdown on termination signals stops reporting ready or deregisters from routing, then drains in-flight requests and stops consumers, within the platform's termination grace period; startup does not crash-loop on an optional dependency.
3. **Recovery after outage:** reconnects use backoff; clients do not stampede; pools detect dead connections after a database failover. This skill owns client behavior during failover; `recovery-availability-audit` owns failover topology.
4. **Cache stampedes:** popular cache entries expiring together trigger request coalescing, jittered TTLs, or locking.
5. **Scheduled jobs:** overlapping runs prevented, missed runs do not pile up.

---

## Stack Notes (conditional)

| Stack | Where to look |
|-------|---------------|
| Go | `http.Client{Timeout}`, `context.WithTimeout`, `errgroup` limits, `http.Server` timeouts |
| Java | HTTP client timeouts, Resilience4j, HikariCP `connectionTimeout`, Kafka retry/DLT settings |
| Python | `requests` / `httpx` timeouts, `tenacity`, Celery retry and backoff settings, asyncio semaphores |
| TypeScript/Node | `fetch` with `AbortSignal.timeout`, axios `timeout`, BullMQ attempts and backoff |
| Rust | `reqwest` timeouts, `tower` layers, bounded channels |

---

## Verdict Discipline

| Condition | Verdict |
|-----------|---------|
| One or more evidence-backed `CRITICAL` findings exist in the repository | `NOT READY` |
| No repo-confirmed `CRITICAL` finding, but one or more `HIGH` findings exist, or verdict-critical external verifications or experiments remain | `READY WITH CONDITIONS` |
| No repo-confirmed `CRITICAL` findings, no `HIGH` findings, and no remaining verdict-critical external verifications or experiments | `READY` |

An external item is **verdict-critical** only when the tier requires that control and neither the repo nor read-only evidence the owner supplied shows it exists. For Tier 3, unverified gateway or provider limits on a critical dependency are normally verdict-critical; for Tier 1 they are not. Mark each external item "verdict-critical: yes/no" with a reason. An infrastructure control is never, by itself, a repo-confirmed `CRITICAL` finding. The verdict refers to resilience readiness for the stated tier.

---

## Mandatory Report Format

Write the report in the user's language. Keep these sections, in this order:

1. **Executive summary (max. 10 lines):** branch and commit, stack, assumed tier, verdict, and up to 5 top risks (do not pad).
2. **Production blockers (`CRITICAL`):** table `ID (RES-n) | Pillar | Component (file:line) | Concrete risk | Exact remediation | Estimated effort`. Only repo-evidenced `CRITICAL` findings; if none, say so.
3. **Post-launch hardening plan (`HIGH` / `MEDIUM` / `LOW`):** grouped by pillar, same columns.
4. **To verify in infrastructure / operations:** gateway limits, mesh retries, provider quotas. For each: control, why it matters, evidence that would close it, and whether it is verdict-critical.
5. **Proposed measurements or drills:** for the owner to run in a non-production environment (stop or slow a dependency, saturate then reduce load to check for metastable retry storms, fill a queue). For each: question answered, method, finding it would confirm or dismiss. Do not run them.
6. **Recommended CI/CD automations:** tests for timeout and retry behavior, lint rules for clients without timeouts.
7. **Pre-deploy checklist (max. 15 items):** binary yes/no checks.

Optionally include an **integration point inventory** (`Dependency | Client (file:line) | Timeout | Retries / backoff | Breaker / bulkhead | Fallback`) after the executive summary.

---

## Commands

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD   # record branch and commit
git --no-optional-locks status --short                          # worktree state, no index refresh
rg --files --hidden --glob '!.git/**'                           # include hidden config

# Integration points and resilience settings (read-only; exclude vendored and lock files)
rg -n --hidden -g "!.git/**" 'http\.Client|http\.Get|requests\.(get|post)|httpx\.|fetch\(|axios|RestTemplate|WebClient' -g '!*lock*' -g '!**/vendor/**' -g '!**/node_modules/**' -g '!**/dist/**' -g '!*.min.js'
rg -n --hidden -g "!.git/**" -i 'timeout|deadline|retr(y|ies)|backoff|circuit|breaker|bulkhead|semaphore|rate.?limit|dead.?letter' -g '!*lock*' -g '!**/vendor/**' -g '!**/node_modules/**'
```

Do not run `git fetch`, `git checkout`, installs, builds, services, fault injection, chaos tools, or load generators, and do not call external dependencies.


If `rg` is unavailable, use the available file listing and search tools and record it.

---

## Anti-Patterns

- Running fault injection, chaos experiments, or load tests during the audit
- Assuming a client has a timeout without checking construction and documented defaults
- Recommending retries without checking idempotency, limits, jitter, and retry layers
- Recommending a global circuit breaker, or long backoff caps for interactive requests
- Marking a missing timeout on an optional integration as `CRITICAL`
- Demanding large-scale overload techniques from Tier 1 systems
- Confusing this audit with the `circuit-breaker` skill for runaway coding agents
- Omitting `file:line` citations, or writing the report in a language other than the user's
