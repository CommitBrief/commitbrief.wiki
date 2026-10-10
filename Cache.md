[Home](Home) / [Operations](Home#operations) / Cache behavior

# Cache

CommitBrief caches LLM responses on disk so re-running a review on
an unchanged diff is essentially free.

## Location

`<repo-root>/.commitbrief/cache/`

One JSON file per cached review. The cache is per-repo —
`commitbrief cache clear` in one repo does not touch another
repo's cache. `.commitbrief/` is added to the repo's `.gitignore`
automatically, both by `commitbrief setup --local` and on the first
successful cache write.

## Cache key

SHA-256 over the concatenation:

```
diff_text :: system_prompt :: provider_name : model : lang_code : schema_version
```

A `:ctx` suffix is appended for `--with-context` runs and a `:mode:<m>` suffix
for non-review modes such as `commit`, so those never collide with a plain review.

Change any one input and you get a fresh review. In practice:

- Editing the diff (staging more files, amending the commit, etc.)
  → key changes.
- Editing `COMMITBRIEF.md` → key changes (system prompt differs).
- Switching providers (`--provider gemini`) → key changes.
- Switching models (`--model gpt-5.4-mini`) → key changes.
- Switching locale (`--lang tr`) → key changes.
- Bumping the cache `schema_version` constant in a future release
  → all entries invalidate.

## Entry format

JSON document per file:

```json
{
  "version": 1,
  "created_at": "2026-05-27T18:29:13Z",
  "ttl": 604800,
  "key": {
    "diff_hash": "sha256:abc123...",
    "system_prompt_hash": "sha256:def456...",
    "provider": "anthropic",
    "model": "claude-opus-5-5",
    "lang": "en"
  },
  "result": {
    "content": "<LLM response>",
    "format": "json",
    "tokens": {
      "input": 2105,
      "output": 526,
      "cached": 0
    }
  }
}
```

`key.diff_hash` and `key.system_prompt_hash` are real SHA-256
digests over their respective inputs (since v1.0.0-rc.1 / UC-26 —
pre-v1.0 the diff hash stored the first 16 chars of the composite
cache key, and the system-prompt hash was empty).

`result.format` is one of:

| Value | Meaning |
|-------|---------|
| `json` | Happy path — `content` is the structured findings JSON. |
| `markdown-fallback` | LLM produced unparseable JSON twice; `content` is the raw markdown that was rendered as fallback. |
| `plain-text` | CLI-tool-backed provider (claude-cli / gemini-cli / codex-cli); `content` is the host CLI's verbatim output. |

## Atomic writes

Entries are written via temp file + atomic rename, so an
interrupted write (CtrlC mid-review) never leaves a half-written
cache file behind. Corrupt entries (JSON unmarshal fails) are
silently dropped on next read.

## TTL

| Source | Value |
|--------|-------|
| `cache.ttl_days` config | Whatever you set, in days. |
| Default | 7 days. |
| Hardcoded fallback (`cache.DefaultTTL`) | 7 days. |

An entry whose `created_at + ttl < now()` is treated as a miss; it
is not auto-deleted on miss (cleanup is `commitbrief cache prune`'s
job). `cache.ttl_days: 0` falls back to `DefaultTTL = 7 days`.

## Size-bounded eviction

`cache.max_size_mb` (int, default `0` = unlimited) bounds the on-disk
cache. When set `>0`, every cache write that pushes the directory over
the cap evicts the oldest entries (by `created_at`, mtime fallback)
oldest-first until the total fits. The entry just written is never
evicted, so a single entry larger than the cap survives over-budget.
This is automatic; `commitbrief cache prune` remains the manual,
window-based alternative. Inspect current usage with `commitbrief cache
stats` and a single entry with `commitbrief cache inspect <key>`.

## Disable the cache entirely

`cache.enabled: false` in config skips both reads and writes. No
cache directory is created, no Get/Put calls fire. Useful for CI
runners with read-only filesystems or for users who explicitly
want a fresh review every time.

Per-invocation: `--no-cache` flag.

## Cache-hit reporting

On a hit, the verbose footer shows `Saved: $X` (the cost figure
that *would* have been spent) and tokens are marked as
`(local cache hit)`. The pipeline still rebuilds the prompt (so
the `dry-run` cache-key matches) but skips the provider call.

## Management commands

```sh
# Wipe everything for this repo.
commitbrief cache clear

# Bounded cleanup with defaults (an entry survives only if it is among the newest 500 AND no older than 7 days).
commitbrief cache prune

# Trim aggressively.
commitbrief cache prune --keep-last 100 --older-than 1d

# Per-provider/model scope.
commitbrief cache prune --provider anthropic --model claude-opus-5-5
```

See [Cache command](Cache-command) for the full flag reference.

## What the cache does NOT capture

- Cards/markdown rendering output. Only the LLM response is
  cached; the renderer runs every time. Switching `--markdown`
  on a cached review still works.
- Provider latency. The cached entry remembers it for the verbose
  footer, but the next invocation reports `0ms` if a cache hit.
- Per-invocation flags that do not contribute to the key:
  `--verbose`, `--copy`, `--output`, `--compact`, `--quiet`,
  `--fail-on`. All applied on top of the cached findings.

## Schema migration

The cache schema is internal to CommitBrief, separate from the
public JSON output schema. A future cache-format bump invalidates
all existing entries (the `version` field is checked on read). No
user action needed; the next review writes fresh entries.

## See also

- [Cache command](Cache-command) — `clear` / `prune` flag reference.
- [Configuration files](Configuration-files) — `cache.*` config keys.
- [Cost preflight](Cost-preflight) — cache hits skip the cost check.

See also: [Safety, cost, and cache](https://commitbrief.com/docs/1.x/safety-and-cost/)
