---
name: preprod-security-audit
description: >
  Read-only pre-production audit of security, detection, auditability, and business continuity for any repository, with file:line evidence.
  Trigger: preprod security audit, pre-production readiness review, go-live security checklist, or "is this repo ready for production?".
license: MIT
metadata:
  author: javi-ai
  version: "1.3"
  tags: [security, audit, preprod, resilience, compliance]
  category: analysis
allowed-tools: Read, Bash, Glob, Grep
---

# Pre-Production Security and Resilience Audit

Perform a **strictly read-only** audit of any software repository before production. Cover four pillars: **Prevention**, **Detection and Response**, **Crisis Management and Auditability**, and **Business Continuity**. Write the skill instructions in English; write the final audit report in the user's language.

This skill lives in the `own/` layer (ADR-003). It does not replace the optional `security-audit` vulnerability-hunting harness.

## Purpose

Decide, with verifiable evidence, whether a repository is ready for production. The deliverable is a report with a verdict (`READY`, `READY WITH CONDITIONS`, or `NOT READY`), repo-confirmed blockers, a post-launch hardening plan, and a separate list of infrastructure or operations controls that cannot be confirmed from source.

---

## When to Activate

- The user asks for a pre-production, go-live, or production-readiness security review
- The user asks whether a repository is ready for production users or customers
- A pre-deploy checklist is needed before enabling real traffic

**Do NOT activate when:**
- The user asks to implement fixes, patches, or commits (this skill is read-only)
- The user asks for an offensive pentest, exploits, or payloads
- The scope is a single PR or diff (`pr-review` or `adversarial-review`)
- The user asks to hunt vulnerabilities with the multi-phase `security-audit` harness

---

## Critical Rules

1. **Read-only:** do not modify code, create commits, fetch, check out branches, or otherwise mutate the working tree.
2. **Record scope first:** capture the current branch and commit SHA before reading further. If a remote ref must be inspected, use a read-only API (`gh api` / `glab api`).
3. **Exact evidence:** every repo finding cites `path/file:line`, an endpoint, table, Dockerfile, CI workflow, or dependency.
4. **Two evidence classes:**
   - **Code-evidenced findings** come from files in the repository.
   - **Infrastructure / operations controls** that are not visible in the repo (backups, WAF, cloud alerts, secret rotation, runbooks) go in **To verify in infrastructure / operations**. Do not mark them as repo-confirmed gaps.
5. **No offensive material:** describe the technical risk and the concrete remediation. Do not generate exploits or payloads.
6. **Severity by production impact:** `CRITICAL` (blocks production), `HIGH` (fix in week 1), `MEDIUM`, and `LOW`.
7. **Report language:** write the final audit report in the user's language.

---

## Step 0 — Preparation and Scope

1. Record the audited branch and commit without mutating the tree:

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD
```

   If the user named a remote branch or commit that is not the current checkout, read it with a read-only API, for example:

```bash
gh api repos/{owner}/{repo}/commits/{ref} --jq '{sha: .sha, tree: .commit.tree.sha}'
glab api projects/{id}/repository/commits/{sha}
```

2. Detect the real stack from repository structure: languages, backend/frontend/mobile frameworks, databases, file storage, queues/workers, serverless functions, LLM/RAG pipelines, gateways, containers/IaC, and CI/CD. Treat IoT, edge, and mobile as conditional checks that apply only when those components are present.

---

## Pillar 1 — Prevention (Exposure, Identity, and Supply Chain)

1. **Exposed surface and network:**
   - Inventory HTTP/GraphQL/WebSocket/gRPC routes, reverse proxies, ports exposed in Docker Compose/Kubernetes/IaC, and internal services.
   - Review CORS, security headers (CSP, HSTS, X-Frame-Options, X-Content-Type-Options), TLS/mTLS, payload size limits, and rate limiting (especially login, registration, password recovery, and expensive endpoints).
   - If the system uploads or serves files: check MIME/magic-byte validation, size limits, filename sanitization, path-traversal prevention, IDOR-safe downloads, and per-user/tenant isolation.
2. **Identity, authorization, and isolation:**
   - Audit the auth flow (JWT/sessions, expiry, refresh, revocation, rotation, client-side storage, CSRF/XSS protections).
   - If the system is multi-tenant or role-based: verify in handlers, services, and queries that `tenant_id` / `user_id` always comes from the authenticated context (never from client parameters), and review RBAC/ABAC/RLS against IDOR and privilege escalation.
   - Audit **non-human identities**: service accounts, API keys, device/worker credentials, third-party tokens, and secrets in `.env`, Dockerfiles, frontend builds, or CI pipelines.
   - Verify least privilege for database users, containers (avoid `root`), file permissions, and CI/CD tokens.
   - Verify least privilege for each third-party integration, webhook, and service token: scoped permissions, with no wildcard or admin scopes where read or a narrow write is enough.
3. **Dependencies, third parties, and patch automation:**
   - Review dependency manifests that exist (`go.mod`, `Cargo.toml`, `package.json`, `pyproject.toml`/`requirements.txt`, `pom.xml`/`build.gradle`, Docker base images): outdated versions, missing pins, and known CVEs. Run local scanners only when they are already installed and safe to run read-only (see Commands).
   - Review CI/CD: which security checks exist or are missing (secret scanning, SAST, SCA, image/Dockerfile scanning) and whether base images are pinned. Distinguish **blocking** security/quality checks (required to merge) from **advisory/informational** checks (non-blocking).
   - Inventory third-party integrations and the impact if a credential leaks or the provider fails. For each integration, webhook, and service token, confirm the granted scopes match the operations it actually performs.
4. **Conditional surfaces (only when detected):**
   - **Queues / workers:** authentication of producers and consumers, retry/poison-message handling, and tenant isolation on job payloads.
   - **Serverless functions:** public triggers, IAM least privilege, secret injection, timeout/concurrency limits, and cold-start exposure of debug endpoints.
   - **Mobile:** certificate pinning, local secret storage, and deep-link / exported-component exposure.
   - **IoT / edge:** device identity, credential provisioning, and isolation of a compromised node from the rest of the fleet.
   - **LLM / RAG pipelines:** per-user/per-tenant retrieval filtering, PII redaction before external model APIs, indirect prompt injection via retrieved or uploaded content, and tool-call guardrails (allowlists, argument validation, no implicit privilege escalation).

---

## Pillar 2 — Detection, Response, and Containment (Assume Compromise)

1. **Security logs:**
   - Verify structured (JSON) logs with `timestamp`, actor/identity, tenant (if applicable), IP, action, and result for critical events (failed logins, permission/role changes, bulk exports or downloads, sensitive configuration changes, auth errors in services).
   - Confirm logs **do not leak secrets** (passwords, tokens, `Authorization` headers, sensitive data). For LLM/RAG systems, also check that prompts, retrieved documents, and tool arguments are not logged with secrets or unredacted PII.
2. **Alerts and containment levers:**
   - Record which anomaly alerts are defined in the repository (401/403 spikes, admin creation, sustained 5xx, unusual traffic). Cloud-side alert wiring that is not in the repo belongs in **To verify in infrastructure / operations**.
   - Check whether rapid containment levers are implemented in code or config (or note their absence as a repo finding when the control would live in the repository): immediate session/token revocation, user/tenant/API-key lockout, isolation of a compromised worker or node without affecting the rest, and secret rotation without prolonged downtime.
3. **CI gates and integration privilege:**
   - Distinguish **blocking** CI security/quality checks (required to merge) from **advisory/informational** checks (non-blocking). A failing advisory check that is not required to merge is not a blocking gate.
   - Verify least privilege for each third-party integration, webhook, and service token used in detection or response: scoped permissions, with no wildcard or admin scopes where read or a narrow write is enough.

---

## Pillar 3 — Crisis Management, Auditability, and Compliance

1. **Audit trail:** verify whether sensitive business operations (deletes, permission changes, critical parameter changes, exports) leave an immutable record of who, when, and what changed.
2. **Privacy and retention:** identify personal or confidential data, encryption in transit and at rest as expressed in code/config, and retention/deletion policies present in the repository.
3. **Operational playbooks:** note missing minimum documentation before production (credential leak, account/node compromise, database outage, user/customer notification). If playbooks would live outside the repo, list them under **To verify in infrastructure / operations**.

---

## Pillar 4 — Business Continuity and Operational Resilience

1. **Backups and restore:** review backup scripts, cronjobs, or configuration for databases and files that exist in the repository. Check encryption, off-host/off-disk storage, retention, and whether a restore procedure is documented in-repo. Cloud backup configuration, restore-drill records, key custody, and missing-backup alerts that are not in the repo belong in **To verify in infrastructure / operations**.
   - Require **immutable or isolated backups** and the **3-2-1 rule**: at least one copy off-host **and** isolated or immutable against ransomware, not merely off-host.
   - Check **backup encryption key custody**: where the decryption key (`age`, KMS, GPG, or equivalent) is stored, and whether older backups remain decryptable after key rotation.
   - Look for **timed restore drill evidence**, not only a documented procedure: restore from an external backup into an isolated environment, run application smoke tests, and measure real RTO until those tests pass plus real RPO.
   - Check **missing-backup alerting**: alert when no recent successful backup completed, not only when a backup job exits non-zero (this catches a silently dead cron or scheduler).
2. **RTO and RPO:** estimate the RTO/RPO the current architecture can support from repo evidence, and flag bottlenecks (manual migrations, unversioned infra, missing healthchecks or restart policies).
   - Note that a daily `pg_dump` leaves up to a 24h RPO window. Flag whether **PITR / continuous WAL archiving** is required to meet the target RPO.
   - Check **zero-downtime database migrations**: `lock_timeout`, migration linters such as `squawk` in CI, `NOT VALID` + `VALIDATE CONSTRAINT`, `CREATE INDEX CONCURRENTLY`, and expand-and-contract for destructive schema changes.
3. **Resilience and graceful degradation:** review what happens on connectivity loss (clients, workers: buffering, backoff, integrity on reconnect) or failure of secondary services (ML, storage, external APIs, model providers) relative to the system's critical path. Apply IoT/edge reconnect checks only when those components exist.
   - Check **outbound stability guards**: timeouts on external HTTP/DB/LLM calls, bulkheads or concurrency limits, and bounded query/response result sizes.

---

## Verdict Discipline

| Condition | Verdict |
|-----------|---------|
| One or more evidence-backed `CRITICAL` findings exist in the repository | `NOT READY` |
| No repo-confirmed `CRITICAL` finding, but one or more `HIGH` findings exist, or critical infrastructure/operations verifications remain | `READY WITH CONDITIONS` |
| No repo-confirmed `CRITICAL` findings, no `HIGH` findings, and no remaining critical infrastructure/operations verifications | `READY` |

A missing infra control is never, by itself, a repo-confirmed `CRITICAL` finding.

---

## Mandatory Report Format

Write the report in the user's language. Keep these sections, in this order:

1. **Executive summary (max. 10 lines):** audited branch and commit, verdict (`READY`, `READY WITH CONDITIONS`, or `NOT READY`), and up to 5 top risks (do not pad if fewer).
2. **Production blockers (`CRITICAL`):** table with  
   `ID | Pillar | Component (file:line) | Concrete risk | Exact remediation | Estimated effort`  
   Include only repo-evidenced `CRITICAL` findings. If none, state that explicitly.
3. **Post-launch hardening plan (`HIGH` / `MEDIUM` / `LOW`):** group by the 4 pillars. Use the same columns as the `CRITICAL` table for every item.
4. **To verify in infrastructure / operations:** list controls that cannot be confirmed from the repository (backups, WAF, cloud alerts, secret rotation, runbooks, and similar). For each item: control, why it matters, and the evidence that would close it. These items do not become repo `CRITICAL` findings.
5. **Recommended CI/CD automations:** concrete checks (secret scanning, SAST, SCA, Docker/IaC scan) adapted to the detected stack.
6. **Pre-deploy checklist (max. 15 items):** binary yes/no checks to complete before enabling users or customers in production.

---

## Commands

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD   # record audited branch and commit
git status --short                                              # inspect worktree state (read-only)
git remote -v                                                   # identify remotes without fetching

# Discover stack and hidden CI/config files
ls -la
rg --files --hidden --glob '!.git/**'

# Optional local scanners: run only if already installed and read-only

# Offline-safe when the binary is already present (no vulnerability-database download)
gitleaks detect --redact --source .

# Network-requiring unless local vulnerability databases are already cached
npm audit --omit=dev
trivy fs .
govulncheck ./...
cargo audit
```

Do not run `git fetch`, `git checkout`, or any other command that mutates the working tree. Do not install scanners. `gitleaks detect --redact --source .` is the local offline-safe scanner in this list. `npm audit --omit=dev`, `trivy fs .` without `--skip-db-update`, `govulncheck`, and `cargo audit` need network access unless their local vulnerability databases are already cached. Do not run other network or installing scanners (`semgrep --config auto`, `pip-audit`) unless offline/environment constraints have been confirmed. Always pass `--redact` to `gitleaks`, and include git history (`gitleaks detect --redact --source .`). Never run `gitleaks` with `--no-git` unless `--redact` is also set. If a tool is missing, continue with manual review of manifests and CI, and record the missing tool.

---

## Anti-Patterns

- Mutating the working tree (`git fetch`, `git checkout`, installs, commits) during the audit
- Reporting a control as covered without repository evidence
- Treating an infra/ops unknown as a repo-confirmed `CRITICAL` finding
- Omitting `file:line` or another concrete citation
- Including exploits, payloads, or offensive steps
- Emitting `READY` when a repo-evidenced `CRITICAL` finding exists
- Padding the executive summary to 5 risks when fewer exist
- Writing the report in a language other than the user's
