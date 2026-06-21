[Home](Home) / [Commands](Home#commands) / Review

# Review (default command)

When invoked without a subcommand, `commitbrief` runs a code review
against the active scope.

## Synopsis

```
commitbrief [scope-flag] [global-flags...]
```

## Scope flags (mutually exclusive)

| Flag | Short | Default | What it reviews |
|------|-------|---------|-----------------|
| `--staged` | `-s` | yes | Staged changes (`git diff --cached`). |
| `--unstaged` | `-u` | no  | Working-tree changes (`git diff`). |

If neither is set, `--staged` is the default. The two flags are
mutually exclusive — passing both is a cobra-level error.

For historic ranges (`HEAD~3 HEAD`, `main...feature`, `<merge-sha>`)
use the [`diff` subcommand](Diff-command) instead. The
v0.x `--commit`/`--branch`/`--pull-request` scope flags were
collapsed into `diff` in v0.9.0.

## Path filters

| Flag | Short | Repeatable | Notes |
|------|-------|-----------|-------|
| `--file <path>` | `-f` | yes | Review only these files. Combines with the scope flag. |
| `--dir <path>` | `-d` | yes | Review only files under these directories. |

```sh
commitbrief --staged -f src/main.go -f src/util.go
commitbrief --unstaged -d database/seeder -d app/Models
```

Path filters apply *after* the diff is parsed and *after* the
ignore layers; see [Filtering](Filtering) for the full pipeline.

## Pipeline (what happens, in order)

1. **Resolve context** — load merged config, pick active provider,
   resolve language.
2. **Load rules** — read `COMMITBRIEF.md` (or fall back to the
   embedded default) and `OUTPUT.md` (template).
3. **Fetch diff** — staged/unstaged from the git layer (go-git or
   `git` CLI per ADR-0002).
4. **Filter** — built-in ignore patterns → `.commitbriefignore` →
   `--file`/`--dir` path filters.
5. **Pre-send guards:**
   - `.commitbrief/` guard (ADR-0007): if the diff touches files
     under `.commitbrief/`, prompt for confirmation in a TTY; abort
     in a non-TTY unless `--yes` is set.
   - Secret scanner: if `guard.secret_scan` is true and the diff
     contains credential-shaped patterns, prompt or abort. Bypass
     with `--allow-secrets`. `--yes` does NOT bypass the scanner
     (since v0.9.1).
6. **Build prompt** — wraps rules content in `<project_rules>...</project_rules>`
   XML; if `review.architecture` is on and an `architecture.json` is present,
   inserts an `<architecture_constraints>` block (see
   [Architecture-aware review](#architecture-aware-review)); appends the
   severity rubric, response-format contract, a language directive, and the diff.
7. **Cache lookup** — SHA-256 cache key over
   `diff + system_prompt + provider + model + lang + schema_version`.
   Hit replays the cached response; miss continues.
8. **Cost preflight** — estimates token cost; if it exceeds the
   configured `cost.warn_threshold_usd`, prompts (TTY) or aborts
   (non-TTY). Bypass with `--no-cost-check`. `--yes` does NOT
   bypass the preflight (since v0.9.1).
9. **Provider call** — sends the prompt; receives structured
   findings JSON (API providers) or pre-formatted plain text
   (CLI-tool-backed providers).
10. **Flaky pre-pass merge** (ADR-0022) — for API/mock providers, a
    deterministic static scan of the changed test files' added lines
    (see [Flaky-test detection](#flaky-test-detection)) is merged into
    the findings, skipping any line the model already flagged. Off via
    `--no-flaky` / `review.flaky: false`; inert for CLI-tool providers.
11. **Signal control** (ADR-0027) — baseline then inline suppression are
    applied as **true removals** (see [Signal control](#signal-control)):
    findings recorded in the user-private `.commitbrief/baseline.json`, and
    findings on a line carrying a `commitbrief-ignore` marker, are dropped
    before fail-on / render. Counts are reported, not silent.
12. **Render** — cards (default TTY), JSON, or markdown.
13. **Copy** (optional) — pushes findings to clipboard via OSC 52
    plus native tools.
14. **Fail-on** — if `--fail-on=<severity>` is set, exits non-zero
    when any finding meets or exceeds that severity.

## Flaky-test detection

A deterministic, provider-free pre-pass (ADR-0022) scans the **added lines of
changed test files** for high-precision flakiness anti-patterns and merges any
matches into the findings — so they render, count toward `--fail-on`, and
`--copy` like a model finding, but without a model call or any JSON-schema
change.

Detected today:

- **Hard-coded sleeps / fixed waits** (severity `medium`): `time.Sleep`,
  `Thread.sleep`, `Task.Delay`, `asyncio.sleep`, `*.waitForTimeout`, numeric
  `cy.wait(<n>)`, `usleep`, `sleep(<n>)`.
- **Unseeded randomness** (severity `low`): `Math.random`, Python `random.*`,
  Go `math/rand` globals (`rand.Intn`, …).
- **Brittle selectors** (severity `low`, JS/TS only): absolute/positional
  XPath (`//section[2]/button[1]`, `xpath=/…`, `By.xpath('//…')`,
  `.locator('//…')`), CSS `:nth-child` / `:nth-of-type`, Cypress `.eq(<n>)`,
  Playwright `.nth(<n>)`. Stable `data-testid` / role / attribute selectors are
  **not** flagged.
- **Over-mocking** (severity `low`): a single test function setting up more
  than five mock/stub statements (`jest.mock`/`spyOn`/`mock*Value`,
  `when(…).thenReturn`, `sinon.stub`, `patch(…)`/`MagicMock`,
  `gomock`/`.EXPECT()`, Mockery `shouldReceive`). The one finding anchors at
  the threshold-crossing setup; fixtures with two or three doubles are not
  flagged.
- **Time-dependent assertions** (severity `low`): a wall-clock read
  (`time.Now()`, `Date.now()`, `new Date()`, `datetime.now/utcnow`,
  `System.currentTimeMillis()`) used directly in an assertion instead of an
  injected clock. A clock used only for setup is not flagged.

Test files are detected by convention (`*_test.go`, `*.test.*` / `*.spec.*`,
`test_*.py` / `*_test.py`, `*Test(s).java` / `.cs`, `*_spec.rb`, `*Test.php`,
and `__tests__` / `tests` / `spec` / `e2e` / `cypress` directories). Finding
text is localized (en/tr).

On by default for API/mock providers. Disable per-run with `--no-flaky`, or
persistently with `review.flaky: false` (`config set review.flaky false`).
CLI-tool-backed plain-text providers are unaffected for now.

### Sandbox-rerun confirmation (opt-in)

The rules above *infer* flakiness from anti-patterns. **Sandbox-rerun** raises
confidence by actually **re-running a flagged test in isolation N times** and
classifying it by the observed pass/fail mix:

- **mixed** pass + fail → **confirmed flaky** (the finding is kept; its
  suggestion notes the empirical confirmation);
- **all fail** → a **real failure** — the test is genuinely red, so the note
  says so plainly; it is not quarantined as a flake;
- **all pass** → **transient / resolved** — the flake did not reproduce, so the
  finding is **demoted to `info`** and won't trip a commit-stage `--fail-on`.

Enable it with `--sandbox-rerun[=N]` (a bare `--sandbox-rerun` uses N=5;
`--sandbox-rerun=3` sets N) or persistently with `review.sandbox_rerun: <N>`
(`config set review.sandbox_rerun 5`; `0` = off, the default). Precedence:
`--sandbox-rerun` > `review.sandbox_rerun` > off.

The test runner itself is a **bound seam** — `func(ctx, testID) (passed bool,
err error)`. CommitBrief ships the rerun orchestration (the N-rerun loop, the
classification, and an early exit once a mixed result is proven) but binds no
language-specific runner yet, so the flag/config is reserved and is a
transparent **no-op** until a runner is wired. It is **off by default**, so
existing behaviour is unchanged.

## Architecture-aware review

CommitBrief can make a review **architecture-aware** by reading the
`architecture.json` produced by its sibling tool
[archlint](https://github.com/muhammetsafak/archlint) — a deterministic linter
for import-boundary rules. When the file is present, CommitBrief renders a
compact summary of its declared **layers** (sets of path prefixes) and their
**allowed / forbidden import edges** into the prompt as a distinct
`<architecture_constraints>` block. The reviewer can then flag a diff that
crosses a declared boundary — for example, an `import` that adds a `domain → db`
dependency the architecture forbids.

This is a strict **one-way read** of archlint's public config: CommitBrief never
lints the import graph itself and never enforces anything — archlint owns
enforcement (run `archlint check` in CI for the deterministic gate). CommitBrief
only *informs the LLM* so it can reason about the change.

### `architecture.json`

The minimal shape CommitBrief reads (other archlint keys such as `module` and
`aliases` are ignored):

```json
{
  "layers": {
    "domain": ["internal/domain"],
    "db":     ["internal/db"],
    "http":   ["internal/http"]
  },
  "rules": {
    "domain": [],
    "db":     ["domain"],
    "http":   ["domain", "db"]
  }
}
```

`layers` maps a layer name to its repo-relative path prefixes; `rules` maps a
layer to the layers it is **allowed** to import (`[]` = may import no other
layer; a same-layer import is always allowed). CommitBrief derives the forbidden
edges by complementing the allow-list against the declared layers, so the block
tells the model both what each layer may and must **not** import.

### Behavior

- **On by default** (`review.architecture: true`), but inert unless an
  `architecture.json` actually exists.
- The discovery path is the repo root by default; override it with
  `review.architecture_file` (relative to the repo root, or absolute) —
  e.g. `config set review.architecture_file config/architecture.json`.
- A **missing or malformed** file is a transparent no-op: the review proceeds
  exactly as if the feature were off (it never breaks a review). A path you set
  explicitly via `review.architecture_file` that doesn't exist is an error,
  so a typo surfaces instead of silently disabling the feature.
- Disable per-run with `--no-architecture`, or persistently with
  `review.architecture: false` (`config set review.architecture false`).
- The architecture block folds into the system prompt, so **editing
  `architecture.json` invalidates stale cached reviews** automatically; a repo
  without the file keeps a byte-identical cache key (no mass invalidation).
- Applies to the `review` (default) and `dry-run` paths. `dry-run` includes the
  block in its token/cost estimate so the estimate matches the real run.

The block summary is bounded in size (layers and edges are capped) to keep the
added token cost small.

## Signal control

Three layers cut repeat noise. `--min-severity` is **display-only** (it never
touches `--json` or `--fail-on`). The baseline and inline suppression are **true
removals**: a removed finding no longer counts toward `--fail-on`, no longer
appears in `--json findings[]`, and is hidden from the render. Neither is silent —
optional additive `meta.baselined` / `meta.suppressed` fields appear in `--json`
(the schema stays v1) and a one-line `N baselined · M suppressed` footer prints to
stderr.

### Baseline (`.commitbrief/baseline.json`, user-private)

On a brownfield repo, accept the current findings once:

```sh
commitbrief --staged --update-baseline   # writes fingerprints; does NOT filter this run
commitbrief --staged                      # later runs: only NEW findings remain
```

The baseline file is **per-developer and gitignored** — it is never committed, so
CI and a reviewer's gate apply no baseline and see every finding (it can't hide a
real bug from a senior). The stored fingerprint is
`sha256(File + Severity + normalize(Title))`, which is **resilient to line drift**
(a finding that moves up or down the file stays baselined) and ignores the
LLM-volatile description/snippet. Re-accept any time with `--update-baseline`;
ignore the baseline for one run with `--no-baseline`; disable persistently with
`review.baseline: false` (`config set review.baseline false`). A missing baseline
file is a transparent no-op.

> **Limit:** the same title twice in one file (same severity) collides into one
> fingerprint. The escape hatch is `--update-baseline`.

### Inline suppression (`commitbrief-ignore`)

Silence one finding with a visible, written reason — on the offending line or the
line directly above it:

```go
result := db.Query(userInput) // commitbrief-ignore[high]: parameterized below, false positive
```

- `commitbrief-ignore: <reason>` silences **any** finding on the line.
- `commitbrief-ignore[<severity>]: <reason>` silences **only that severity**.
- The comment prefix is irrelevant — `//`, `#`, `--`, `/* */` all work.

Markers are read from the **added** diff lines, so the suppression is part of the
change under review and a reviewer sees it in the diff. No config gate (always
active) — because it lives in committed, reviewer-visible source, it carries none
of the baseline's hide-vector risk.

## Inherited global flags

Every flag on [Global flags](Global-flags) applies. Most relevant:

- **Output**: `--json`, `--markdown`, `--output <file>`, `--copy`,
  `--compact`, `--verbose`/`-v`, `--quiet`/`-q`, `--color`.
- **Provider override**: `--provider <name>`, `--model <name>`,
  `--cli <claude|gemini>` (shorthand for `--provider <name>-cli`;
  mutually exclusive with `--provider` AND with `--json` /
  `--markdown` since CLI providers emit pre-formatted text).
- **Cache**: `--no-cache` to bypass.
- **Guards**: `--allow-secrets`, `--no-cost-check`, `--no-flaky`, `--sandbox-rerun[=N]`, `--no-architecture`, `--yes`.
- **CI gating**: `--fail-on=<critical|high|medium|low|info|any|none>`.
- **Display filter**: `--min-severity=<critical|high|medium|low|info>` hides lower-severity findings from the rendered output (not `--json`/`--fail-on`).
- **Signal control** (ADR-0027): `--update-baseline` / `--no-baseline` (and the `commitbrief-ignore` source marker) — see [Signal control](#signal-control). True removals (affect `--fail-on` and `--json`), unlike `--min-severity`.
- **Locale**: `--lang en|tr`.

## Suggest a commit message

`--suggest-commit` adds a second step after the review: a free-form
provider call that prints **one** Conventional Commit message for the
staged diff to stdout.

```sh
commitbrief --staged --suggest-commit
```

- **Read-only.** It suggests; you commit. CommitBrief never writes to git
  or the working tree (NG4).
- **Staged scope only.** Works with `--staged` or the default run;
  rejected with `--unstaged`, the `diff` subcommand, and with
  `--json` / `--markdown` / `--output` (the suggestion is plain stdout,
  not part of the structured/file output).
- **Any provider.** API providers return the message via the free-form
  path (no JSON contract for this call); CLI-tool-backed providers emit
  it directly.
- The message follows Conventional Commits (`type(scope): subject` + an
  optional body). The review's `COMMITBRIEF.md` rules are not applied to
  authoring — they govern critique only.
- The suggestion is a fresh call each run (not cached); the review itself
  still uses the cache. See [ADR-0015] in the project docs.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Review completed; no `--fail-on` threshold reached. |
| 1 | An error occurred (git failure, provider error, parse failure, guard abort, etc.) OR `--fail-on` threshold was reached. |

See [Exit codes](Exit-codes) for the precise `--fail-on` semantics.

## Examples

```sh
# Standard review of staged changes, default rendering.
commitbrief

# Working-tree review, plain markdown to a file.
commitbrief --unstaged --markdown --output review.md

# Pipe JSON into jq for tooling.
commitbrief --json | jq '.findings[] | select(.severity=="critical")'

# CI gate: exit non-zero on any high-or-worse finding.
commitbrief --staged --fail-on=high

# Restrict to a single subdirectory.
commitbrief --staged --dir cmd/server

# Override the configured provider for this one invocation.
commitbrief --provider gemini --model gemini-2.5-flash

# Use the locally-installed Claude Code CLI as the backend.
commitbrief --cli claude --staged
```

## See also

- [diff](Diff-command) — review arbitrary historic ranges.
- [Global flags](Global-flags) — every flag this command inherits.
- [Filtering](Filtering) — the full ignore + path-filter pipeline.
- [Exit codes](Exit-codes) — precise `--fail-on` semantics.
