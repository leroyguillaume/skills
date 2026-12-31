---
name: scorecard-conventions
description: >-
  The OpenSSF Scorecard workflow of a public GitHub repository:
  `scorecard.yaml`, what its publishing API rejects, and the README badge.
  TRIGGER when: creating or editing `.github/workflows/scorecard.yaml`; using
  `ossf/scorecard-action`; a public repository has no Scorecard workflow; the
  Scorecard run fails, its results are not published or its badge is missing;
  user asks how to run Scorecard.
  SKIP when: the repository is private or not on GitHub; raising a Scorecard
  score or answering a check (`openssf-conventions`). Load
  `github-actions-conventions` alongside.
---

# Scorecard conventions

A public repository runs OpenSSF Scorecard, which grades its supply-chain
practices (pinned actions, token permissions, branch protection, a security
policy, signed releases, …) and publishes the result. It is free on a public
repository only; a private one has no `scorecard.yaml`.

```yaml
name: scorecard

on:
  push:
    branches:
      - main
  schedule:
    - cron: "37 5 * * 1"
  branch_protection_rule:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  analysis:
    runs-on: ubuntu-26.04
    permissions:
      contents: read
      security-events: write
      id-token: write
    steps:
      - name: check out the repository
        uses: actions/checkout@<40-char-sha>  # vX.Y.Z
        with:
          persist-credentials: false

      - name: run the Scorecard analysis
        uses: ossf/scorecard-action@<40-char-sha>  # vX.Y.Z
        with:
          results_file: results.sarif
          results_format: sarif
          publish_results: true

      - name: upload the results to code scanning
        if: always()
        uses: github/codeql-action/upload-sarif@<40-char-sha>  # vX.Y.Z
        with:
          sarif_file: results.sarif
          category: scorecard
```

- **`branch_protection_rule`** re-grades as soon as a rule changes, and the
  weekly schedule keeps the activity-based checks current on a quiet repo.
  GitHub disables a scheduled workflow after 60 days without activity on the
  repository.
- **`publish_results: true`** sends the signed result to the Scorecard API,
  which is what the badge reads. The API then rejects a run whose workflow
  breaks its rules, so this file never gains: a top-level `env` or
  `defaults`, a write permission at workflow level, `id-token: write` on
  another job, and, in the `analysis` job, an `env`, a `container`,
  `services`, a runner other than a GitHub-hosted Ubuntu one, a `run:` step,
  or an action outside `actions/checkout`, `actions/upload-artifact`,
  `github/codeql-action/upload-sarif`, `ossf/scorecard-action` and
  `step-security/harden-runner`.
- It never runs on a pull request, so it is never a required check.
- The README carries its badge, on the badge line (`readme-conventions`):
  ```markdown
  [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/<owner>/<repo>/badge)](https://scorecard.dev/viewer/?uri=github.com/<owner>/<repo>)
  ```
- A finding is fixed in the repository — pin the action, narrow the token,
  add the `SECURITY.md` — never dismissed in code scanning to lift the
  score.
