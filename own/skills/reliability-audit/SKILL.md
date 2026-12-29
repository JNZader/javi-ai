---
name: reliability-audit
description: >
  Read-only reliability audit of any repository: user-journey SLIs and SLOs, error budgets, structured logging, metrics, tracing, alerting on symptoms and burn rates, health checks, and incident follow-up, with file:line evidence.
  Trigger: reliability audit, SLO review, observability audit, monitoring review, alerting review, or "can we tell when this service is failing its users?".
license: MIT
metadata:
  author: javi-ai
  version: "1.0"
  tags: [reliability, audit, slo, observability, alerting]
  category: analysis
allowed-tools: Read, Bash, Glob, Grep
---

# Reliability Audit

Perform a **strictly read-only** audit of how a repository defines, measures, and alerts on reliability: whether the system can tell when it is failing its users, whether telemetry can explain why, and whether alerts reach someone who can act. Write the final audit report in the user's language.

This skill lives in the `own/` layer (ADR-003). It audits static evidence only; it does not query monitoring backends or change alert rules. If the owner supplies read-only exports or screenshots of dashboards or alert settings, treat them as owner-supplied evidence.

If `preprod-security-audit` also runs, keep findings in this skill's dimension here and cite them by ID from the preprod report instead of re-rating them.

## Purpose

Decide, with verifiable evidence, whether a repository gives its operators the objectives, telemetry, and alerts needed to keep the service reliable at its scale. The deliverable is a report with a verdict (`READY`, `READY WITH CONDITIONS`, or `NOT READY`), repo-confirmed findings, monitoring and on-call controls that cannot be confirmed from source, and proposed checks for the owner to run.

---

## When to Activate

- The user asks for a reliability, SLO, observability, monitoring, or alerting audit
- The user wants to know whether failures would be detected before users report them

**Do NOT activate when:**
- The user asks to implement instrumentation, dashboards, or alerts (read-only skill)
- The scope is latency tuning, queries, or capacity (`performance-audit`)
- The scope is timeouts, retries, breakers, or overload protection (`resilience-audit`)
- The scope is backups, restores, failover, or migration safety (`recovery-availability-audit`), including backup-job failure and missing-backup alerts
- The scope is security-event logging and attack detection (`preprod-security-audit`, Pillar 2)
- The scope is a single PR or diff (`pr-review` or `adversarial-review`)

---

## Critical Rules

1. **Read-only:** do not modify code, commit, fetch, check out branches, install tools, or call monitoring, paging, or cloud APIs that change state.
2. **Record scope first:** capture branch and commit before reading further; read remote refs only with a read-only API (GET only).
3. **Exact evidence:** every repo finding cites `path/file:line`, a logging call, metric definition, alert rule file, dashboard, health endpoint, or runbook.
4. **Three evidence classes:**
   - **Code-evidenced findings** from files in the repository.
   - **External operations controls** not in the repo (hosted alert routing, on-call schedules, paging, retention, SaaS synthetic monitors) go in **To verify in infrastructure / operations**.
   - **Claims only observation can prove** (an alert fires, SLO compliance) go in **Proposed measurements or drills**. Never state an observed result.
5. **Severity by production impact:** `CRITICAL`, `HIGH` (fix in week 1), `MEDIUM`, `LOW`. `CRITICAL` needs positive repository evidence that failures on a critical journey would go unnoticed or be undiagnosable, for example error paths on that journey that swallow errors without logging, Absence of logging files alone is not positive evidence, because logging may be configured by the platform. Absence of telemetry files alone may mean an agent or SaaS configured elsewhere: list it under **To verify in infrastructure / operations**. Missing formal SLOs alone is not `CRITICAL`.
6. **Scale-aware:** judge against the tier (Step 0). A prototype does not need formal SLOs, tracing, or burn-rate alerts; it does need logs that explain failures.
7. **No universal magic numbers:** do not present fixed SLO percentages, thresholds, sampling rates, or retention periods as universal rules.
8. **Report language:** write the final audit report in the user's language.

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

2. Detect the stack: logging libraries, metrics and tracing libraries (Prometheus clients, OpenTelemetry, vendor agents), monitoring config in the repo (alert rules, dashboards as code, collectors), queues/workers, scheduled jobs, frontends, and LLM/RAG components.
3. Determine the **system tier** from repo evidence or the user, and state the assumption:
   - **Tier 1 — internal tool or prototype:** few users; failures noticed by the operator.
   - **Tier 2 — small production:** real users, informal expectations, small team.
   - **Tier 3 — paid SLA or critical:** contractual availability, many tenants, on-call rotation.
4. Identify the critical user journeys and audit from the user's point of view.

---

## Pillar 1 — SLIs, SLOs, and Error Budgets

1. **Objectives exist and are user-centered:** look for documented SLIs/SLOs (docs, SLO-as-code, alert rules encoding targets). Prefer a few SLOs on critical user journeys at the system boundary over many internal contracts. For Tier 1, a written statement of what counts as working is enough.
2. **SLI definition:** ratios of good events to valid events. "Good" should reflect user experience, not only HTTP 5xx: responses with empty, stale, or wrong data can return 200.
3. **Latency SLOs:** express them as the fraction of requests faster than a threshold, which is event-based and aggregable. The threshold may target p95 or p99 behavior, but diagnostic views should still show the tail distribution where volume allows.
4. **Event-based vs time-based:** for interactive services with uneven traffic, event-based SLIs avoid treating quiet minutes like peak minutes. For very low traffic, batch jobs, or pipelines, time slices or periodic synthetic checks fit better.
5. **Per-tenant visibility:** in multi-tenant or partitioned systems, check whether reliability can be broken down by tenant or critical segment.
6. **Error budgets:** note whether an error budget is computed and informs the balance between feature work and reliability work. Do not require budget policies for Tier 1.

---

## Pillar 2 — Telemetry (Logs, Metrics, Traces)

1. **Structured logs:** structured (for example JSON) logs with timestamp, level, request or correlation ID, route or operation, status, duration, and tenant where applicable. One wide event per request or job is a strong low-cost baseline. Security-event fields (actor, auth result) belong to `preprod-security-audit`.
2. **Consistent attribute names:** field names defined in one place rather than invented per module.
3. **Metrics:** rate, errors, and duration for services; saturation signals (pool usage, queue depth, memory) for resources. Labels must avoid unbounded cardinality (raw IDs, URLs with parameters).
4. **Tracing (conditional):** most valuable when requests cross services, queues, or external providers, including LLM pipelines. For a single monolith, correlation IDs in logs may suffice.
5. **Correlation:** logs carry trace IDs when tracing exists.
6. **Sensitive data:** flag logs or spans recording passwords, tokens, authorization headers, or unredacted personal data; refer security-sensitive leaks to `preprod-security-audit`.
7. **Dependencies:** for important third-party or LLM providers, check for per-dependency error, latency, and, where cost matters, usage or token metrics.
8. **Release context:** deployed version or commit present in telemetry, so regressions can be tied to releases.
9. **Frontend (conditional):** client-side error or crash reporting for web or mobile clients.

---

## Pillar 3 — Health Checks and Detection Coverage

1. **Liveness vs readiness:** liveness checks should not depend on external dependencies, or a dependency outage restarts healthy instances in a loop. Readiness may check hard dependencies, but if every replica fails readiness on one shared dependency, traffic has nowhere to go; note that trade-off. This skill owns health-check semantics; other skills only reference them.
2. **Workers and jobs:** background workers, scheduled jobs, and consumers emit success or heartbeat signals, with detection when no successful run happened in the expected window. Backup jobs are owned by `recovery-availability-audit`.
3. **External vantage point:** uptime or synthetic checks from outside the hosting environment, configured or documented; SaaS configuration goes to **To verify in infrastructure / operations**.
4. **Queues:** queue depth, oldest-message age, and dead-letter metrics when queues exist (detection side; queue limits and backpressure belong to `resilience-audit`).
5. **Telemetry loss:** check whether alerts or rules handle missing data (no-data conditions), so a broken collector or exporter does not silently stop detection. For Tier 3, a watchdog or heartbeat alert that proves the alerting path itself works is valuable.

---

## Pillar 4 — Alerting

1. **Symptom-based alerts:** alert on user-visible symptoms (error ratio, latency threshold violations, freshness); keep causes on dashboards for diagnosis.
2. **Burn-rate alerts:** for Tier 3, check for burn-rate alerts, ideally multi-window, catching fast outages and slow degradations. For Tier 1–2, simple actionable symptom alerts are sufficient.
3. **Actionability:** flag alerts without owner, severity, or runbook, and alerts on volatile signals such as raw maximum latency.
4. **Routing:** destinations, escalation, and on-call schedules outside the repo go to **To verify in infrastructure / operations**.
5. **Deploy markers:** deployments annotated or recorded for correlation.
6. **Rule consistency:** cross-check metric and label names in alert rules and dashboards in the repo against the instrumentation in code; rules on metrics the code never emits never fire.

---

## Pillar 5 — Incident Follow-Up and Operability

1. **Runbooks:** for likely service failures (dependency down, queue backlog, failed deploy). Database restore runbooks belong to `recovery-availability-audit`.
2. **Postmortems:** templates or records, and action items turned into tests, linters, or alerts.
3. **Operability basics:** documented configuration and how to read production logs.

---

## Stack Notes (conditional)

| Stack | Where to look |
|-------|---------------|
| Go | `log/slog`, Prometheus client, OpenTelemetry setup, health handlers |
| Java | Logback/Log4j JSON encoders, Micrometer, Actuator endpoints, MDC |
| Python | `logging` config, `structlog`, Prometheus client, OpenTelemetry, health routes |
| TypeScript/Node | `pino` / `winston`, request ID middleware, metrics endpoints |
| Rust | `tracing` subscribers, metrics exporters, health routes |

---

## Verdict Discipline

| Condition | Verdict |
|-----------|---------|
| One or more evidence-backed `CRITICAL` findings exist in the repository | `NOT READY` |
| No repo-confirmed `CRITICAL` finding, but one or more `HIGH` findings exist, or verdict-critical external verifications or observations remain | `READY WITH CONDITIONS` |
| No repo-confirmed `CRITICAL` findings, no `HIGH` findings, and no remaining verdict-critical external verifications or observations | `READY` |

An external item is **verdict-critical** only when the tier requires that control and neither the repo nor read-only evidence the owner supplied shows it exists. For Tier 2–3, unverified alert routing or on-call ownership is normally verdict-critical; for Tier 1 it is not. Mark each external item "verdict-critical: yes/no" with a reason. An external control is never, by itself, a repo-confirmed `CRITICAL` finding. The verdict refers to reliability readiness for the stated tier.

---

## Mandatory Report Format

Write the report in the user's language. Keep these sections, in this order:

1. **Executive summary (max. 10 lines):** branch and commit, stack, assumed tier, verdict, and up to 5 top risks (do not pad).
2. **Production blockers (`CRITICAL`):** table `ID (REL-n) | Pillar | Component (file:line) | Concrete risk | Exact remediation | Estimated effort`. Only repo-evidenced `CRITICAL` findings; if none, say so.
3. **Post-launch hardening plan (`HIGH` / `MEDIUM` / `LOW`):** grouped by pillar, same columns.
4. **To verify in infrastructure / operations:** alert routing, on-call, paging, retention, external monitors, dashboard state. For each: control, why it matters, evidence that would close it, and whether it is verdict-critical.
5. **Proposed measurements or drills:** for the owner to run (confirm an alert fires in a non-production environment, review real latency distributions, inspect production log fields, check SLO compliance over a window). For each: question answered, method, finding it would confirm or dismiss. Do not run them.
6. **Recommended CI/CD automations:** SLO-as-code, alert rule linting, telemetry checks, adapted to the stack.
7. **Pre-deploy checklist (max. 15 items):** binary yes/no checks.

---

## Commands

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD   # record branch and commit
git --no-optional-locks status --short                          # worktree state, no index refresh
rg --files --hidden --glob '!.git/**'                           # include hidden CI/config files

# Telemetry and alert definitions (read-only; restrict to docs and config)
rg -n --hidden -g "!.git/**" -i '\bslog\b|structlog|\bpino\b|winston|logback|micrometer|prometheus|opentelemetry' -g '*.{go,java,py,ts,js,rs,yml,yaml,toml,json}' -g '!*lock*' -g '!**/node_modules/**' -g '!**/vendor/**'
rg -n --hidden -g "!.git/**" -i 'healthz|readyz|/health|/ready|liveness|readiness|actuator' -g '!*lock*' -g '!**/node_modules/**' -g '!**/vendor/**'
rg -n --hidden -g "!.git/**" -i '\bslos?\b|\bslis?\b|error budget|burn.?rate|alert(s|ing|manager)?\b' -g '*.{md,yml,yaml,json,tf}'
```

Do not run `git fetch`, `git checkout`, installs, builds, services, or anything that sends alerts, changes monitoring configuration, or queries production systems.


If `rg` is unavailable, use the available file listing and search tools and record it.

---

## Anti-Patterns

- Changing monitoring, alerting, or paging configuration during the audit
- Requiring formal SLOs, tracing, or burn-rate alerts from Tier 1–2 systems
- Treating monitoring configured outside the repo as a repo-confirmed gap
- Claiming an alert works or an SLO is met without observation
- Ignoring silent failures that return successful status codes, or liveness probes tied to dependencies
- Omitting `file:line` citations, or writing the report in a language other than the user's
