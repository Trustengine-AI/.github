# .github
GitHub repository for organization-wide configuration, workflows, and templates

## PR description norms

This repo is the single source of truth for how pull request descriptions are written and graded:

- [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) — the org-wide PR template. GitHub
  prefills it in the web UI for every repo, and agents fetch the raw file when composing a PR body.
- [`docs/pr-grading.md`](docs/pr-grading.md) — the rubric behind the template: what belongs in
  each section. It also carries the canonical fetch commands and an `AGENTS.md` snippet downstream
  repos can copy so their agents follow the same norms.
- [`docs/risk-classes.md`](docs/risk-classes.md) — the risk classification: the Low/Medium/High
  criteria and the review depth each tier sets.

Consumers: humans opening PRs (via the prefilled template), and any tool or agent that can read a
file or call the GitHub API (via the raw fetches documented in `docs/pr-grading.md`).
