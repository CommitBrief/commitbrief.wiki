[Home](Home) / [Operations](Home#operations) / Exit codes

# `--fail-on` and exit codes

## General exit codes

| Code | Meaning |
|------|---------|
| 0 | Success. |
| 1 | Error: pipeline failure (git error, provider error, parse failure, guard abort, config invalid, …) OR `--fail-on` threshold reached. |

There is no distinction between "pipeline failed" and "`--fail-on`
matched" at the exit-code level — both exit 1. Stderr disambiguates:
pipeline failures print the underlying error; `--fail-on` matches
print `<N> finding(s) at or above '<severity>' severity` (or
`'any'`).

## The `--fail-on` flag

Maps the highest severity in the findings to an exit code. Use in
CI to fail the build when a review surfaces something serious.

```
--fail-on=<critical|high|medium|low|info|any|none>
```

Case-insensitive. Whitespace tolerated.

### Values

| Value | Meaning |
|-------|---------|
| `""` (default) | Off. Pipeline failures still exit 1; findings do not. |
| `none` | Synonymous with off. |
| `any` | Any finding at any severity fails. |
| `critical` | Fail when one or more findings have severity `critical`. |
| `high` | Fail at `high` OR `critical`. |
| `medium` | Fail at `medium`, `high`, OR `critical`. |
| `low` | Fail at `low`, `medium`, `high`, OR `critical`. |
| `info` | Fail on any finding (since `info` is the lowest level). Equivalent to `any`. |

Anything else is a parse error before the review fires:
`invalid --fail-on value "X" (expected: critical, high, medium,
low, info, any, none)`.

### Severity ordering

Highest → lowest:

```
critical > high > medium > low > info
```

`--fail-on=high` means "fail on high *or worse*". See
[Severity](Severity) for the per-level definitions.

### Behavior on graceful degrade

When the LLM produces unparseable JSON (and the one-shot retry
also fails), CommitBrief degrades to markdown rendering and the
findings list is nil. In this case `--fail-on` is **intentionally
skipped** and stderr prints:

```
ℹ --fail-on skipped: LLM produced unparseable output, no findings to evaluate.
```

Rationale: failing CI on an unparseable response would be worse
than letting the run succeed and surfacing the markdown text — the
user still sees the review content, and a flaky model invocation
should not break the build on its own.

`commitbrief guard` is the exception: it is a merge-policy gate, so a
degraded review (live, replayed from the cache, or via `--from-json`)
**blocks** with exit 1 and a "policy cannot be verified" error instead of
passing (Requires v1.21.1 or later). See [Guard command](Guard-command).

## Examples

```sh
# CI block on any critical-or-worse finding.
commitbrief --staged --fail-on=critical

# Strictest possible: any finding at all fails.
commitbrief --staged --fail-on=any

# Off — surfacing findings is informational, never fails CI.
commitbrief --staged
commitbrief --staged --fail-on=none      # explicit form
```

### Common CI patterns

GitHub Actions — drive the binary directly for a gate:

```yaml
- name: Review staged changes
  run: commitbrief --staged --fail-on=critical --no-cost-check
```

…or use the dedicated **[CommitBrief Review Action](https://github.com/CommitBrief/commitbrief-action)**
to review the PR with inline comments + a verdict (`comment` mode, via
`remote pr`) an exit-code gate (`gate` mode, via `diff --fail-on`), or a declarative policy gate
(`guard` mode, via [`guard`](Guard-command)):

```yaml
permissions:
  contents: read
  pull-requests: write          # comment mode posts the review
steps:
  - uses: CommitBrief/commitbrief-action@v1
    with:
      provider: anthropic
      api-key: ${{ secrets.ANTHROPIC_API_KEY }}
      # mode: comment (default) | gate | guard
```

GitLab CI:

```yaml
review:
  script:
    - commitbrief --staged --fail-on=high --quiet --json --output review.json
  artifacts:
    paths: [review.json]
```

Pre-commit (via `commitbrief install-hook`):

The generated pre-commit hook embeds `--fail-on=critical
--quiet --no-cost-check` already — see
[Install-hook command](Install-hook-command).

## Interaction with other guards

| Guard | Exit code on abort |
|-------|--------------------|
| `.commitbrief/` pre-send guard | 1 with `aborted by pre-send guard`. |
| Secret scanner | 1 with `aborted: pre-send secret scanner` (or non-interactive variant). |
| Cost preflight | 1 with `aborted: cost preflight` (or non-interactive variant). |
| Token preflight (opt-in, `guard.token_preflight`) | 1 with `aborted: token preflight`. |
| `--fail-on` | 1 with the count + severity label. |

All of these are pipeline-level exit-1 outcomes; they happen
independently of `--fail-on` (which only evaluates after a
successful provider call).

## See also

- [Severity](Severity) — severity definitions.
- [Review command](Review-command) — pipeline position.
- [Global flags](Global-flags) — `--fail-on` flag listing.
- [CommitBrief Review Action](https://github.com/CommitBrief/commitbrief-action) — run reviews on PRs in CI.

See also: [Exit codes](https://commitbrief.com/docs/1.x/exit-codes/)
