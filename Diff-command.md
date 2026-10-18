[Home](Home) / [Commands](Home#commands) / diff

# `commitbrief diff <args...>`

Run a review against an arbitrary git diff. The positional arguments
are forwarded **verbatim** to `git diff --no-color --no-ext-diff
<args>`, then the resulting unified diff feeds the same review
pipeline as `--staged` / `--unstaged`.

Replaces the v0.x `--commit`, `--branch`, and `--pull-request` scope
flags (folded into this single subcommand in v0.9.0).

## Synopsis

```
commitbrief diff <args>...
```

At least one positional argument is required (`cobra.MinimumNArgs(1)`).
Any number of args past the first is accepted and passed through to
git, which allows e.g. `commitbrief diff main -- '*.go'` (pathspec
after `--`).

## Common forms

| Invocation | Equivalent git command | What it reviews |
|-----------|------------------------|-----------------|
| `commitbrief diff HEAD` | `git diff HEAD` | Working tree vs `HEAD`. |
| `commitbrief diff HEAD~3 HEAD` | `git diff HEAD~3 HEAD` | The last three commits' net change. |
| `commitbrief diff main feature` | `git diff main feature` | One branch vs another (working-tree-style). |
| `commitbrief diff main...feature` | `git diff main...feature` | Three-dot range — `feature`'s changes since branching off `main` (PR style). |
| `commitbrief diff <sha>` | `git diff <sha>` | The commit compared against your **working tree**, not the commit's own change. For one commit's change use `commitbrief diff <sha>^ <sha>`. |
| `commitbrief diff HEAD -- '*.go'` | `git diff HEAD -- '*.go'` | Filter by pathspec after `--`. |

Anything that `git diff` accepts works — the subcommand does not
parse the arg list at all.

## Filters on top

The global `--file` / `--dir` / `--exclude-file` / `--exclude-dir` flags
layer on top of the git-side pathspec. They are applied after the diff
is parsed:

```sh
commitbrief diff HEAD~3 HEAD --dir docs/
commitbrief diff main...feature --file src/main.go
commitbrief diff main...feature --dir src --exclude-dir src/generated
```

## SARIF output

`commitbrief diff <range> --sarif -o commitbrief.sarif` writes a SARIF 2.1.0
log for Code Scanning (Requires v1.19.0 or later). See [SARIF](SARIF).

## Commit filters change what the args mean

Adding a commit filter (`--author`, `--committer`, `--start-date`,
`--end-date`, `--text`) switches the acquisition path: instead of
forwarding the args to `git diff`, they **bound a commit walk**, and the
reviewed diff becomes the concatenation of the matching commits'
patches.

```sh
# Only Alice's commits on the feature branch.
commitbrief diff main..develop --author alice

# Last week's work under internal/, tests excluded.
commitbrief diff main..develop --start-date 2026-07-19 \
  --dir internal --exclude-file '*_test.go'
```

Because the args now feed `git log` rather than `git diff`, they must
be plain refs. A `--` pathspec or a git flag in the positional list is
refused with a clear error rather than silently reviewing the wrong
commits — use `--file`/`--dir` for the path narrowing instead.

See [Filtering](Filtering#commit-filters) for the full semantics.

## Pipeline

Identical to the default [Review command](Review-command) once the
diff is in hand — same ignore filters, same guards, same provider
call, same renderers. Only the diff source changes.

## Differences from `--staged` / `--unstaged`

- `diff` always shells out to `git diff` (the `internal/git` CLI
  fallback). It does not go through go-git.
- `diff` does not honor `--staged` / `--unstaged` — those flags are
  for the bare-command review path, not subcommands.
- The merge-commit warning that earlier versions printed on
  `--commit <merge-sha>` is gone (v0.9.0+). `diff` hands its arguments to
  `git diff` untouched, so there is no merge handling of its own. To review
  a merge against its first parent, ask for it explicitly:
  `commitbrief diff <merge-sha>^ <merge-sha>`.

## Examples

```sh
# Review the working tree against HEAD.
commitbrief diff HEAD

# Review the last 5 commits combined.
commitbrief diff HEAD~5 HEAD

# Review a feature branch as if it were a PR against main.
commitbrief diff main...feature

# Restrict a PR-style review to Go files only.
commitbrief diff main...feature -- '*.go'

# Review a single historic commit's change.
commitbrief diff abc1234^ abc1234

# Combine git-side pathspec with CommitBrief's --dir filter.
commitbrief diff HEAD~3 HEAD --dir src/handlers -- 'src/**'
```

## See also

- [Review](Review-command) — the default `--staged` / `--unstaged` path.
- [remote pr](Remote-pr-command) — review a GitHub PR end-to-end.
- [Filtering](Filtering) — how `--file` / `--dir` layer on top.
- [Global flags](Global-flags) — flags shared with every command.

See also: [Review scopes](https://commitbrief.com/docs/1.x/review-scopes/)
