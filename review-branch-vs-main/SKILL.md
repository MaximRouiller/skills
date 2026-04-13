---
name: review-branch-vs-main
description: 'Review code differences between the current branch and main. Use for risk-focused PR reviews, finding regressions, and generating prioritized findings with file and line references, plus actionable fix suggestions.'
argument-hint: 'Focus area, for example: full review, security focus, or only changed tests'
user-invocable: true
---

# Branch vs Main Code Review

This skill does a code review of the differences between the current branch and `main`, prioritizing findings by severity and providing actionable suggestions for fixes. It is designed to help developers identify potential issues, regressions, and risks before merging changes into the main codebase.

This can be trigger by asking for a code review, or by requesting a review of the diff with main.

## What This Skill Produces
- A review of changes between the current branch and `main`, prioritized by severity.
- Concrete findings with evidence, including file and line references.
- Actionable fix suggestions for each finding.
- A short list of residual risks and missing test coverage.

## When to Use
- Before opening a pull request.
- When asked to "review the diff with main".
- When validating behavior and regression risk after feature work.

## Inputs
- Base branch: always `main`.
- Diff scope: full diff, specific folders, or file patterns.
- Optional review focus: correctness, security, performance, accessibility, tests, or API compatibility.

## Procedure
1. Prepare the review baseline.
   - Confirm repository state and branch name.
   - Fetch latest refs to avoid reviewing against stale `main`.
   - Compare `merge-base(main, HEAD)..HEAD` for accurate branch-only changes.
2. Collect changed files and high-level diff stats.
   - Group by area (frontend, backend, infra, tests).
   - Flag high-risk files first (auth, permissions, payment, data migrations, public API, background jobs).
3. Review by risk order, not file order.
   - Validate behavior changes and edge cases.
   - Check error handling, null paths, and backward compatibility.
   - Inspect added dependencies and configuration changes.
4. Validate tests and verification signals.
   - Check whether changed behavior has unit/integration/e2e coverage.
   - Identify missing test cases for new branches and failure paths.
   - Run relevant tests if available; otherwise mark what was not executed.
5. Produce findings first.
   - List issues ordered by severity: critical, high, medium, low.
   - For each finding include: impact, why it matters, exact evidence location, and a suggested fix.
6. Add residual risks and questions.
   - Note assumptions and unknowns that affect confidence.
   - Ask targeted follow-ups only where evidence is insufficient.

## Decision Points
- If the diff is large (>300 changed lines or >15 files):
  - Start with architectural and security-impacting files.
  - Split the review into passes (correctness, tests, non-functional concerns).
- If the branch is behind `main`:
  - Still review branch-only diff, and separately note possible integration risk.
- If generated or vendored files changed:
  - De-prioritize style comments and focus on source-of-truth generators and lockfile integrity.
- If tests are missing for risky changes:
  - Raise severity when defect likelihood or blast radius is high.

## Completion Checks
- All changed high-risk files were inspected.
- Findings are evidence-based and severity-ranked.
- Every finding includes a practical fix suggestion.
- Test impact is explicitly covered, including gaps.
- No blocking ambiguity remains without a stated question.
- Final output starts with findings, then open questions, then brief summary.

## Output Format
1. Findings (ordered by severity, each with suggested fix)
2. Open Questions or Assumptions
3. Brief Change Summary
4. Residual Risks and Test Gaps
5. List in a table format with columns: File, Line, Severity, Finding Summary, Suggested Fix

## Suggested Command Sequence
```bash
git fetch origin
git -P rev-parse --abbrev-ref HEAD
git -P diff --name-status --find-renames origin/main...HEAD
git -P diff --stat origin/main...HEAD
```

Use `origin/main...HEAD` when remote tracking is available; otherwise use `main...HEAD`.
