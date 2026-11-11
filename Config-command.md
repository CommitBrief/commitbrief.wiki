[Home](Home) / [Commands](Home#commands) / config

# `commitbrief config`

Read or write individual configuration values without hand-editing
YAML. Three subcommands:

```
commitbrief config show
commitbrief config get <key>
commitbrief config set <key> <value> [--local] [--literal]
```

## `config show`

Prints the merged effective configuration as YAML to stdout, with
API keys masked. The output is the *result* of layering global +
repo-local + environment variables in the canonical order; it does
not necessarily match what is on disk in any single file.

```sh
$ commitbrief config show
version: 1
provider: anthropic
providers:
  anthropic:
    api_key: sk-ant-…abcd
    model: claude-opus-5-5
  ...
```

## `config get <key>`

Print a single value addressed by dotted path. Takes one positional
argument. Exits non-zero on unknown keys.

Examples (all valid):

```sh
commitbrief config get provider
commitbrief config get providers.anthropic.model
commitbrief config get output.lang
commitbrief config get cache.ttl_days
commitbrief config get cache.max_size_mb
commitbrief config get command.default
commitbrief config get guard.secret_scan
commitbrief config get cost.warn_threshold_usd
```

The known dotted paths are listed under [Configuration files](Configuration-files).

## `config set <key> <value>`

Write a single value with type coercion and validation. Takes two
positional arguments: the dotted-path key and the new value.

```sh
commitbrief config set provider openai
commitbrief config set providers.anthropic.api_key sk-ant-xxxx
commitbrief config set providers.gemini.model gemini-3.8-flash
commitbrief config set output.lang tr
commitbrief config set cache.ttl_days 14
commitbrief config set cache.max_size_mb 50
commitbrief config set cache.enabled false
# command.default's value starts with `-`, so pass `--` first (or just
# edit config.yml directly — often easier for a string of flags):
commitbrief config set -- command.default "--unstaged --cli gemini"
commitbrief config set guard.secret_scan true
commitbrief config set cost.warn_threshold_usd 2.5
```

**Reading the value from stdin.** A value of `-` is read from standard
input, so a secret such as an API key never appears in the process
arguments (where `ps` would show it):

```sh
printf '%s' "$ANTHROPIC_API_KEY" | commitbrief config set providers.anthropic.api_key -
```

One trailing newline is removed and the value is limited to 64 KiB. An
empty stdin is rejected, and so is a terminal on stdin — use
[`commitbrief setup`](Setup-command) for interactive entry. A validation
error never repeats a value that came from stdin. To store a literal
`-`, add `--literal`.

**Booleans** accept `true|false`, `yes|no`, `1|0`, `on|off`.

**Numeric** fields validate range (e.g. `cache.ttl_days` and
`cache.max_size_mb` cannot be negative). An invalid value surfaces the
validation error and does not modify the file.

> [!NOTE]
> `cache.max_size_mb` returned as a real key in **v1.3.0** (size-bounded
> eviction; `0` = unlimited). It had been removed in v0.9.1 as dead
> config; the v1.3.0 key is read on the Put path. Unknown keys still
> error, e.g. `config: unknown field "bogus" in cache (allowed: enabled,
> ttl_days, max_size_mb)`. This is a **separate, fixed check on the key
> you're setting** — it always rejects an unrecognized key/field
> regardless of `--ignore-unknown-config`, which only affects *reading*
> the target file's existing content (a different check, with a
> different error shape — see [Configuration files](Configuration-files#unknown-keys)).

| Flag | Notes |
|------|-------|
| `--local` | Write to `<repo>/.commitbrief/config.yml`. Requires being inside a git repo. |
| `--literal` | Store a value of `-` as-is instead of reading it from stdin. |

`set` operates on the on-disk file directly so merged-in state from
one scope does not promote to another. First-time writes start from
a `config.Default()` skeleton; on an existing file, `set` patches only
the one key it was asked to change — comments, key order, YAML
anchors/aliases, and any key the schema doesn't recognize all survive
untouched. Before this, a write decoded the whole file into the typed
config and re-marshalled it, which silently reset every field the
file didn't mention to its zero value (`guard.secret_scan: false`
among them) — see the CHANGELOG if you ran `config set` or `providers
use` against a partial config file on an older version.

## Examples

```sh
# Inspect everything that's currently in effect.
commitbrief config show

# Lower the cost-preflight threshold to 10 cents.
commitbrief config set cost.warn_threshold_usd 0.10

# Turn the secret scanner off for a repo where it false-positives.
commitbrief config set --local guard.secret_scan false

# Switch model for the active provider.
commitbrief config set providers.anthropic.model claude-sonnet-4-6
```

## See also

- [Configuration files](Configuration-files) — the full YAML schema.
- [Setup command](Setup-command) — the interactive wizard that
  writes the same keys.
- [Providers command](Providers-command) — convenience commands for
  the provider/model subset.

See also: [Configuration](https://commitbrief.com/docs/1.x/configuration/)
