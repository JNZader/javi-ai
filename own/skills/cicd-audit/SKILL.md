---
name: cicd-audit
description: >
  Read-only CI/CD audit of any repository: pipeline triggers, build reproducibility, test and quality gates, dependency pinning, deployment gating, artifacts and promotion, rollback, branch protection evidence, and pipeline permissions, for GitHub Actions, GitLab CI, and other CI systems, with file:line evidence.
  Trigger: CI/CD audit, pipeline review, continuous integration review, deployment pipeline audit, release process review, rollback readiness, or "does our pipeline stop bad changes and let us roll back?".
license: MIT
metadata:
  author: javi-ai
  version: "1.0"
  tags: [ci-cd, audit, pipeline, deployment, rollback, release]
  category: analysis
allowed-tools: Read, Bash, Glob, Grep
---

# CI/CD Audit

Perform a **strictly read-only** audit of how a repository builds, tests, and ships changes: whether every change is verified automatically before merge, deployment depends on those checks, builds are reproducible, and a bad release can be rolled back quickly and safely. Write the final audit report in the user's language.

This skill lives in the `own/` layer (ADR-003). It audits static evidence only; it does not trigger pipelines, deploy, merge, or change settings.

Scope boundaries: `preprod-security-audit` owns supply-chain and secret-scanning depth; this skill checks pipeline permissions, pinning, and workflow injection only as delivery integrity and refers deeper findings there. This skill is authoritative for whether checks are blocking or advisory. Test quality belongs to `correctness-audit`. Migration safety and schema rollback compatibility belong to `recovery-availability-audit`; this skill checks only that migrations are gated. A single PR or diff belongs to your usual code review process.

If `preprod-security-audit` also runs, keep findings in this skill's dimension here and cite them by ID from the preprod report instead of re-rating them.

## Purpose

Decide, with evidence, whether the delivery pipeline prevents unverified changes from reaching users and supports fast, safe rollback. The deliverable is a verdict (`READY`, `READY WITH CONDITIONS`, or `NOT READY`), repo-confirmed findings, platform settings not confirmable from source, and proposed drills.

---

## When to Activate

- The user asks for a CI/CD, pipeline, release, or deployment process audit

**Do NOT activate when:**
- The user asks to write or fix workflows, deploy, or change settings (read-only skill)
- The user asks to trigger pipelines or rehearse a rollback (propose it instead)
- The scope is a single PR or diff (use your usual code review process)
- The scope is a full supply-chain security audit (`preprod-security-audit`)

---

## Critical Rules

1. **Read-only:** do not modify files, commit, fetch, check out branches, trigger or rerun workflows, deploy, merge, or change settings.
2. **Record scope first:** capture branch and commit first; read remote refs only via read-only GET API calls.
3. **Exact evidence:** every repo finding cites `path/file:line` in a workflow, pipeline file, build script, Dockerfile, manifest, or migration. Platform settings read through an API are cited by endpoint, relevant response fields, and read time.
4. **Three evidence classes:**
   - **Code-evidenced findings** from files in the repository.
   - **Platform settings** not visible in the repo (branch protection, rulesets, required checks, "pipelines must succeed", environment approvals) go in **To verify in infrastructure / operations**, unless read successfully with a read-only API, in which case they are **observed platform evidence**: report them as findings with the normal severity scale, tagged "platform" in the blocker or hardening tables, cited by endpoint, fields, and read time. They count toward the verdict.
   - **Claims only execution can prove** (pipeline passes, deploy works, rollback time) go in **Proposed measurements or drills**.
5. **Configured is not enforced:** a job is a gate only if its failure fails the pipeline and it is required before merge or deploy. Look for neutralized failures: `continue-on-error`, `allow_failure`, `|| true`, `|| echo`, `set +e`, soft-fail or exit-zero flags, and deploy conditions such as `if: always()` that run after failed prerequisites. Path filters can stop a required check from reporting at all.
6. **Scale-aware:** judge against the tier (Step 0). A static site or prototype does not need staging, canaries, or artifact registries; it does need proportionate automated validation (tests, a build, or link checks) and a way back.
7. **No universal magic numbers:** do not present fixed pipeline durations, coverage thresholds, or approval counts as universal rules.
8. **Severity by production impact:** `CRITICAL` (unverified or broken changes can reach production, repository evidence shows a production system's rollback path is absent or broken, or attacker-controlled code or input can execute with deploy or secret access), `HIGH` (fix in week 1), `MEDIUM`, `LOW`. A rollback capability that is merely not visible in the repo goes to **To verify in infrastructure / operations**. This skill reports and rates pipeline-integrity findings it detects; `preprod-security-audit` owns the broader supply-chain analysis.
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

2. Detect the CI system(s) from the file inventory: GitHub Actions (`.github/workflows/`), GitLab CI (`.gitlab-ci.yml` and its `include` targets), or others (Jenkinsfile, `.circleci/`, Woodpecker). Detect build tools, packaging, deployment targets, IaC, and migration tools.
3. Determine the **system tier** from repo evidence or the user, and state the assumption:
   - **Tier 1 — internal tool, prototype, or static site**
   - **Tier 2 — small production:** real users, backend and database.
   - **Tier 3 — paid SLA or critical:** contractual availability, multiple environments.
4. Map the path from change to production: triggers, jobs, gates, artifacts, deployment, rollback.

---

## Pillar 1 — Continuous Integration

1. **Triggers:** CI runs on pull requests / merge requests and on pushes to the default branch. GitLab merge request pipelines run only if `workflow:rules`, job `rules`, or legacy `only:` match `merge_request_event`.
2. **Single repeatable command:** tests, lint, and type checks run through commands that work the same locally and in CI.
3. **Checks present:** lint, type checking, unit tests, integration tests, end-to-end tests for critical flows, and, where relevant, race detectors or static analysis, proportional to tier. What tests assert belongs to `correctness-audit`.
4. **Blocking vs advisory:** identify which jobs fail the pipeline (Critical Rule 5). Advisory scanners are acceptable while findings are triaged; say so.
5. **Feedback speed:** fast checks run early; dependency caches keyed on lockfiles.
6. **Flakiness handling:** automatic retries that hide flaky tests.

---

## Pillar 2 — Merge Gates and Branch Protection

1. **Review path:** changes reach the default branch through PRs/MRs, per docs or settings.
2. **Required checks:** which checks must pass before merge.
3. **Administrators and automation:** protection that exempts administrators or bots allows direct pushes; note bypass allowances when visible.
4. **Auto-merge:** check whether auto-merge can complete without required approvals or checks; auto-merge itself is not a defect.
5. **Up-to-date branches:** merges require branches current with the target, or merged-results pipelines.

---

## Pillar 3 — Build Reproducibility and Artifacts

1. **Pinned dependencies:** lockfiles committed and installed in locked mode (`npm ci`, `--frozen-lockfile`, hashed or locked Python requirements, Go `go.mod`/`go.sum` committed with verification left enabled, Gradle dependency locking, Maven versions pinned directly or through a BOM).
2. **Pinned toolchain and images:** language versions and base images pinned rather than floating `latest`.
3. **Build once, promote:** for Tier 2–3, the same versioned artifact (for example an image tagged with the commit SHA) goes to staging and production.

---

## Pillar 4 — Deployment

1. **Deploy depends on checks:** deploy jobs require test jobs (`needs`, later stages, conditions) and do not run on untrusted pull requests.
2. **No bypass path:** publishing outside the pipeline (branch-based static hosting, manual uploads) that skips checks.
3. **Environments:** staging or preview for Tier 2–3; approvals where risk justifies them.
4. **Deployment strategy:** rolling, blue-green, or canary with health checks; recreate deployments cause downtime. This skill owns deployment strategy; a rolling deploy with a single replica is not zero-downtime unless the platform starts the new instance before stopping the old one (for example a Kubernetes Deployment with default surge and a readiness probe); verify `maxUnavailable` and readiness. Redundancy belongs to `recovery-availability-audit`.
5. **Deploy concurrency:** concurrent deploys serialized; `cancel-in-progress` must not cancel an in-flight production deploy.
6. **Post-deploy verification:** smoke tests or health checks after deploy, and automatic halt or rollback where supported.
7. **Configuration and secrets:** environment configuration separated from code; secrets injected by the platform.
8. **Infrastructure changes (conditional):** IaC planned on PRs and applied through a gated step, with state locking.
9. **Migrations:** migrations run through the pipeline or a controlled step. Their safety belongs to `recovery-availability-audit`.

---

## Pillar 5 — Rollback

1. **Rollback path documented:** `git revert`, redeploying the previous artifact, or platform rollback. Platform rollback features may exist outside the repo.
2. **Rollback speed:** redeploying a previous immutable artifact is usually faster than reverting and rebuilding.
3. **Feature flags:** flags or kill switches that disable a change without redeploying, for Tier 2–3.
4. **Schema compatibility:** check whether the rollback procedure accounts for migrations; the schema compatibility analysis itself belongs to `recovery-availability-audit`.
5. **Rollback rehearsal:** records of drills; absence in the repo goes to **To verify in infrastructure / operations**, and a drill can be proposed.

---

## Pillar 6 — Pipeline Integrity

1. **Token permissions:** least privilege for CI tokens (for example `permissions: contents: read` by default in GitHub Actions).
2. **Pinning:** third-party actions pinned to full commit SHAs or locked; CI images pinned. Unpinned third-party actions are typically `MEDIUM` (`HIGH` for Tier 3); first-party actions referenced by major-version tag are `LOW`.
3. **Untrusted input in scripts:** attacker-controlled values (PR titles, branch names, issue bodies) interpolated through `${{ ... }}` directly into `run:` scripts.
4. **Untrusted code with secrets:** `pull_request_target` or `workflow_run` workflows that check out and execute fork code with secrets; self-hosted runners exposed to public-repo pull requests.
5. **Cloud credentials:** prefer short-lived OIDC credentials over long-lived keys for deploys.
6. **Secrets exposure:** secrets printed in logs or committed.

---

## Verdict Discipline

| Condition | Verdict |
|-----------|---------|
| One or more evidence-backed `CRITICAL` findings exist in the repository or in observed platform evidence | `NOT READY` |
| No `CRITICAL` finding from the repository or observed platform evidence, but one or more `HIGH` findings exist, or verdict-critical platform settings or drills remain unverified | `READY WITH CONDITIONS` |
| No `CRITICAL` findings from the repository or observed platform evidence, no `HIGH` findings, and no remaining verdict-critical platform verifications or drills | `READY` |

An external item is **verdict-critical** only when the tier requires that control and neither the repo nor an observed API read shows it exists. For Tier 2–3, unverified branch protection on the default branch is normally verdict-critical. Mark each external item "verdict-critical: yes/no" with a reason. An unseen platform setting is never, by itself, a repo-confirmed `CRITICAL` finding. The verdict refers to delivery readiness for the stated tier.

---

## Mandatory Report Format

Write the report in the user's language. Keep these sections, in this order:

1. **Executive summary (max. 10 lines):** branch and commit, CI system and stack, assumed tier, verdict, and up to 5 top risks (do not pad).
2. **Production blockers (`CRITICAL`):** table `ID (CICD-n) | Pillar | Component (file:line) | Concrete risk | Exact remediation | Estimated effort`. Only `CRITICAL` findings evidenced in the repository or in observed platform evidence (tagged "platform"); if none, say so.
3. **Post-launch hardening plan (`HIGH` / `MEDIUM` / `LOW`):** grouped by pillar, same columns.
4. **To verify in infrastructure / operations:** branch protection, rulesets, required checks, protected branches, environment approvals, secrets configuration. For each: setting, why it matters, evidence that would close it, and whether it is verdict-critical.
5. **Proposed measurements or drills:** for the owner to run (open a PR with a failing test and confirm merge is blocked, roll back a staging deploy and time it, confirm deploy is skipped when tests fail). For each: question answered, method, finding it would confirm or dismiss. Do not run them.
6. **Recommended CI/CD automations:** concrete checks adapted to the stack and CI system.
7. **Pre-deploy checklist (max. 15 items):** binary yes/no checks.

Optionally include a **pipeline map** (`Job | Trigger | Depends on | Blocking? (file:line) | Purpose`) after the executive summary.

---

## Commands

```bash
git rev-parse --abbrev-ref HEAD && git rev-parse --short HEAD   # record branch and commit
git --no-optional-locks status --short                          # worktree state, no index refresh
rg --files --hidden --glob '!.git/**'                           # discover all CI files

# Gates and failure handling in the CI files found above (read-only)
rg -n --hidden -g "!.git/**" 'needs:|continue-on-error|allow_failure|\|\| true|set \+e|exit-zero|soft-fail|always\(\)|permissions:|uses:|pull_request_target|workflow_run|concurrency:|environment:' --glob '.github/workflows/**' --glob '.gitlab-ci.yml' --glob '**/.gitlab/**' --glob '**/Jenkinsfile' --glob '.circleci/**' .   # limit to the CI files and includes found in Step 0

# Optional: read platform settings without changing them (GET; requires access)
gh api --method GET repos/{owner}/{repo} --jq .default_branch          # resolve the default branch first
gh api --method GET repos/{owner}/{repo}/branches/DEFAULT_BRANCH/protection
gh api --method GET repos/{owner}/{repo}/rules/branches/DEFAULT_BRANCH
glab api "projects/:id"
glab api "projects/:id/protected_branches"
```

The API calls are read-only GET requests; `--method GET` keeps them GET even if parameters are added. `gh api` replaces `{branch}` with the currently checked-out branch, so replace `DEFAULT_BRANCH` with the resolved default branch explicitly. If the API or credentials are unavailable, continue from repository files and list the settings as unverified. For GitHub, a 404 whose body says the branch is not protected is evidence only for classic protection; combine it with the rules that apply to the branch (`rules/branches/{branch}`) before concluding protection is missing. A 403 means unverified. For GitLab, `only_allow_merge_if_pipeline_succeeds` in the project response shows whether pipelines must succeed. Do not run `git fetch`, `git checkout`, installs, workflow dispatches, reruns, merges, or deploys.


If `rg` is unavailable, use the available file listing and search tools and record it.

---

## Anti-Patterns

- Triggering, rerunning, or modifying pipelines, or changing settings, during the audit
- Treating a job that runs as a gate without checking that its failure blocks
- Treating unreadable platform settings as confirmed missing protection
- Recommending staging, canaries, or artifact promotion for Tier 1 static sites or prototypes
- Assuming `git revert` is a safe rollback when migrations are not backward compatible
- Omitting `file:line` citations, or writing the report in a language other than the user's
