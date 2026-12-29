---
name: correctness-audit
description: >
  Read-only correctness audit of any repository: business and data invariants, constraints and transactions, error handling, test coverage of critical and error paths, property-based testing, deterministic tests for time and concurrency, and conditional evaluation of LLM, RAG, and agent features, with file:line evidence.
  Trigger: correctness audit, validity review, invariant review, error handling review, test quality audit, property-based testing review, RAG or agent evaluation review, or "does this system produce correct results?".
license: MIT
metadata:
  author: javi-ai
  version: "1.0"
  tags: [correctness, audit, testing, invariants, error-handling, evaluation]
  category: analysis
allowed-tools: Read, Bash, Glob, Grep
---

# Correctness Audit

Perform a **strictly read-only** audit of whether a repository protects the properties that must always hold, handles errors without hiding them, and has tests and evaluations that would catch wrong results. Write the final audit report in the user's language.

This skill lives in the `own/` layer (ADR-003). It audits static evidence only; it does not run test suites, mutation testing, or model evaluations.

Scope boundaries: `llm-evaluation` and `agent-testing` explain how to build evaluations; this skill checks whether adequate evaluation exists and what it covers. `preprod-security-audit` owns tenant isolation and authorization as security controls; this skill checks them only as correctness invariants and refers security findings there. Whether CI runs tests and blocks merges belongs to `cicd-audit`.

If `preprod-security-audit` also runs, keep findings in this skill's dimension here and cite them by ID from the preprod report instead of re-rating them.

## Purpose

Decide, with evidence, whether a repository can be trusted to produce correct results and preserve its data, and whether its verification would detect regressions. The deliverable is a verdict (`READY`, `READY WITH CONDITIONS`, or `NOT READY`), repo-confirmed findings, external verification practices, and proposed test or evaluation runs.

---

## When to Activate

- The user asks for a correctness, validity, invariant, error-handling, or test-quality audit
- The user asks whether LLM, RAG, or agent features are evaluated

**Do NOT activate when:**
- The user asks to write tests, fix bugs, or commit changes (read-only skill)
- The user asks to run the test suite or an evaluation (propose it instead)
- The user asks how to design an LLM evaluation framework (`llm-evaluation`) or agent tests (`agent-testing`)
- The scope is a single PR or diff (`pr-review` or `adversarial-review`)
- The scope is CI gating and pipeline design (`cicd-audit`)

---

## Critical Rules

1. **Read-only:** do not modify code, commit, fetch, check out branches, install dependencies, or run tests, builds, or evaluations.
2. **Record scope first:** capture branch and commit first; read remote refs only via read-only GET API calls.
3. **Exact evidence:** every repo finding cites `path/file:line`, a constraint, migration, error handler, test, or evaluation script.
4. **Three evidence classes:**
   - **Code-evidenced findings** from files in the repository.
   - **External verification practices** not in the repo (manual trace reviews, evaluation dashboards, CI test history) go in **To verify in infrastructure / operations**.
   - **Claims only execution can prove** (tests pass, properties hold, evaluation scores) go in **Proposed measurements or drills**.
5. **Presence is not effectiveness:** judge what a test asserts, which paths it covers, and whether its assertions can fail.
6. **Safety vs liveness:** separate properties that must never be violated (lost or duplicated writes, cross-tenant data, corrupted balances) from qualities that may degrade within a target (latency, freshness).
7. **Severity by production impact:** `CRITICAL`, `HIGH` (fix in week 1), `MEDIUM`, `LOW`. `CRITICAL` requires a reachable code path that can violate a stated safety invariant or corrupt data. Missing or weak tests alone are at most `HIGH`.
8. **Scale-aware:** judge against the tier and the cost of wrong results (Step 0). Recommend property-based testing, fuzzing, or deterministic simulation where input combinations or state transitions make example tests weak, not everywhere.
9. **No universal magic numbers:** do not present fixed coverage percentages, test counts, or evaluation set sizes as universal rules.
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

2. Detect the stack: languages, database and migration tool, test frameworks, property-testing or fuzzing tools, and whether LLM, RAG, or agent components exist.
3. Determine the **system tier** and the cost of wrong results, and state the assumption:
   - **Tier 1 — internal tool or prototype:** wrong results are inconvenient.
   - **Tier 2 — small production:** real users rely on results.
   - **Tier 3 — paid SLA, financial, safety, or critical:** wrong results cause contractual, financial, or safety harm.
4. List the **critical invariants** from domain code, schema, and docs (uniqueness, non-negative quantities, balanced transactions, tenant ownership, state transitions, units, time zones).

---

## Pillar 1 — Invariants and Data Integrity

1. **Database constraints:** invariants enforced where possible by `NOT NULL`, `UNIQUE`, foreign keys, and `CHECK` constraints. Application-only checks can be bypassed by other writers or races.
2. **Transactions:** multi-step writes that must succeed or fail together run in one transaction; check partial writes on error paths.
3. **Concurrency:** check-then-act and read-modify-write without atomic updates or locking; isolation-level assumptions (lost updates or write skew under read committed); serialization failures under serializable isolation retried safely; duplicate processing of retried requests, redelivered messages, or repeated webhooks prevented by unique constraints or deduplication records. Idempotency split: `resilience-audit` owns whether duplicates can arrive and whether the call site or handler is guarded; this skill owns whether stored data stays correct if a duplicate lands.
4. **Numeric correctness:** floating point for money or exact quantities, rounding rules, unit conversions, overflow.
5. **Time:** time zones, naive vs aware timestamps, daylight-saving transitions.
6. **Input validation:** types, ranges, formats, and sizes validated at boundaries.
7. **State machines:** invalid transitions prevented; terminal states protected.
8. **Derived data:** cache invalidation and read-your-writes expectations; backfills and data migrations that can leave data inconsistent; ingestion validation for imported data.

---

## Pillar 2 — Error Handling

1. **Swallowed errors:** empty catch/except blocks, ignored returned errors, errors logged while execution continues as success.
2. **Over-broad handling:** catching all exceptions and returning defaults, hiding failures and returning wrong results.
3. **Propagation:** errors carry context and map to correct status codes without leaking internal details.
4. **Partial failure:** batch jobs, imports, and fan-out report partial failures instead of success.
5. **Cleanup:** rollback, lock release, and closing of files and connections on error paths.
6. **Panics in request paths:** unchecked unwraps or panics that crash handlers on invalid input.

---

## Pillar 3 — Tests of Critical Behavior

1. **Critical paths covered:** tests for critical invariants and journeys, including boundaries and error paths.
2. **Meaningful assertions:** tests assert outcomes, not only absence of exceptions; snapshots are reviewed, not blindly updated.
3. **Real dependencies where behavior depends on them:** integration tests against a real database for queries, constraints, and transactions, rather than mocks; flag substitute engines (for example in-memory SQLite standing in for PostgreSQL) where engine-specific behavior matters.
4. **Regression tests** for fixed bugs.
5. **Skipped or disabled tests** on critical paths.
6. **Isolation:** tests independent of order, shared mutable state, or uncontrolled external services.
7. **Contracts:** API or serialization contract tests where multiple consumers depend on compatibility.
8. **Static strictness:** strict type checking or compiler settings enabled where the language supports them.

---

## Pillar 4 — Property-Based, Fuzz, and Deterministic Testing

1. **Candidates:** parsers, serializers and round-trips, validators, numeric rules, and state machines with many transitions. Check for property-based tests with shrinking and recorded seeds.
2. **Property quality:** properties express invariants (round-trip, idempotence, conservation, model comparison) rather than re-implementing the code; generators reach edge cases.
3. **Fuzzing (conditional):** fuzz targets for parsers of untrusted input, where the toolchain supports them.
4. **Determinism:** tests depending on wall-clock time, randomness, time zones, locale, or concurrency are controlled with injected clocks, fixed seeds, or virtual time (Go `testing/synctest`; check the Go version in `go.mod`).
5. **Concurrency tests:** race detectors or concurrent tests for shared state where relevant. Whether CI runs them as a blocking gate belongs to `cicd-audit`.
6. **Libraries:** for example `pgregory.net/rapid` (Go), Hypothesis (Python), fast-check (TypeScript/JavaScript), jqwik (Java).

---

## Pillar 5 — LLM, RAG, and Agent Features (only when present)

1. **Deterministic core first:** routing, tool argument validation, query validation, permission and tenant filters, and output parsing covered by deterministic tests.
2. **Evaluation sets:** versioned cases in the repository, stratified across capability classes (lookups, aggregation over many documents, multi-step, unanswerable), including abstention.
3. **Retrieval evaluation (only with RAG or other retrieval):** retrieval metrics such as recall at K on a frozen snapshot; relevance and citation checks.
4. **Judges:** LLM-as-judge graders have explicit criteria and, where possible, calibration against human labels.
5. **Trace review:** evidence of reviewing sampled real traces after changes; records outside the repo go to **To verify in infrastructure / operations**.
6. **Isolation:** tenant isolation evaluated; security findings go to `preprod-security-audit`.
7. **Nondeterminism:** repeated runs or reported variance, so conclusions do not rest on one sample.

Apply items 2–7 in proportion to tier: a Tier 1 prototype needs at most a small versioned smoke set. Evaluation-set sizes recommended by `llm-evaluation` are heuristics, not audit thresholds.

---

## Stack Notes (conditional)

| Stack | Where to look |
|-------|---------------|
| Go | unchecked errors, `defer tx.Rollback`, `testing/synctest`, native fuzzing, `rapid` |
| Java | empty catch blocks, `@Transactional` boundaries and self-invocation, `BigDecimal` |
| Python | bare `except`, `except ...: pass`, `Decimal`, aware `datetime`, Hypothesis |
| TypeScript/Node | floating promises, empty `catch {}`, number precision for money, fast-check |
| Rust | `unwrap` / `expect` in request paths, ignored `Result`, `proptest` |

---

## Verdict Discipline

| Condition | Verdict |
|-----------|---------|
| One or more evidence-backed `CRITICAL` findings exist in the repository | `NOT READY` |
| No repo-confirmed `CRITICAL` finding, but one or more `HIGH` findings exist, or verdict-critical external verifications or executions remain | `READY WITH CONDITIONS` |
| No repo-confirmed `CRITICAL` findings, no `HIGH` findings, and no remaining verdict-critical external verifications or executions | `READY` |

An external item is **verdict-critical** only when the tier requires that control and neither the repo nor read-only evidence the owner supplied shows it exists. For Tier 3, unverified CI test results for critical invariants are normally verdict-critical; for Tier 1 they are not. Mark each external item "verdict-critical: yes/no" with a reason. An external practice is never, by itself, a repo-confirmed `CRITICAL` finding. The verdict refers to correctness readiness for the stated tier.

---

## Mandatory Report Format

Write the report in the user's language. Keep these sections, in this order:

1. **Executive summary (max. 10 lines):** branch and commit, stack, assumed tier, verdict, and up to 5 top risks (do not pad).
2. **Production blockers (`CRITICAL`):** table `ID (COR-n) | Pillar | Component (file:line) | Concrete risk | Exact remediation | Estimated effort`. Only repo-evidenced `CRITICAL` findings; if none, say so.
3. **Post-launch hardening plan (`HIGH` / `MEDIUM` / `LOW`):** grouped by pillar, same columns.
4. **To verify in infrastructure / operations:** CI test history, manual trace reviews, evaluation dashboards. For each: practice, why it matters, evidence that would close it, and whether it is verdict-critical.
5. **Proposed measurements or drills:** for the owner to run (test suite with error-path coverage, race detector, property tests with more iterations, mutation testing on critical modules, evaluation suite). For each: question answered, method, finding it would confirm or dismiss. Do not run them.
6. **Recommended CI/CD automations:** linters for swallowed errors, race detection, property or fuzz jobs, evaluation jobs.
7. **Pre-deploy checklist (max. 15 items):** binary yes/no checks.

Optionally include an **invariant inventory** (`Invariant | Enforced where (file:line) | Tested where (file:line) | Gap`) after the executive summary.

---

## Commands

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD   # record branch and commit
git --no-optional-locks status --short                          # worktree state, no index refresh
rg --files --hidden --glob '!.git/**'                           # schema, tests, evaluation assets

# Tests and swallowed errors (read-only)
rg --files -g '*_test.go' -g 'test_*.py' -g '*_test.py' -g '**/tests/**' -g '**/__tests__/**' -g '*.test.*' -g '*.spec.*' -g '*Test.java' -g '*Tests.cs' -g '*Spec.kt'   # count and sample; Rust tests are often inline
rg -n --hidden -g "!.git/**" -U 'except[^\n]*:\s*\n\s*(pass|\.\.\.)\s*$' -g '*.py'      # Python handlers whose body is pass or ...
rg -n --hidden -g "!.git/**" '^\s*except\s*:' -g '*.py'                                  # bare except
rg -n --hidden -g "!.git/**" -i 'hypothesis|fast-check|pgregory.net/rapid|jqwik|proptest|synctest' -g '!*lock*' -g '!**/node_modules/**' -g '!**/vendor/**'
rg -n --hidden -g "!.git/**" -U 'catch\s*(\([^)]*\))?\s*\{\s*(//[^\n]*)?\s*\}' -g '*.{js,ts,java,kt,cs}'   # empty catch blocks; candidates only
rg -n --hidden -g "!.git/**" '^\s*_\s*=\s|,\s*_\s*:?=' -g '*.go'                        # ignored Go errors; candidates only
```

Do not run `git fetch`, `git checkout`, installs, builds, test suites, race detectors, mutation testing, or evaluations.


If `rg` is unavailable, use the available file listing and search tools and record it.

---

## Anti-Patterns

- Running tests, builds, or evaluations during the audit
- Treating the presence of tests as proof of correctness, or judging quality by coverage percentage
- Marking missing tests alone as `CRITICAL`
- Demanding property-based testing or deterministic simulation for simple CRUD code
- Ignoring swallowed errors, isolation anomalies, and partial failures in batch paths
- Omitting `file:line` citations, or writing the report in a language other than the user's
