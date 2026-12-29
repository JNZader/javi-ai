---
name: recovery-availability-audit
description: >
  Read-only audit of recoverability and availability for any repository: backup design against RPO/RTO, off-host and immutable copies, encryption key custody, restore procedures and drill evidence, high availability proportional to scale, and zero-downtime migrations and rollback-compatible schema changes, with file:line evidence.
  Trigger: recovery audit, backup review, disaster recovery review, restore readiness, availability audit, high availability review, zero-downtime migration review, or "could we recover this system and keep it up?".
license: MIT
metadata:
  author: javi-ai
  version: "1.0"
  tags: [recovery, availability, audit, backups, disaster-recovery, migrations]
  category: analysis
allowed-tools: Read, Bash, Glob, Grep
---

# Recovery and Availability Audit

Perform a **strictly read-only** audit of whether a repository's system can be recovered after data loss or infrastructure failure, and stays available through failures and schema changes, proportional to its scale. Write the final audit report in the user's language.

This skill lives in the `own/` layer (ADR-003). It audits static evidence only; it does not run backups, restores, failovers, migrations, or deploys.

`preprod-security-audit` (Pillar 4) screens backups, RTO/RPO, and migration safety in a go-live security review. This skill is the deeper audit of those topics.

If `preprod-security-audit` also runs, keep findings in this skill's dimension here and cite them by ID from the preprod report instead of re-rating them.

## Purpose

Decide, with evidence, whether data and service can be restored within the needed recovery objectives, and whether downtime from infrastructure or schema changes is controlled. The deliverable is a report with a verdict (`READY`, `READY WITH CONDITIONS`, or `NOT READY`), repo-confirmed findings, external controls that cannot be confirmed from source, and proposed drills for the owner.

---

## When to Activate

- The user asks for a backup, restore, disaster recovery, recoverability, or availability audit
- The user asks whether schema migrations can run without downtime or block production traffic

**Do NOT activate when:**
- The user asks to run a backup, restore, failover, migration, or deploy (propose a drill instead)
- The user asks to implement fixes or commit changes (read-only skill)
- The scope is client timeouts, retries, or reconnect behavior, including during database failover (`resilience-audit`)
- The scope is deployment strategy, release rollback procedure, or pipeline gating (`cicd-audit`)
- The scope is a go-live security review (`preprod-security-audit`)

---

## Critical Rules

1. **Read-only:** do not modify code, commit, fetch, check out branches, install tools, run backup or restore scripts, apply migrations, or connect to databases or storage.
2. **Record scope first:** capture branch and commit first; read remote refs only via read-only GET API calls.
3. **Exact evidence:** every repo finding cites `path/file:line`, a backup script, scheduler entry, IaC resource, migration, manifest, or runbook.
4. **Three evidence classes:**
   - **Code-evidenced findings** from files in the repository.
   - **External controls** not in the repo (managed backup settings, object lock, key custody, replica topology, drill records) go in **To verify in infrastructure / operations**.
   - **Claims only a drill can prove** (real RTO and RPO, restore or failover success) go in **Proposed measurements or drills**.
5. **A backup is not proven until restored.** A script or schedule shows intent only.
6. **Missing backup evidence:** when the repository shows a **self-managed** stateful store (Compose volume, database container, self-hosted IaC) with no backup path in scripts, schedulers, IaC, or docs, report it as a repo finding of at most `HIGH`, because host-level snapshots, backup agents, or host cron are invisible to the repo. Always add the question of backups outside the repo to **To verify in infrastructure / operations**.
7. **Scale-aware:** judge high availability against the tier and data value (Step 0). Do not flag missing standbys, automatic failover, multi-AZ, or multi-region when backups meet the recovery objectives. Replication is not a backup: it copies deletions and corruption.
8. **No universal magic numbers:** do not present fixed RPO, RTO, retention, or drill frequencies as universal rules.
9. **Severity by production impact:** `CRITICAL`, `HIGH` (fix in week 1), `MEDIUM`, `LOW`. `CRITICAL` needs affirmative repository evidence: docs, IaC, or config showing that irreplaceable data has no backup at all (for example backups explicitly disabled or zero retention), or a lock-heavy migration on a table the repo shows as large or hot, where the repository also shows that no lock timeout is set in the migration or its session. Otherwise cap missing-backup and migration risks at `HIGH`.
10. **Report language:** write the final audit report in the user's language.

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

2. Detect the stack: databases and extensions, storage, queues, containers/orchestration, IaC, managed services, migration tool.
3. Inventory **stateful components**: databases, volumes, buckets, uploaded documents, and other state whose loss matters, such as queue or cache persistence when it is a source of truth, IaC state, and configuration.
4. Determine the **system tier** and how hard the data is to recreate, from repo evidence or the user, and state the assumption:
   - **Tier 1 — internal tool or prototype**
   - **Tier 2 — small production**
   - **Tier 3 — paid SLA or critical**
   An internal tool holding irreplaceable data deserves Tier 2–3 backup expectations.

---

## Pillar 1 — Recovery Objectives and Scenarios

1. **Documented objectives:** written RPO, RTO, and retention per stateful component, and scenarios: host or disk loss, accidental deletion, bad migration or batch, ransomware, lost encryption keys, provider loss.
2. **Design derived from objectives:** periodic logical dumps imply an RPO up to the interval between dumps; point-in-time recovery needs continuous log archiving (PostgreSQL WAL archiving or equivalent). If no objectives are written, state what the design supports.

---

## Pillar 2 — Backup Coverage, Copies, and Protection

1. **Coverage:** every stateful component has a backup path (Critical Rule 6). PostgreSQL logical dumps exclude roles and tablespaces; check for a globals export.
2. **Copies and locations:** 3-2-1 means at least three copies, on two types of media or storage, with one off-site. Another volume on the same host is neither off-host nor off-site. Tier 1 may accept fewer copies if stated.
3. **Immutability or isolation:** for Tier 2–3 or valuable data, at least one copy protected against deletion by compromised credentials or ransomware (object lock, immutable snapshots, separate account, offline copy; versioning only if deleting versions is denied or MFA delete is enabled).
4. **Encryption and key custody:** keys survive loss of the server, and older backups stay decryptable after key rotation.
5. **Retention:** consistent with objectives; pruning cannot delete the last good copy; note backups that retain data subject to deletion requests.
6. **Consistency:** extension-specific restore steps and consistent backups across stores.
7. **Monitoring:** alerts when a backup job fails **and** when no successful backup completed within the expected window. This skill owns backup-job alerts.
8. **Managed databases:** automated backups and point-in-time recovery usually live in the provider; list them under **To verify in infrastructure / operations**, and check for periodic exports outside the provider.

---

## Pillar 3 — Restore Procedures and Drill Evidence

1. **Documented restore procedure:** restore from the off-host copy into an isolated environment, including decryption and extension steps, and rebuilding infrastructure, DNS, and certificates from versioned files if the host is lost.
2. **Runbook accuracy:** script names, paths, and commands in runbooks match the files in the repository.
3. **Verification steps:** integrity checks, data checks (row counts, latest timestamps), and application smoke tests on restored data.
4. **Drill records:** timed drills with measured RTO (until smoke tests pass) and RPO. Absence in the repo is not proof drills never happened; list under **To verify in infrastructure / operations** and propose a drill.
5. **Selective recovery:** restore to before an incident in a separate database and re-import affected data.

---

## Pillar 4 — High Availability Proportional to Scale

1. **Single points of failure:** identify them. For Tier 1–2, report as context when recovery objectives are met by backups.
2. **Redundancy (Tier 3 or contractual RTO in seconds):** replicas, automatic failover, multi-AZ placement, health-based routing, as expressed in IaC or manifests.
3. **Failover safety (only when HA exists):** quorum, fencing against split brain, standby capacity comparable to the primary, synchronous vs asynchronous trade-offs; PostgreSQL: replication slot limits (for example `max_slot_wal_keep_size`) so a stalled replica cannot fill the primary's disk.
4. **Client behavior during failover** belongs to `resilience-audit`; reference it.
5. **Multi-region:** only for Tier 3 with contractual or regulatory needs; it does not protect against bad deploys or migrations.
6. **Restart behavior:** restart policies and supervisors that restart crashed processes. Health-check semantics belong to `reliability-audit`.

---

## Pillar 5 — Availability During Schema Changes

1. **PostgreSQL lock-heavy operations:** apply this list to pending or recently added migrations on tables that already hold production data; objects created in the same migration are not lock-heavy for existing traffic. Flag adding a column with a volatile default (for example `random()` or `clock_timestamp()`) on any version, or with any default on PostgreSQL 10 and earlier; changing a column type in a way that rewrites the table (widening `varchar` or converting `varchar` to `text` does not); adding `CHECK` or foreign keys without `NOT VALID` followed by `VALIDATE CONSTRAINT`; adding unique constraints without `CREATE UNIQUE INDEX CONCURRENTLY` plus `USING INDEX`; `SET NOT NULL` on large tables without a validated `CHECK (col IS NOT NULL)` (PostgreSQL 12+); creating, dropping, or rebuilding indexes without `CONCURRENTLY` on an existing table whose size or workload makes the lock a material availability risk; `VACUUM FULL` or `CLUSTER` on large tables; large backfills in a single transaction; dropping or renaming columns still used by running code.
2. **Concurrent index creation and transactions:** `CREATE INDEX CONCURRENTLY` cannot run inside a transaction block. Check that the migration tool runs it non-transactionally (for example Alembic autocommit block, Django `atomic = False`, Rails `disable_ddl_transaction!`, or the tool's equivalent directive).
3. **Other engines (conditional):** MySQL/MariaDB online DDL options (`ALGORITHM`, `LOCK`) or online schema-change tools; SQLite table rebuilds.
4. **Lock timeouts in migrations:** migrations set a lock timeout so blocked DDL fails fast instead of queueing traffic.
5. **Expand-and-contract:** incompatible changes split across releases so old and new versions work during rolling deploys and rollbacks. This skill owns rollback compatibility of schema changes; `cicd-audit` checks that migrations and deploys are gated in the pipeline.
6. **Migration linting in CI:** a migration linter (for example `squawk` for PostgreSQL) or review checklist on new migrations.
7. **Deployment strategy and release rollback** belong to `cicd-audit`.

---

## Stack Notes (conditional)

| Stack | Where to look |
|-------|---------------|
| PostgreSQL | `pg_dump` / `pg_dumpall`, pgBackRest / WAL-G / Barman, `archive_mode`, extension restore steps |
| MySQL/MariaDB | `mysqldump`, physical backups, binary log retention |
| SQLite | online backup API, `.backup`, `VACUUM INTO` |
| Docker Compose | volumes for data and backups, restart policies |
| Kubernetes | PVCs, backup CronJobs, operators |
| Migrations | Flyway, Liquibase, Alembic, Django, golang-migrate, Prisma, Rails |
| Other stores | Redis RDB/AOF, MongoDB dumps or snapshots, search indexes, object-store versioning or replication, Kubernetes volume snapshots |

---

## Verdict Discipline

| Condition | Verdict |
|-----------|---------|
| One or more evidence-backed `CRITICAL` findings exist in the repository | `NOT READY` |
| No repo-confirmed `CRITICAL` finding, but one or more `HIGH` findings exist, or verdict-critical external verifications or drills remain | `READY WITH CONDITIONS` |
| No repo-confirmed `CRITICAL` findings, no `HIGH` findings, and no remaining verdict-critical external verifications or drills | `READY` |

An external item is **verdict-critical** only when the tier requires that control and neither the repo nor read-only evidence the owner supplied shows it exists. For Tier 2–3, an unverified restore of backups, or unverified host-level or managed backups when the repo shows none, is normally verdict-critical. Mark each external item "verdict-critical: yes/no" with a reason. An external control is never, by itself, a repo-confirmed `CRITICAL` finding. The verdict refers to recovery and availability readiness for the stated tier.

---

## Mandatory Report Format

Write the report in the user's language. Keep these sections, in this order:

1. **Executive summary (max. 10 lines):** branch and commit, stack, assumed tier, verdict, and up to 5 top risks (do not pad).
2. **Production blockers (`CRITICAL`):** table `ID (REC-n) | Pillar | Component (file:line) | Concrete risk | Exact remediation | Estimated effort`. Only repo-evidenced `CRITICAL` findings; if none, say so.
3. **Post-launch hardening plan (`HIGH` / `MEDIUM` / `LOW`):** grouped by pillar, same columns.
4. **To verify in infrastructure / operations:** provider backup settings, object lock, key custody, replica topology, drill records. For each: control, why it matters, evidence that would close it, and whether it is verdict-critical.
5. **Proposed measurements or drills:** for the owner to run in an isolated environment (restore the latest off-host backup with the custodied key, run data checks and smoke tests, time each stage, test point-in-time recovery). For each: question answered, method, finding it would confirm or dismiss. Do not run them.
6. **Recommended CI/CD automations:** migration linting, backup script checks, runbook link checks.
7. **Pre-deploy checklist (max. 15 items):** binary yes/no checks.

Optionally add a **stateful component inventory** (`Component | Backup path (file:line) | Off-host copy | Immutable/isolated copy | Key custody | Supported RPO`) after the summary.

---

## Commands

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD   # record branch and commit
git --no-optional-locks status --short                          # worktree state, no index refresh
rg --files --hidden --glob '!.git/**'                           # backup scripts, IaC, migrations

# Backup, restore, and migration material (read-only; narrow to ops and migration paths)
rg -n --hidden -g "!.git/**" -i 'pg_dump|pg_dumpall|pg_restore|pgbackrest|wal-g|barman|mysqldump|backup|restore' -g '*.{sh,yml,yaml,toml,tf,md,conf}' -g 'Dockerfile*' -g 'Makefile' -g '*cron*'   # ignore CI cache restores
rg -n --hidden -g "!.git/**" -i 'drop (table|column|index)|rename (column|to)|alter column|add column|add constraint|foreign key|set not null|create (unique )?index|reindex|vacuum full|lock_timeout|concurrently|not valid' -g '*.sql' -g '**/migrations/**' -g '**/migrate/**'
```

Do not run `git fetch`, `git checkout`, installs, backup or restore scripts, migrations, database clients, state-changing orchestration commands, or deploys.


If `rg` is unavailable, use the available file listing and search tools and record it.

---

## Anti-Patterns

- Running backups, restores, failovers, migrations, or deploys during the audit
- Treating a backup script as proof that restores work, or replication as a substitute for backups
- Reporting a managed database with no checked-in backup config as a repo-confirmed gap
- Flagging missing HA for systems whose tier does not need it
- Misstating PostgreSQL default, constraint, or concurrent-index behavior
- Omitting `file:line` citations, or writing the report in a language other than the user's
