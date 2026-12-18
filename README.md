# PR Ledger

Open, self-hostable evidence on what AI-written code costs: per pull request, per commit.

> **Status: concept only.** There is no working code yet. This README describes what is planned, what is not, and what is uncertain. Nothing here is a result.

## The problem

AI coding agents now write a large share of pull requests. Reviewing them costs human time, and that cost lands on the maintainers who receive them. The data needed to understand it is scattered: token spend sits in one vendor's logs, authorship in Git, test and lint results in CI.

Maintainers of small open-source projects can't easily answer: *Which agent wrote this? What did it cost? Did it add things nobody asked for? Which commit introduced this bug?*

## What PR Ledger will do

Collect, join, measure, report. It reads records that agents and Git already produce and reports on them. Nothing is blocked automatically. The output is evidence a human can read.

| Source | What it gives | Plan |
|---|---|---|
| git-ai or Agent Trace records | Which agent and model wrote which lines | Consume, do not rebuild |
| Claude Code OpenTelemetry | Cost, tokens, commit SHA | First version |
| Gemini CLI OpenTelemetry | Token data | Later |
| Codex telemetry | Token data | Unconfirmed, only third-party guides so far |
| GitHub Action | Lint, tests, duplication, churn, rework per PR | First version |
| Cursor, Copilot cost, GitLab, non-Git VCS | | Not in scope for now |

It reads **local telemetry and Git data**. It does not use anyone's account credentials, and it stores nothing remotely.

## How much to trust each metric

| Reliability | Metrics |
|---|---|
| Robust | Lint and test results, duplication, file churn, Claude Code cost |
| Noisy (trends only) | 30-day rework; tracing bugs to commits (SZZ-style methods, published error rates roughly 25-55%) |
| Weak (left out) | A single "slop score", out-of-scope additions, modularity or technical-debt scores. No agreed standard exists |

AI code goes to different tasks than human code, so raw AI-versus-human comparisons mislead. Reports will say so up front. The numbers are never meant to blame a person or an agent.

## How it differs from existing tools

| Tool | What it is | PR Ledger's relation |
|---|---|---|
| git-ai | Records which agent wrote which lines | We would read its data and add cost, quality and bug tracing on top |
| Agent Trace | An open format for attribution records | Same |
| CodeRabbit | A commercial AI code-review product | Different goal: it reviews code; we report on it. Its metrics API is reportedly Enterprise-only (unconfirmed) |

We do not claim to be better than these. The intended difference is **open, self-hostable, vendor-neutral, with a public dataset.** The honest risk is that existing tools already cover enough of this; the comparison above is a draft and needs checking against each tool's current documentation.

## Out of scope

- Writing or fixing code
- A hosted SaaS dashboard
- Scoring individuals or blocking merges
- A "software factory" from tickets to shipped code

## Who it is for

Small open-source maintainers who receive AI-written pull requests. It is meant to be built with them, not about them. No maintainer has signed on yet. If you maintain a project and want to help shape this, open an issue.

## Principles

1. Open source, self-hostable. No lock-in.
2. Evidence, not verdicts. Show data and its limits.
3. Every metric carries a reliability label.
4. Built with the people who use it.
5. Privacy by default.

## Limitations

See [LIMITATIONS.md](LIMITATIONS.md).

## AI use

The author uses AI tools for boilerplate and sometimes for an extra code-review pass. All design decisions and claims are the author's responsibility. Any run on a maintainer's repository will be done only with that maintainer's consent.

## Licence

Apache-2.0. See [LICENSE](LICENSE).
