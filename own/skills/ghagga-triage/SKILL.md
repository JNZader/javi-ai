---
name: ghagga-triage
description: >
  Use when GHAGGA reports findings on a PR or local review to verify them against real source code, fix legitimate issues, and record confirmed false positives in stack-scoped negative memory via ghagga dismiss / ghagga feedback.
  Trigger: GHAGGA findings, ghagga-review, ghagga review, triage GHAGGA findings, GHAGGA false positive, ghagga dismiss, or ghagga feedback.
license: MIT
metadata:
  author: javi-ai
  version: "1.2"
  tags: [security, review, ghagga, triage, false-positive]
  category: analysis
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# GHAGGA Findings Triage

Verify every GHAGGA finding against the real source, fix the legitimate issues, and record only confirmed, repeatable false positives in stack-scoped negative memory. Use `ghagga dismiss` and `ghagga feedback` after the code check is complete.

This skill lives in the `own/` layer (ADR-003). It triages GHAGGA review output; it does not replace `pr-review`, `adversarial-review`, or the optional `security-audit` harness.

## Purpose

Turn a GHAGGA PR comment or a local `ghagga review` run into a verified verdict per finding: `Real (confirmed & fixed)`, `Likely (unreproduced)`, `False positive (dismissed in memory)`, `Circumstantial FP (not stored)`, or `Needs confirmation`.

---

## When to Activate

- GHAGGA posted a `<!-- ghagga-review -->` comment on a pull request
- The user ran `ghagga review` locally and wants the findings triaged
- The user asks to dismiss, accept, or reject GHAGGA findings after checking the code

**Do NOT activate when:**
- The user asks for a general PR review with no GHAGGA findings (`pr-review` or `adversarial-review`)
- The user asks for a pre-production readiness audit (`preprod-security-audit`)
- The user asks to hunt vulnerabilities with the multi-phase `security-audit` harness
- The user asks to dismiss findings without inspecting the cited code

---

## Critical Rules

1. **Never dismiss without verifying the real code.** Read the file, the cited lines, the callers, and any mitigating controls before classifying a finding.
2. **Never poison negative memory with doubt.** Ask the user for explicit confirmation before `ghagga dismiss` or `ghagga feedback ... rejected` on `critical`/`high` findings that sit in a gray zone or depend on external controls that are not visible in the code.
3. **Never ignore real findings for convenience.** Fix them, add a test, and optionally record `accepted`.
4. **Never treat a zero exit code as proof of persistence.** After every `ghagga dismiss` or `ghagga feedback ... rejected`, verify the recorded dismissal with `ghagga dismiss list`. A missing `memory.db` or an undetected stack can make the CLI exit 0 without storing a stack-scoped negative pattern.
5. **Never invent a finding hash.** Obtain `<finding-hash>` from GHAGGA output, from `ghagga dismiss list`, or by deriving GHAGGA's fingerprint. Do not pass an arbitrary string.

---

## Step 1 — Collect findings

1. Collect GHAGGA findings from the PR comment marked `<!-- ghagga-review -->`, or from the local output of `ghagga review`.
2. Separate bundles and generated files from source code. Generated artifacts, compiled output, and vendor bundles are not the same evidence class as first-party source.
3. Record, for each finding: file path, severity, category, finding hash, model (when present), and the claim GHAGGA made.
4. Obtain `<finding-hash>` before any `ghagga dismiss` or `ghagga feedback` command:
   - Read the finding hash printed in GHAGGA's PR comment or CLI output when it is present.
   - If the hash is missing from that output, run `ghagga dismiss list` and match an already recorded hash by category, file, and reason. `ghagga dismiss list` prints the first 10 characters of each stored hash.
   - If an older GHAGGA version omitted the hash entirely, derive it with GHAGGA's fingerprint: the first 32 hex characters of SHA-256 over `file:line:category` (use severity when category is absent; use `0` when the line is absent). Never invent an arbitrary string without checking the printed hash, `ghagga dismiss list`, or that derivation.

---

## Step 2 — Verify and classify each finding

Read the cited file and lines, then inspect callers and mitigating controls. Classify every finding into exactly one of these three buckets, then apply the gray-zone rule and map the result to one of the five report verdicts.

### Classification to report verdict

| Classification | When it applies | Report verdict |
|----------------|-----------------|----------------|
| `Real` | The finding holds, and a `high`/`critical` claim was confirmed with a defensive regression test (or the finding is below `high` and was fixed) | `Real (confirmed & fixed)` |
| `Real` | A `high`/`critical` finding still looks real, but a clean reproduction test was not feasible | `Likely (unreproduced)` |
| `Confirmed stack FP` | The finding is wrong, a concrete control mitigates it, and the same pattern will recur on this stack | `False positive (dismissed in memory)` |
| `Circumstantial FP` | The finding is an artifact of truncated diff, rate limiting, or a compiled file that belongs in `ignorePatterns` | `Circumstantial FP (not stored)` |
| Gray-zone rule | A `critical`/`high` finding sits in a gray zone or depends on an external control that is not visible in the code | `Needs confirmation` |

Use exactly one report verdict per finding. Do not dismiss a gray-zone finding and do not mark it confirmed until the user confirms.

### 1. Real (fix it)

The finding holds against the real code.

- For any `high` or `critical` finding that still looks real after reading the source, attempt to confirm it with a defensive regression test against the current code before marking it confirmed. If a clean reproduction test is not feasible, use the verdict `Likely (unreproduced)` and explain why.
- Fix the issue.
- Add a test that would have caught it.
- Optionally record acceptance:

```bash
ghagga feedback <pr-url> <finding-hash> accepted --category <category> --severity <severity> --model <model> --file <path>
```

### 2. Confirmed false positive, repeatable on this stack

The finding is wrong, and the same pattern will recur on this stack because a concrete control mitigates it.

- Document the specific mitigating control (the check, sanitizer, allowlist, auth gate, or equivalent that makes the claim false).
- Record the dismissal:

```bash
ghagga dismiss <finding-hash> --category security --file <file-path> --reason "<specific control that mitigates it>"
```

- If PR feedback is also used:

```bash
ghagga feedback <pr-url> <finding-hash> rejected --category security --severity <severity> --model <model> --file <file-path> --reason "<specific control that mitigates it>"
```

- `--file` on `ghagga feedback` is specifically needed for `security` rejections so stack detection can scope the negative pattern. Without `--file`, GHAGGA may record the feedback and still skip the stack-scoped pattern.

- After every `ghagga dismiss` or `ghagga feedback ... rejected`, run `ghagga dismiss list` and confirm the finding hash is present. A missing `${XDG_CONFIG_HOME:-~/.config}/ghagga/memory.db`, or stack detection that cannot resolve a stack from `--file`, can exit 0 without persisting a stack-scoped pattern. If `ghagga dismiss list` prints that no memory database was found, or the hash is absent, do not report `False positive (dismissed in memory)`. After `ghagga feedback ... rejected`, also confirm the rejection with `ghagga feedback list --category security`.
- If the false positive is in the GHAGGA repository itself, propose a `safe` case in `packages/core/src/security/fp-eval/corpus.ts` and run `pnpm test:security-fp`.

### 3. Circumstantial or environment false positive

The finding is an artifact of truncated diff, rate limiting, or a compiled file that belongs in `ignorePatterns`.

- Do **not** store it in negative memory.
- Fix the root cause (restore the missing diff context, retry after the rate limit, or add the compiled path to `ignorePatterns`).

Use `Needs confirmation` when a `critical`/`high` finding sits in a gray zone or depends on an external control that is not visible in the code. Do not dismiss it and do not mark it confirmed until the user confirms.

---

## Step 3 — Query and revert commands

Use these commands to inspect recorded dismissals and feedback, to verify that a dismissal actually persisted, and to undo a dismissal:

```bash
ghagga dismiss list
ghagga dismiss remove <finding-hash>
ghagga feedback list --category security
ghagga feedback rules
```

`ghagga feedback` also accepts `modified` when the finding was real but the applied fix changed the original claim:

```bash
ghagga feedback <pr-url> <finding-hash> modified --category <category> --severity <severity> --model <model> --file <path>
```

---

## Memory Scope

Local CLI SQLite storage lives in the GHAGGA config directory `${XDG_CONFIG_HOME:-~/.config}/ghagga/`:

- `memory.db` — dismissals and stack-scoped negative patterns written by `ghagga dismiss`, and by `ghagga feedback ... rejected` when the category is `security`
- `feedback.jsonl` — feedback records written by `ghagga feedback`

GitHub Actions uses a separate SQLite review-memory store that persists through the workflow cache (`@actions/cache`). Local CLI writes to `${XDG_CONFIG_HOME:-~/.config}/ghagga/` do not update that Actions cache, and a cache restore in CI does not write the local CLI config directory.

`ghagga dismiss` and `ghagga feedback` currently write to the local SQLite database. If `ghagga review` is configured to use the Engram backend (`--memory-backend engram` or `GHAGGA_MEMORY_BACKEND=engram`), CLI dismissals will not automatically affect Engram-backed reviews until those dismissals are synced or Engram write support is added.

Record a dismissal only when the false positive is confirmed and repeatable on the stack. Circumstantial or environment findings stay out of negative memory.

---

## Mandatory Report Format

Write a concise report with one block per finding, in this order:

1. **File and severity**
2. **Verdict** (`Real (confirmed & fixed)` | `Likely (unreproduced)` | `False positive (dismissed in memory)` | `Circumstantial FP (not stored)` | `Needs confirmation`)
3. **Evidence in the code and the command executed**

Cite `path/file:line` for every verdict. For `False positive (dismissed in memory)`, name the mitigating control in the evidence. For `Real (confirmed & fixed)`, name the confirming regression test, the fix, and the test that locks the fix. For `Likely (unreproduced)`, explain why a clean reproduction test was not feasible. For `Needs confirmation`, state the gray-zone doubt or the external control that is not visible in the code.

---

## Commands

```bash
# Collect local GHAGGA findings
ghagga review

# Record a confirmed, repeatable stack false positive
ghagga dismiss <finding-hash> --category security --file <file-path> --reason "<specific control that mitigates it>"

# Record PR feedback
ghagga feedback <pr-url> <finding-hash> accepted --category <category> --severity <severity> --model <model> --file <path>
ghagga feedback <pr-url> <finding-hash> rejected --category security --severity <severity> --model <model> --file <file-path> --reason "<specific control that mitigates it>"
ghagga feedback <pr-url> <finding-hash> modified --category <category> --severity <severity> --model <model> --file <path>

# Query, verify persistence, and revert (a zero exit from dismiss/feedback is not enough)
ghagga dismiss list
ghagga dismiss remove <finding-hash>
ghagga feedback list --category security
ghagga feedback rules

# GHAGGA repository only: lock a confirmed safe case
pnpm test:security-fp
```

---

## Anti-Patterns

- Dismissing a finding without reading the file, cited lines, callers, and mitigating controls
- Writing `ghagga dismiss` or `ghagga feedback ... rejected` for a `critical`/`high` gray-zone finding without explicit user confirmation
- Storing truncated-diff, rate-limit, or compiled-file findings in negative memory
- Ignoring a real finding, or fixing it without a test
- Marking a `high` or `critical` finding as confirmed without attempting a defensive regression test against the current code, or using `Likely (unreproduced)` without explaining why a clean reproduction was not feasible
- Recording a false positive with a vague `--reason` that does not name the concrete mitigating control
- Treating generated bundles as first-party source evidence
- Inventing a finding hash without reading GHAGGA output, checking `ghagga dismiss list`, or deriving GHAGGA's fingerprint
- Treating a zero exit code from `ghagga dismiss` or `ghagga feedback ... rejected` as proof that a stack-scoped pattern was stored
- Omitting `--file` on a `security` rejection, so stack detection cannot scope the negative pattern
- Assuming local CLI dismissals update the GitHub Actions workflow cache or Engram-backed reviews
