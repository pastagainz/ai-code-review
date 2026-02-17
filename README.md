# Atom Agent — AI Code Review GitHub Action

> AI-powered code review that scans your PR and posts findings as a comment.

[![Grade](https://app.atomagent.io/api/scan/badge?repo=pastagainz/ai-code-review)](https://app.atomagent.io/scan)

## Quick Start

Add to `.github/workflows/code-review.yml`:

```yaml
name: AI Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: pastagainz/ai-code-review@v1
```

That's it. Every PR gets an AI code review comment with a grade, issue breakdown, and specific findings.

## What It Does

1. Scans your repo's latest commits using Atom Agent's AI engine
2. Grades the code from A to F
3. Posts a detailed comment on the PR with findings
4. Optionally fails the check if the grade is too low

## Example Output

> ## 🟠 Atom Agent AI Code Review
>
> | Grade | Issues | High | Medium | Low | Time |
> |-------|--------|------|--------|-----|------|
> | **C+** | 8 | 1 | 4 | 3 | 45s |
>
> ### Findings
>
> **HIGH** — Removed permission check for workspace creation
> > src/auth/resolver.ts:506
> > The authorization check was removed, allowing users to create workspaces when server config should forbid it.

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `github-token` | Token for posting PR comments | `${{ github.token }}` |
| `api-url` | Atom Agent API URL | `https://app.atomagent.io` |
| `fail-on-grade` | Fail if grade is at or below this (e.g., `C`, `D`) | _(never fail)_ |

## Outputs

| Output | Description |
|--------|-------------|
| `grade` | Overall grade (A, B+, C, etc.) |
| `issues` | Total issue count |
| `high` | High-severity issue count |

## Advanced: Fail on Low Grades

```yaml
- uses: pastagainz/ai-code-review@v1
  with:
    fail-on-grade: 'D'  # Fail PR if grade is D or worse
```

## Advanced: Use in Conditional Steps

```yaml
- uses: pastagainz/ai-code-review@v1
  id: review

- name: Block merge on high issues
  if: steps.review.outputs.high > 0
  run: |
    echo "::error::High-severity issues found — fix before merging"
    exit 1
```

## Free to Use

No API key needed. No signup. The scanner runs on Atom Agent's infrastructure.

Scan any repo manually at [app.atomagent.io/scan](https://app.atomagent.io/scan).
