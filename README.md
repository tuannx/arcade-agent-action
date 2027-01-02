# arcade-agent-action

Deterministic software architecture analysis in your GitHub Actions job summary — components, entities, edges, RCI cohesion, and architectural smells on every pull request.

- **Read-only by default:** works with `permissions: contents: read` — no secrets, no `pull_request_target`.
- **Subtle by default:** writes a compact report to the GitHub Actions job summary instead of posting PR comments.
- **Drop-in:** checks out your repository automatically and pins the upstream [`arcade-agent`](https://github.com/arcade-agent/arcade-agent) action by full commit SHA.
- **Report-only summary:** the job summary step never fails your build.

## Job summary preview

![Architecture report job summary](docs/job-summary.png)

## Minimal usage

```yaml
# .github/workflows/architecture.yml
name: Architecture

on:
  pull_request:

permissions:
  contents: read

jobs:
  architecture:
    runs-on: ubuntu-latest
    steps:
      - uses: tuannx/arcade-agent-action@6239f1c9a46acdaa37034845008555f972b2c7b6 # v1.1.0
        with:
          # Optional: java, python, typescript, c, go, kotlin, rust, multi (blank = auto-detect)
          language: ""
```

No separate `actions/checkout` step is required (`checkout` defaults to `true`). If your job already checks out the repository earlier, pass `checkout: "false"`.

## Inputs

| Input | Default | Description |
|---|---|---|
| `package-version` | `0.4.1` | Released `arcade-agent` PyPI package version to install |
| `python-version` | `3.12` | Python version used for analysis |
| `checkout` | `true` | Check out the caller repository before analysis |
| `source-path` | `.` | Project root to analyze, relative to the workspace |
| `language` | `""` | Language override (`java`, `python`, `typescript`, `c`, `go`, `kotlin`, `rust`, `multi`); blank auto-detects |
| `languages` | `""` | Comma-separated polyglot languages (e.g. `java,kotlin`) |
| `exclude-dirs` | `""` | Comma-separated project-relative directories to exclude |
| `exclude-tests` | `true` | Apply the built-in test/vendor/build exclusion policy |
| `repo-name` | `""` | Optional repository name override for reports |
| `comment-pr` | `false` | Post or update a single PR comment (requires `pull-requests: write`) |
| `upload-artifacts` | `false` | Upload HTML and JSON analysis reports as workflow artifacts |
| `store-baseline-on-push` | `false` | Store a baseline artifact on pushes to `baseline-branch` |
| `run-secondary-analyses` | `false` | Also run ACDC and exploratory WCA secondary analyses |
| `baseline-branch` | `""` | Branch used for baseline artifacts (defaults to the repository default branch) |

`arcade-agent-version` is still accepted as a deprecated alias for `package-version` for v1.0 compatibility.

## Optional: artifacts, baselines, and PR comments

All write/extra outputs are off by default so the action runs cleanly with `contents: read`. Opt in as needed:

```yaml
jobs:
  architecture:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      actions: read         # needed to download prior baseline artifacts
      pull-requests: write  # only needed when comment-pr is true
    steps:
      - uses: tuannx/arcade-agent-action@6239f1c9a46acdaa37034845008555f972b2c7b6 # v1.1.0
        with:
          upload-artifacts: "true"
          store-baseline-on-push: "true"
          comment-pr: "true"
```

Fork pull requests never receive write tokens on `pull_request`, so PR commenting is automatically skipped on forked PRs.

## How it works

This repository is a thin, SHA-pinned composite wrapper around [`arcade-agent/arcade-agent/actions/analyze`](https://github.com/arcade-agent/arcade-agent/tree/main/actions/analyze) (pinned to `2fde72bcf6cd1f861b8f25b09c0a1d7bc83b820d`, `v0.4.1`). After analysis completes, [`scripts/architecture-summary.py`](scripts/architecture-summary.py) reads `arcade_analysis_results.json` and appends the Markdown summary table and smell list to `$GITHUB_STEP_SUMMARY`.

## License

MIT. Powered by [arcade-agent](https://github.com/arcade-agent/arcade-agent).
