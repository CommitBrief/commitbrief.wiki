[Home](Home) / [Commands](Home#commands) / remote pr

# Command: `remote pr`

> [!IMPORTANT]
> Shipped in **v1.1.0**. Review-thread sync and `--since-last-review`
> require **v1.20.0** or later. `--max-verdict` and the posting-mode
> `--json` report require **v1.22.0** or later.

`commitbrief remote pr <PR-ID>` reviews a GitHub pull request and writes
the result back to GitHub: each finding is posted as an inline review
comment, and the review is submitted with a verdict (approve / comment /
request-changes). It drives your locally-installed `gh` CLI — CommitBrief
makes no HTTPS calls of its own, so `gh`'s auth, host resolution, and
cross-fork handling are reused. This is a user-driven tool, not a hosted
bot.

## Usage

```sh
commitbrief remote pr 42                       # PR #42 in the current repo
commitbrief remote pr octocat/Hello-World#10       # cross-repo (owner/repo#N)
commitbrief remote pr https://github.com/octocat/Hello-World/pull/10
commitbrief remote pr 42 --request-changes-on=high
commitbrief remote pr 42 --max-verdict=comment     # never approve
commitbrief remote pr 42 --json > report.json      # post, and write a machine-readable report
commitbrief remote pr 42 --repo octocat/Hello-World
```

`<PR-ID>` accepts any form `gh` understands: a number, `owner/repo#N`, or
a full URL.

## Flags

| Flag | Default | Effect |
|---|---|---|
| `--request-changes-on <sev>` | (unset) | **Opt in** to a `request-changes` verdict at or above this severity. One of `critical`, `high`, `medium`, `low` (`info` is rejected). **Without this flag the verdict is never `request-changes`** — see [Verdict](#verdict). Ignored under `--no-post`. |
| `--max-verdict <approve\|comment>` | `approve` | Cap the verdict. With `comment`, CommitBrief **never submits an `approve`**: a PR with no findings, or only `info` findings, gets a `comment` review instead. `approve` is no cap. `request-changes` is rejected as a value (it is switched on by `--request-changes-on`, not capped). Requires v1.22.0 or later. See [Never approve](#never-approve---max-verdict). Ignored under `--no-post` (noted). |
| `--repo <owner/repo>` | (git context) | Target repository. Overrides discovery from the current git remote; required when you are not inside the repo. |
| `--no-post` | `false` | Review the PR diff and print **locally** — write nothing to GitHub. See [Read-only mode](#read-only-mode---no-post) below. |
| `--since-last-review` | `false` | Review only the commits added since CommitBrief's last review of this PR; falls back to a full review whenever that range cannot be determined safely. Requires v1.20.0 or later. See [Incremental review](#incremental-review---since-last-review). Ignored under `--no-post` (noted). |

Inherited globals that apply: `--provider` / `--model` / `--lang`,
`--no-cache`, `--allow-secrets`, `--verbose` / `--quiet`, and the path
filters `--file` / `--dir` / `--exclude-file` / `--exclude-dir`. Under
`--no-post` the local-render globals also apply (see below). `--json`
(optionally with `--output`) also applies in posting mode and writes a
[machine-readable report](#machine-readable-report---json).

> The path filters now apply on the **posting** path too. Before
> v1.15.0 only `--no-post` honoured them, so a narrowed run that
> commented on GitHub reviewed a different file set than the same
> command with `--no-post`.

The **commit filters** (`--author`, `--committer`, `--start-date`,
`--end-date`, `--text`) are **rejected** here: the PR diff comes from
`gh pr diff`, not from local git history, so there is no commit walk to
narrow. To filter by author or date, check the branch out and use
[`diff`](Diff-command) with a range:
`commitbrief diff main..pr-branch --author alice`.

## Read-only mode (`--no-post`)

`commitbrief remote pr <ID> --no-post` uses the PR diff purely as a review
source and renders to your terminal **exactly like a local review** — it
writes nothing back to GitHub (no inline comments, no verdict). Use it to
triage a PR, pipe findings into another tool, or review with a CLI
provider.

Because the output is local rather than GitHub, the flags that normal
`remote pr` rejects all apply:

```sh
commitbrief remote pr 42 --no-post                     # cards in your terminal
commitbrief remote pr 42 --no-post --json | jq .
commitbrief remote pr 42 --no-post --output review.md
commitbrief remote pr 42 --no-post --cli gemini        # CLI provider, no API key
commitbrief remote pr 42 --no-post --fail-on=high      # exit-code gate
```

| Aspect | Posting mode (default) | `--no-post` |
|---|---|---|
| GitHub writes | inline comments + verdict | **none** |
| Output | GitHub | terminal (`--json`/`--markdown`/`--output`/`--copy`/`--compact`) |
| Providers | API only | API **or** CLI (`--cli`) |
| `--fail-on` | ignored (verdict replaces it) | **applies** (exit code) |
| `--request-changes-on` | drives the verdict | ignored (noted) |
| Self-PR | blocked by GitHub | **allowed** (nothing is submitted) |
| Cache | not used | **used** (diff-hash, like local review) |
| Inline `commitbrief-ignore` | applied before the sync | **applied** to the preview; the count shows in `meta.suppressed` |

`--with-context` is not combined with `--no-post` (it would read your
local working tree, which need not match the PR's branch); it is
noted-and-ignored if set. Still needs `gh` installed and authenticated —
the diff is fetched through it.

## Re-running on the same PR

Requires v1.20.0 or later. `remote pr` is safe to run after every push:
it syncs with the review threads it already left instead of posting the
whole review again.

- **A finding that is still there is left alone.** Unchanged text writes
  nothing; reworded text is edited in place.
- **A new finding is posted once**, at its line.
- **A finding that disappeared has its thread resolved.** This includes
  findings in a file you later added to `.commitbriefignore`: the file
  is no longer reviewed, so its open CommitBrief threads count as gone on
  the next run and are resolved.
- **A finding silenced by an inline `commitbrief-ignore` marker is treated
  the same way.** Requires v1.21.0 or later. It is removed before the
  sync, so no comment is posted for it and its open thread is resolved on
  the next run. See [Inline suppression](#inline-suppression).
- **A finding that comes back** reopens the thread CommitBrief had
  resolved when the code is still where it was. If the code changed and
  the thread went outdated, the finding is posted as a new comment at its
  new line and the old thread stays closed.
- **Duplicates collapse.** Findings sharing one identity are posted as a
  single thread; the other occurrences are listed as `Also at:`.

The sync prints one summary line on stderr:

```text
Synced: N posted · M updated · K unchanged · R resolved · Q replied · H held
```

`replied` counts the status replies below; `held` counts threads left
untouched because a person took over.

### Hidden markers

CommitBrief recognises its own comments by hidden HTML comments at the
end of the text. They do not render on GitHub; do not delete them when
you edit or quote a comment.

- Every inline comment ends with `<!-- commitbrief:fp=… v=1 -->`, which
  carries the finding's fingerprint. CommitBrief may add attributes to it
  when it resolves or records a thread.
- Every review that was not narrowed by a path filter ends with
  `<!-- commitbrief:reviewed=… -->`, the head commit the review covered. `--since-last-review` reads it.

A comment without the marker, written by someone else, or carrying an
unknown marker version is never edited, resolved, or replied to.
Comments from an older CommitBrief carry no marker, so after upgrading a
finding can appear once more beside its old comment.

### What it never touches

- A thread **you resolved** is not reopened or replied to.
- A thread **you reopen** after CommitBrief resolved it, or after
  CommitBrief saw you resolve it, is held: CommitBrief never resolves it again. It stays
  open after the finding is fixed until you close it.

If you resolve a thread as "won't fix" and the code around it later
changes, the thread turns outdated and the finding appears once more at
its new line, at most one new thread per change. To stop a
finding from coming back, change what gets reviewed instead of resolving
the thread. `.commitbriefignore` removes the file from the review. A
`COMMITBRIEF.md` rule only asks the model not to flag it, which usually
but not always holds. An inline `commitbrief-ignore` marker also works;
see below.

### Inline suppression

Requires v1.21.0 or later. `remote pr` honors
[`commitbrief-ignore`](Review-command#inline-suppression-commitbrief-ignore)
markers in the lines the PR adds, on the finding's line or the line above it,
as in a local review. Markers are read from the whole PR diff, so under
`--since-last-review` a marker added in an earlier commit still counts.

The finding is removed before the sync: no comment is posted for it and any
thread CommitBrief had opened for it is resolved as gone. With `--no-post` the
same suppression applies to the preview: the finding is absent from the output,
`--json` carries `meta.suppressed`, and `--fail-on` works on the remaining
findings. In both modes an `M suppressed` line goes to stderr unless `--quiet` is
set.

The [baseline](Review-command#baseline-commitbriefbaselinejson-user-private) is
still not applied by `remote pr`: it is a private file on your machine, not part
of the PR.

### Permissions and tokens without resolve rights

Reading threads needs `pull-requests: read`; posting, editing, replying,
and resolving need `pull-requests: write`; the compare request behind
`--since-last-review` needs `contents: read`. Whether a token may
resolve a thread is checked per thread at runtime. When it may not:

- A finding that disappeared gets one reply, `No longer present as of
  <sha>`, and the thread stays open.
- If it later returns while the thread is still open, one reply
  `Present again as of <sha>` follows. Each transition is replied once.
- An outdated thread is **not moved** to the new line; the old thread
  stays the single place where the finding is visible.

If the review threads cannot be read at all, the run warns and posts
without syncing.

### With path filters

With `--file`, `--dir`, `--exclude-file`, or `--exclude-dir`, only
threads on the files actually reviewed take part; threads on other files
are left alone. If the filters match no file, the sync is skipped (the
verdict is still submitted).

## Incremental review (`--since-last-review`)

Requires v1.20.0 or later.

```sh
commitbrief remote pr 42 --since-last-review
```

CommitBrief finds its newest review of the PR that carries a `reviewed`
marker and reviews only the commits added since then, through GitHub's
compare API (local git is never written). Comments are still anchored
against the full PR diff.

- **Nothing new.** If the head has not moved it prints `no new commits
  since last review` and submits nothing.
- **Fallback to a full review**, with a one-line notice, when earlier
  reviews cannot be read or none carries a marker; the head was force-pushed or rebased; a new
  commit is a merge commit; the compare request fails or lists too many
  commits; or the range diff cannot be fetched.
- **Resolving is narrower.** Only threads that are outdated and whose
  file is in the new range are resolved when a finding is gone.
- **No approval while threads are open.** While any CommitBrief thread
  (held ones included) is open, or the threads cannot be read, an
  incremental run submits `comment` instead of `approve`. Run a full review to clear the verdict.
- **Removed lines go to the review body.** A finding on a line that only
  exists on the old side of the range is listed in the review body, not
  posted inline.
- **Only runs without a path filter advance the marker.** A run narrowed
  by a path filter, or with an empty scope, writes no `reviewed` marker;
  the next incremental run continues from the last marked review.

## Verdict

Severity order (high → low): `critical, high, medium, low, info`. A
`request-changes` verdict is **opt-in**: it is only ever submitted when you
pass `--request-changes-on <sev>` (`flag` below). Inline comments are posted
regardless of the verdict.

**Without `--request-changes-on` (default):**

| Situation | Verdict |
|---|---|
| No findings | `approve` |
| Only `info` findings | comments posted, then `approve` |
| Any non-info findings | comments posted, then `comment` |

**With `--request-changes-on <flag>`:**

| Situation | Verdict |
|---|---|
| No findings | `approve` |
| Only `info` findings | comments posted, then `approve` |
| Any finding at/above `flag` | comments posted, then `request-changes` |
| Findings exist but none reach `flag` | comments posted, then `comment` |

### Never approve (`--max-verdict`)

Requires v1.22.0 or later. An `approve` is submitted under the identity
`gh` is logged in with, and on a repository that requires a review it can
satisfy that rule without a person having read the PR. `--max-verdict
comment` switches the automatic approval off. The cap is applied last,
after the tables above and after the incremental-run downgrade: an
`approve` becomes `comment`, nothing else changes. It never touches
`request-changes`, which stays governed by `--request-changes-on` alone.

| `--request-changes-on` | `--max-verdict` | No findings | Only `info` | Findings, none at/above the threshold | Any at/above the threshold |
|---|---|---|---|---|---|
| unset | `approve` (default) | `approve` | `approve` | `comment` | `comment` |
| unset | `comment` | `comment` | `comment` | `comment` | `comment` |
| set | `approve` (default) | `approve` | `approve` | `comment` | `request-changes` |
| set | `comment` | `comment` | `comment` | `comment` | `request-changes` |

Inline comments, the comment cap, the thread sync and the `reviewed`
marker do not depend on the cap: a capped review still records that it
reviewed the PR, it only declines to approve. An `approve` that an earlier
run already submitted stays on GitHub; a later `comment` review does not
dismiss it.

## Machine-readable report (`--json`)

Requires v1.22.0 or later. In posting mode, `--json` writes one JSON
document when the run ends, to stdout or, with `--output <file>`, to a
file. It is for scripts and bots that drive `remote pr` unattended and
would otherwise have to parse the localized stderr.

```sh
commitbrief remote pr 42 --json                      # document on stdout
commitbrief remote pr 42 --json --output report.json # document in a file
```

> [!WARNING]
> **`--json` does not stop the run from posting.** `remote pr 42 --json`
> posts the inline comments, submits the verdict, and also writes the
> document. For a local preview, add [`--no-post`](#read-only-mode---no-post);
> `--no-post --json` writes the plain review document, without the `remote`
> block below.

With `--output`, the file is opened before anything is posted, so an
unwritable path fails the run up front and nothing reaches GitHub. Once the
file has been opened, a run that writes no document leaves it empty (or absent, if it did not
exist), the same signal as an empty stdout, so a stale report is never
mistaken for this run's result.

`--markdown`, `--copy`, `--compact`, and `--output` without `--json` are
still rejected in posting mode. stderr is the same with or without
`--json`.

The document is the JSON v1 review document (`schema` stays `1`) with one
extra top-level field, `remote`, present only in this mode:

| Field | Meaning |
|---|---|
| `findings[]` | Every finding the verdict was computed from, after inline suppression; the comment cap does not shrink it. |
| `meta.usage`, `meta.cost_usd`, `meta.latency_ms` | Summed over **every** provider call of the run: both attempts when the PR head moved and the review was retried, plus any repair retry. The stderr footer shows the same totals. |
| `remote.status` | `submitted`, `no_new_commits`, `degraded`, `too_volatile` or `failed`. |
| `remote.pr`, `remote.head_oid` | `owner/name`, the PR number, and the full commit the review was produced against. |
| `remote.verdict`, `remote.verdict_uncapped`, `remote.max_verdict` | The verdict submitted (or attempted), the verdict before `--max-verdict`, and the effective cap. |
| `remote.review` | `mode` (`full`, `incremental`, `none`), `full_reason` for a full review (`not_requested`, `no_marker`, `not_ahead`, `merge_commit`, …), `previous_oid`, `attempts` (0–2), `marker_written`. |
| `remote.sync` | The counters of the `Synced:` line plus `post_failed` and `unanchored`, and a `mode`: `synced`, `post_only` or `skipped`. Absent when nothing was posted. |
| `remote.warnings[]` | Stable `code` values (`secrets_detected` — a count only, never the matched text — `race_retry`, `comment_post_failed`, `thread_read_failed`, `cost_unknown`, …); always present, empty when there is nothing to report; independent of `--quiet`. |

The exit code stays the authority (`0` when the review was submitted or
there was nothing new, `1` on an error); `remote.status` explains it. Once
any provider call has returned, **every** way the run ends writes the
document, so the spend is never invisible: `degraded` (the answer could not
be parsed; `content` holds the raw text), `too_volatile` (the head moved
twice) and `failed` (any other error after a call, for example the submit)
all exit `1` with a document. An error before any provider call returned
(a bad flag, `gh` missing, a self-PR, the first fetch, the first provider
call failing) writes no document: stdout is empty and the exit code is `1`.
A provider call that errors returns no usage and is not counted, so treat a
`failed` run or a missing document as "cost unknown", not zero. Treat an
unknown `status` as "not submitted".

## Comment volume

When `flag` is `critical` or `high`: all critical/high findings are
posted, and everything below is capped at **10** comments. When `flag` is
`medium` or `low`: every finding at or above `flag` is posted, no cap.

## How comments are placed

Each finding is anchored to the side of the diff its line actually lives
on: `RIGHT` (the new file) for added and context lines, `LEFT` (the old
file) for removed lines. CommitBrief builds this mapping from the parsed
diff before posting, so a finding about deleted code lands on the deleted
line instead of being rejected.

To keep the line numbers accurate, the diff handed to the model is
prefixed with the line number each comment would attach to (`<n>| ` in
front of every changed line), so the model copies the number instead of
counting it.

A finding whose line still falls **outside the diff** — or whose POST is
rejected by GitHub — is **not dropped**. It is appended to the
review-level summary under a "Findings that could not be attached to a
specific line" heading, so you still see it. A
`N finding(s) could not be anchored…` line is printed to stderr alongside
the `Posted X/Y comments` summary.

## Behavior notes

The notes below describe the **posting** mode. `--no-post` inverts most
of them — see [Read-only mode](#read-only-mode---no-post).

- **API providers only.** `claude-cli` / `gemini-cli` / `codex-cli` are
  refused at preflight — they emit prose, not the structured findings this
  command needs. See [CLI tools](Provider-CLI-tools). *(Lifted under
  `--no-post`.)*
- **`--fail-on` is ignored** (with a warning). The GitHub verdict
  replaces the exit-code gate; the process exits `0` on a successful
  review submission and non-zero only on a real error. *(Applies under
  `--no-post`.)*
- **`--markdown` / `--copy` / `--compact` are rejected, and so is
  `--output` without `--json`** — the output channel is GitHub, not a
  local renderer. `--json` is accepted and writes the
  [report](#machine-readable-report---json) while still posting. *(All
  apply under `--no-post`.)*
- **No cost preflight.** Posting mode never asks to confirm an estimated
  cost, and `--no-cost-check` has no effect there; read the cost from the
  report. *(The preflight applies under `--no-post`.)*
- **Repository code is never executed.** `remote pr` never runs
  `review.sandbox_command`, whatever `--sandbox-rerun` or
  `review.sandbox_rerun` say, in either mode.
- **Self-PR is blocked.** GitHub does not allow you to review your own
  PR; CommitBrief rejects it before fetching the diff. *(Allowed under
  `--no-post` — nothing is submitted.)*
- **Pre-send guards run in warn-only mode.** The secret scanner warns but
  does not abort (it's the PR author's code, not your local config).
- **Race-safe.** If the PR head moves while the review runs, CommitBrief
  retries once; if it moves again it aborts (`PR too volatile`) without
  submitting a review. Both attempts are counted in the footer's tokens and
  cost.
- **Per-comment failures are tolerated.** A comment that GitHub rejects
  is logged, counted, and the finding is moved to the review summary (see
  "How comments are placed"); the review verdict still submits, and a
  `Posted X/Y comments, Z failed` summary is printed.
- **Posted text is English.** Comment and verdict bodies are fixed
  English (PRs are read by mixed-locale teams); only local stderr
  progress/error lines are localized.
- **Staged progress display.** The pipeline stages (fetch → review →
  post → submit) render as the same animated tree the local `review`
  command uses on a TTY, and degrade to one line per stage transition in
  non-TTY/CI logs. `--quiet` suppresses it entirely.
- **Standard review context lines.** The same informational lines the
  local `review` prints surround the run: a header
  (`commitbrief vX · provider: name/model · cache: …`) above the tree, an
  `analyzing N files · X added · Y removed` status line inside it, and a
  footer (`✓ Done in … · N findings · T tokens · $cost`) below it. These
  are identical across every review command type.

## Requirements

- The [`gh` CLI](https://cli.github.com) on `PATH`, authenticated
  (`gh auth login`).
- An API provider configured (`commitbrief setup`).

## See also

- [diff](Diff-command) — review a local range instead of a PR.
- [CLI tools](Provider-CLI-tools) — why CLI providers (claude-cli / gemini-cli / codex-cli) are refused.
- [Severity levels](Severity) — what `--request-changes-on` ranks against.
- [setup](Setup-command) — configure the required API provider.

See also: [Review a GitHub PR — remote pr](https://commitbrief.com/docs/1.x/remote-pr/)
