[Home](Home) / [Output](Home#output) / JSON schema v1

# JSON schema v1

The schema emitted by `commitbrief --json`. Locked at v1.0.0; v1.x
will not change the documented shape.

## Top-level

```json
{
  "schema": 1,
  "content": "",
  "findings": [ /* see below */ ],
  "summary": {},
  "meta": { /* see below */ }
}
```

| Field | Type | Notes |
|-------|------|-------|
| `schema` | int | Always `1`. Consumers must refuse if higher than expected. |
| `content` | string | Empty on the happy path. Populated only when the LLM produced unparseable output and the pipeline degraded to plain text. |
| `findings` | array | Zero or more findings (see below). Empty array means "no issues". |
| `summary` | object | Reserved for a future LLM-authored prose summary. Always `{}` in v1. |
| `meta` | object | Provider / model / lang / token / cost / latency block (see below). |

## Finding

```json
{
  "severity": "high",
  "file": "internal/auth/login.go",
  "line": 42,
  "line_end": 47,
  "rule_id": "correctness.nil-deref",
  "fingerprint": "5b1e0c9a7d3f48e2a6c1b9d04f7e3a28c5d6b1f09e4a7c2d8b3f6a1e0c9d7b45",
  "title": "Missing nil check on session token",
  "description": "If session is nil here ...",
  "suggestion": "Add `if session == nil { return ErrUnauthenticated }` before line 42.",
  "language": "go",
  "snippet": "+ if user.Authenticate(req.Token) ..."
}
```

| Field | Type | Required? | Notes |
|-------|------|-----------|-------|
| `severity` | string | required | One of `critical`, `high`, `medium`, `low`, `info`. |
| `file` | string | required | Repo-relative file path. |
| `line` | int | required | 1-indexed line number in the FILE. |
| `line_end` | int | optional | Closed range end; omit (or set ≤ `line`) for single-line findings. |
| `rule_id` | string | optional | Requires v1.19.0 or later. The finding's class from the closed [rule list](Rule-taxonomy). |
| `fingerprint` | string | optional | Requires v1.19.0 or later. SHA-256 of file, `rule_id` and enclosing symbol; ignores title, severity and line. Computed by the CLI, never by the model. Omitted on `leaks` findings. |
| `title` | string | required | Short heading. |
| `description` | string | required | Multi-sentence explanation of the problem. |
| `suggestion` | string | required (since v0.9.0) | The "what should change" prose. |
| `language` | string | optional | Language hint for syntax-highlighting the snippet. |
| `snippet` | string | optional | Per-line `+`/`-`/` ` prefixed mini-diff illustrating the change. |

> [!IMPORTANT]
> Consumers MUST ignore unknown fields. New optional fields are allowed
> within v1.x.

## Meta

```json
{
  "provider": "anthropic",
  "model": "claude-opus-5-5",
  "lang": "en",
  "usage": {
    "input_tokens": 2105,
    "output_tokens": 526,
    "cached_input_tokens": 0
  },
  "cost_usd": 0.0834,
  "latency_ms": 4231,
  "cached": false,
  "timestamp": "2026-05-27T18:29:13Z",
  "baselined": 3,
  "suppressed": 1,
  "retry_count": 1,
  "degrade_reason": "prose",
  "filtered_commits": 12
}
```

| Field | Type | Notes |
|-------|------|-------|
| `provider` | string | Resolved provider name. |
| `model` | string | Resolved model identifier. |
| `lang` | string | Active locale (`en` or `tr`). |
| `usage.input_tokens` | int | Prompt tokens billed by the provider. |
| `usage.output_tokens` | int | Completion tokens. |
| `usage.cached_input_tokens` | int | Cached prompt tokens (Anthropic ephemeral / OpenAI automatic cache). |
| `cost_usd` | float | Dollar cost computed from the provider's pricing table. Zero for Ollama / CLI-tool-backed providers. |
| `latency_ms` | int64 | Round-trip latency in milliseconds. Zero on a local cache hit. |
| `cached` | bool | `true` when the entry was served from the local response cache (no provider call). |
| `timestamp` | string (RFC 3339) | When the review completed (or was cached). |
| `baselined` | int | **Optional**. Present only when non-zero: findings removed because their fingerprint is in the user-private `.commitbrief/baseline.json`. Removed findings are gone from `findings[]`; this is the count. |
| `suppressed` | int | **Optional**. Present only when non-zero: findings removed by an inline `commitbrief-ignore` marker. |
| `retry_count` | int | **Optional**. Present only when a repair retry ran: number of repair retries issued on this live review (`1`). Live-call-only — omitted on a cache hit. |
| `degrade_reason` | string | **Optional**. Present only when the review degraded to markdown-fallback: one of `empty`, `prose`, `malformed-json`, `schema`, `retry-error`. A cache replay of a degraded response carries it too (Requires v1.21.0 or later). |
| `filtered_commits` | int | **Optional**. Present only when the commit filters (`--author`, `--committer`, `--start-date`, `--end-date`, `--text`) selected a commit set: how many commits' patches were concatenated into the reviewed diff. Unlike `baselined`/`suppressed` this describes what went **into** the review, not what was removed from `findings[]`. Omitted on a staged/unstaged/range review. |
| `walk_truncated` | bool | **Optional**. `leaks` only. Present (`true`) only when the commit walk hit its 10000-commit ceiling, so older history was not scanned (Requires v1.21.0 or later). |
| `truncated` | bool | **Optional**. `leaks` only. Present (`true`) only when `--max-commits` cut the selected history short, so the oldest commits were not scanned. A larger `--max-commits` lifts it; it is independent of `walk_truncated` (Requires v1.21.1 or later). |

## Degraded output

When the LLM produced unparseable JSON (and the repair-oriented retry
also failed), the schema still validates but degrades:

- `findings` is `[]` (empty array, type preserved).
- `content` carries the raw LLM response so downstream tools can
  inspect what came back.
- A `warning: LLM produced malformed JSON; falling back to plain-text
  view.` is emitted on stderr.

## Versioning policy

| Change | Policy |
|--------|--------|
| Add a new optional field (in `meta`, `summary`, or `Finding`) | Allowed in v1.x; not a schema bump. |
| Add a new key in `summary` | Allowed; `summary` is explicitly designed to grow. |
| Rename, remove, or change the type of a documented field | Breaking — requires `schema: 2`. |

## See also

- [Output formats](Output-formats) — how `--json` slots into the
  output system.
- [Severity](Severity) — severity ordering and meaning.
- [Exit codes](Exit-codes) — how `--fail-on` maps severities to
  exit codes.

See also: [Output formats](https://commitbrief.com/docs/1.x/output-formats/)
