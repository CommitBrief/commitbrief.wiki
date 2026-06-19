[Home](Home) / [Configuration](Home#configuration) / Filtering

# Filtering

CommitBrief applies three filter layers, in order, to decide which
files reach the LLM:

1. **Built-in ignore patterns** — hardcoded into the binary.
2. **`.commitbriefignore`** — repo-local gitignore-syntax overlay.
3. **`--file` / `--dir`** path filters from the command line.

Later layers can override earlier ones (negate patterns in
`.commitbriefignore`, narrow the path scope on the CLI).

## 1. Built-in patterns

Always applied, applied first. The pattern set is hardcoded in the
binary at `internal/ignore/builtin.go`. As of v1.0.0 the list is:

```
# Lock files
*.lock
package-lock.json
yarn.lock
pnpm-lock.yaml
Cargo.lock
Gemfile.lock
composer.lock
poetry.lock
Pipfile.lock
go.sum

# Vendored / third-party
vendor/**
node_modules/**
Pods/**
third_party/**

# Generated code
*.pb.go
*_pb2.py
*_pb2_grpc.py
*_generated.go
*.gen.go
*.gen.ts
*.gen.js

# Mocks
**/mocks/**
*_mock.go
*.mock.ts

# Build artifacts
dist/**
build/**
target/**
bin/**
out/**
coverage/**
coverage.out
*.test

# CommitBrief cache (avoid recursive review of cached entries)
.commitbrief/cache/**

# Editor / IDE detritus
.idea/**
.vscode/**
*.swp
*~
.DS_Store
Thumbs.db

# Minified / map files
*.min.js
*.min.css
*.map

# Binaries
*.png
*.jpg
*.jpeg
*.gif
*.ico
*.pdf
*.zip
*.tar.gz
*.tgz
```

These patterns exist for the obvious reasons: lock files churn but
have no review value, vendored code is not yours to review,
generated artefacts are noise, etc.

## 2. `.commitbriefignore`

Drop a `.commitbriefignore` file at the repo root for project-specific
rules. Gitignore syntax — `*` glob, `**` recursive, leading `!` to
re-include a previously-excluded path.

```gitignore
# Skip our migration files — they are reviewed in the PR description.
db/migrations/**

# But DO review the schema definition (re-include after the bulk exclude).
!db/migrations/schema.sql

# Exclude generated docs.
docs/api/generated/**
```

A `!` re-inclusion can also override a built-in pattern. If your
project genuinely needs review on, say, `vendor/`-style code that
is not actually vendored:

```gitignore
!vendor/**
```

That works because the built-in `vendor/**` runs first, but the
`.commitbriefignore` layer applies on top and can negate it.

## 3. `--file` / `--dir` path filters

Repeatable CLI flags. Applied **after** both ignore layers, so they
narrow whatever made it past steps 1 and 2.

```sh
# Review only these specific files (must already pass the ignore layers).
commitbrief --staged --file src/main.go --file src/util.go

# Review only files under these directories.
commitbrief --unstaged --dir database/seeder --dir app/Models

# Glob patterns: only Go files, anywhere in the diff.
commitbrief --staged --file '*.go'

# Anchored recursive glob: TypeScript anywhere under internal/.
commitbrief --staged --file 'internal/**/*.ts'

# A glob on --dir works the same way.
commitbrief --staged --dir 'app/**'
```

Behavior:

- A value with **no** glob metacharacter (`*`, `?`, `[`) keeps the
  original exact behavior:
  - `--file` matches a file path exactly (the diff's `b/` path
    relative to repo root, or the pre-rename path for a rename).
  - `--dir` matches any file whose path begins with the given
    directory plus a slash.
- A value **containing** `*`, `?`, or `[` is a **gitignore-style
  glob**:
  - A pattern with no slash matches the basename at any depth —
    `*.go` matches both `main.go` and `internal/cli/root.go`.
  - A pattern with a slash is anchored at the repo root —
    `internal/**/*.ts` matches `.ts` files under `internal/` only.
  - `**` crosses directories; a single `*` does not cross a `/`.
  - Character classes work: `[abc]*.go`.
  - A glob is also tested against a file's pre-rename path, so
    `--file 'legacy/*.go'` still catches a file moved out of
    `legacy/`.
- Both can be repeated. Multiple instances are union'd — a file
  matching any one of them is kept. They combine across kinds, so
  `--file foo.go --dir handlers/ --file '*.md'` keeps `foo.go`,
  everything under `handlers/`, and every Markdown file.
- **Use repeated flags, not commas.** The flag value is split on
  commas, so `--file '*.go,*.ts'` would be parsed as two patterns
  `*.go` and `*.ts` *only by accident of the comma split* — but a
  pattern that legitimately needs a comma would break. Always
  repeat the flag: `--file '*.go' --file '*.ts'`.
- An **invalid** glob (for example an unterminated `[`) is an
  error: the run stops before contacting any provider rather than
  silently filtering out everything.

## Inspection

Use `commitbrief dry-run` to see exactly how many files each layer
removes:

```
Files (input): 12
  built-in ignore filtered:        3
  .commitbriefignore net filtered: 1
  --file/--dir path filter:        2
Files (review): 6
```

See [Dry-run command](Dry-run-command) for the full report.

## Pre-send guards (not filters)

Two other layers run before the LLM call but are *not* filters in
the sense above:

- The **`.commitbrief/` guard** (ADR-0007) prompts/aborts on a diff
  that touches files under `.commitbrief/`. It does not silently
  remove them.
- The **secret scanner** looks for credential patterns and
  prompts/aborts but does not remove flagged lines.

See [Secret scanner](Secret-scanner) and
[Review command](Review-command) §"Pre-send guards" for details.

## See also

- [Dry-run command](Dry-run-command) — preview per-layer filter counts.
- [Global flags](Global-flags) — `--file` / `--dir` flag reference.
- [COMMITBRIEF.md](COMMITBRIEF-md) — semantic, LLM-side rules.
- [Review command](Review-command) — scopes that filters narrow.
