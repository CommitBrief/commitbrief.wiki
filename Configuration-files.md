[Home](Home) / [Configuration](Home#configuration) / Configuration files

# Configuration files

CommitBrief uses a two-tier YAML configuration with field-level
merge.

## Files

| Tier | Path | Notes |
|------|------|-------|
| User-level | `~/.commitbrief/config.yml` | Defaults that apply everywhere. |
| Repo-local | `<repo-root>/.commitbrief/config.yml` | Per-repo overrides. Gitignored — auto-added on first write. |

Either file may be absent; `config.Default()` fills in a
reasonable skeleton when both are missing.

The user-level path can be overridden via the `COMMITBRIEF_CONFIG`
environment variable — see [Environment variables](Environment-variables).

## Merge order (lowest → highest priority)

1. `config.Default()` skeleton (built into the binary).
2. User-level YAML (`~/.commitbrief/config.yml`).
3. Repo-local YAML (`<repo>/.commitbrief/config.yml`).
4. Environment variables (see
   [Environment variables](Environment-variables)).
5. CLI flag overrides (`--provider`, `--model`, `--lang`).

Higher entries override lower ones on a **field-by-field** basis,
not whole-file replacement. So a repo-local
`providers.openai.model: gpt-5.5` overrides only that field,
not the user-level Anthropic key.

## YAML schema

```yaml
version: 1                                   # schema version (currently 1)
provider: anthropic                          # active provider name
providers:                                   # per-provider settings
  anthropic:
    api_key: sk-ant-...                      # secret; never logged
    model: claude-opus-5-5
  openai:
    api_key: sk-...
    model: gpt-5.5
    pricing:                                 # optional: override built-in $/1M rates
      gpt-5.5:
        input_per_1m: 5.00
        output_per_1m: 30.00                 # omitted/zero fields keep the built-in value
        cached_input_per_1m: 0.50
  deepseek: { api_key: sk-... }              # + mistral, cohere — see [Providers](Providers)
  openai-compatible:                         # base_url and model are required
    base_url: http://localhost:8000/v1
    model: my-model
    api_key_env: LOCAL_LLM_KEY               # optional
    context_window: 32768                    # optional
  gemini:
    api_key: AIza...
    model: gemini-3.1-pro-preview
  ollama:
    base_url: http://localhost:11434         # no api_key for Ollama
    model: qwen2.5-coder:14b
  claude-cli:                                # uses local `claude` binary
    model: ""                                # ignored; CLI manages its own
  gemini-cli:                                # uses local `gemini` binary
    model: ""
  codex-cli:                                 # uses local `codex` binary
    model: ""
output:
  lang: en                                   # AI output language: any recognized code (e.g. tr, fr); the CLI interface itself localizes for en | tr only
  stream: true                               # currently unused but reserved
  color: auto                                # auto | always | never (overridden by --color)
cache:
  enabled: true                              # false skips cache lookups + writes entirely
  ttl_days: 7                                # entry expiry; 0 falls back to DefaultTTL = 7 days
  max_size_mb: 0                             # on-disk cap; 0 = unlimited; >0 evicts oldest entries past the cap
guard:
  secret_scan: true                          # false disables the credential scanner
  token_preflight: false                      # opt-in: confirm/abort when the prompt overflows the model's context window
  injection_scan: true                        # warn (never abort) if a non-default COMMITBRIEF.md/OUTPUT.md has injection phrasing
  secret_patterns:                            # additive user credential regexes; built-ins always run
    - name: "Internal Service Token"
      regex: 'INT-[0-9]{10}'
cost:
  warn_threshold_usd: 0.50                   # prompt-or-abort if estimated cost > threshold; <=0 disables
command:
  default: ""                                # args for a bare `commitbrief`; empty = --staged (e.g. "--unstaged --cli gemini")
commit:
  type: plain                                # default --type for `commitbrief commit`
  generate: 1                                # default --generate (alternatives to offer)
review:
  baseline: true                             # signal-control baseline: hide findings accepted in .commitbrief/baseline.json; --no-baseline / --update-baseline override per-run
  flaky: true                                # deterministic flaky-test detector pre-pass; --no-flaky overrides per-run
  sandbox_rerun: 0                            # opt-in sandbox-rerun confirmation: re-run a flagged test N times in isolation; 0 = off; --sandbox-rerun[=N] overrides per-run
  sandbox_command: []                         # the rerun executor: argv list (NOT a shell string), e.g. ["go", "test", "-run", "^{{.Test}}$", "./..."]; requires sandbox_rerun > 0 too (double opt-in, either alone is a no-op); hand-edit only, `config set` rejects this key; never runs on `mcp`/`guard`; test-name resolution is Go-only
  architecture: true                         # architecture-aware review: read architecture.json into the prompt; --no-architecture overrides per-run
  architecture_file: ""                      # override the architecture.json discovery path (relative to repo root, or absolute); empty = auto-discover
  timeout: ""                                # bound the whole run AND raise the provider's own cap: "10m", "90s", or "600" (seconds); empty/"0" = keep the built-ins; --timeout overrides per-run
```

> [!NOTE]
> `cache.max_size_mb` returned as a real key in **v1.3.0** (size-bounded
> eviction). It was removed in v0.9.1 as dead config; the v1.3.0 key is
> read on the Put path. `0` (the default) keeps the cache unlimited.

## Per-field reference

| Dotted path | Type | Default | Notes |
|------------|------|---------|-------|
| `version` | int | `1` | Schema version. Currently always 1; bumped on a breaking schema change. |
| `provider` | string | `anthropic` | Active provider. Must match a registered provider name. |
| `providers.<name>.api_key` | string | (empty) | Provider API key. Not used by `ollama`, `claude-cli`, `gemini-cli`, `codex-cli`. |
| `providers.<name>.model` | string | (empty) | Provider-specific model. Empty → use provider's `DefaultModel()`. |
| `providers.<name>.base_url` | string | (filled by defaults for `anthropic` `https://api.anthropic.com`, `openai` `https://api.openai.com/v1`, `ollama` `http://localhost:11434`; empty otherwise) | Override the API endpoint. Used by `ollama` and the OpenAI-compatible providers. |
| `providers.<name>.api_key_env` | string | (empty) | Requires v1.19.0 or later. Environment variable holding the key. Wins over `api_key`; set but empty is an error. Inert for the `*-cli` providers. |
| `providers.<name>.context_window` | int | (built-in) | Requires v1.19.0 or later. Token window for the preflight; without it `openai-compatible` skips the preflight. |
| `providers.<name>.pricing.<model>.input_per_1m` | float | (built-in) | Override the input rate ($/1M tokens) for one model. Zero/omitted → built-in snapshot. Affects cost preflight, verbose footer, cached cost. |
| `providers.<name>.pricing.<model>.output_per_1m` | float | (built-in) | Override the output rate ($/1M tokens). |
| `providers.<name>.pricing.<model>.cached_input_per_1m` | float | (built-in) | Override the cached-input rate ($/1M tokens). |
| `output.lang` | string | `en` | AI **output** language (any recognized language, e.g. `en`/`tr`/`fr`/`de`). The CLI **interface** localizes only for `en`/`tr`, else English. Chain `--lang`→repo→user→English; invalid/empty falls through. `config set` validates. |
| `output.stream` | bool | `true` | Currently reserved; not used at runtime. |
| `output.color` | string | `auto` | `auto` / `always` / `never`. The `--color` flag overrides this. |
| `cache.enabled` | bool | `true` | `false` skips both cache reads and writes for the entire run. |
| `cache.ttl_days` | int | `7` | Entry expiry in days. Cannot be negative. `0` → `cache.DefaultTTL` (7 days). |
| `cache.max_size_mb` | int | `0` | On-disk cache cap in MiB. Cannot be negative. `0` = unlimited. When `>0`, each write that pushes the cache past the cap evicts the oldest entries first (the just-written entry is never evicted). Inspect with `cache stats` / `cache inspect`. |
| `guard.secret_scan` | bool | `true` | `false` disables the pre-send credential scanner entirely (master switch for both built-in and user patterns). |
| `guard.token_preflight` | bool | `false` | Opt-in. When `true`, a review whose estimated prompt (chars/4 heuristic) exceeds the provider's context window prompts for confirmation on a TTY, or aborts non-interactively, before the paid call — instead of a raw provider 400. Off by default so a heuristic false positive never blocks an unguarded review. |
| `guard.secret_patterns` | list of `{name, regex}` | `[]` | **Additive** user credential regexes layered on top of the built-in eight. Built-ins always run and cannot be disabled here — use `secret_scan: false` for that. On a name collision the built-in wins. Each `regex` is a Go `regexp` (RE2) expression; an invalid one aborts the review before any provider call, naming the offending pattern. As with the built-ins, only line numbers + pattern names are ever reported, never the matched text. `commitbrief config get guard.secret_patterns` lists the configured names; `config set` is rejected (edit the YAML directly, like `providers.*.pricing.*`). |
| `guard.injection_scan` | bool | `true` | When `true`, a **non-default** `COMMITBRIEF.md` / `OUTPUT.md` is scanned for prompt-injection phrasing ("ignore previous instructions", "you are now", "system prompt", etc., case-insensitive). On a hit the CLI prints a **warning** to stderr (file + line numbers) and continues — it never aborts, because it's your own file. Defense-in-depth visibility next to the passive `<project_rules>` immutability wrap. The embedded default rules are trusted and skipped. Set `false` to silence the warning. |
| `cost.warn_threshold_usd` | float | `0.50` | Cost ceiling above which the preflight prompts (TTY) or aborts (non-TTY). `0` or negative disables. |
| `command.default` | string | `""` | Argument string applied to a **bare** `commitbrief` (no args) — e.g. `--unstaged --cli gemini`. Bypassed the moment any flag/subcommand is passed. Empty = built-in `--staged`. Whitespace-split; no shell quoting. |
| `commit.type` | string | `plain` | Default `--type` for [`commitbrief commit`](Commit-command). One of `plain`, `conventional`, `conventional+body`, `gitmoji`, `subject+body`. Overridden by the `--type` flag. |
| `commit.generate` | int | `1` | Default `--generate` for `commitbrief commit` — how many message alternatives to offer (1–10). Overridden by the `--generate` flag. |
| `review.baseline` | bool | `true` | Honor the user-private signal-control baseline (`.commitbrief/baseline.json`): findings accepted there are removed from the result. `--no-baseline` ignores it for one run; `--update-baseline` rewrites it from the current findings. Precedence: flag, then this key, then the built-in `true`. |
| `review.flaky` | bool | `true` | Run the deterministic flaky-test detector pre-pass for API/mock providers. `false` disables it; the `--no-flaky` flag overrides per-run. See [Review](Review-command#flaky-test-detection). |
| `review.sandbox_rerun` | int | `0` | Opt-in sandbox-rerun confirmation: re-run a flagged test N times in isolation. `0` = off. Only takes effect together with a non-empty `review.sandbox_command` below (double opt-in) — this key alone is a no-op. `--sandbox-rerun[=N]` overrides per-run. See [Review](Review-command#sandbox-rerun-confirmation-opt-in). |
| `review.sandbox_command` | list of strings | `[]` | The sandbox-rerun executor: a **list of argv elements, not a shell string**, each a Go `text/template` over `{{.File}}`/`{{.Line}}`/`{{.Test}}`, run with no shell via `exec.CommandContext`. Requires `review.sandbox_rerun` > 0 too. **Hand-edit only** — `config set review.sandbox_command` is rejected, same treatment as `guard.secret_patterns`. Runs against the working tree, not the staged snapshot. Never runs on `commitbrief mcp` or `commitbrief guard`. Test-name resolution is **Go-only** — non-Go files skip the rerun (stderr warning) and keep their bare static finding. See [Review](Review-command#sandbox-rerun-confirmation-opt-in). |
| `review.architecture` | bool | `true` | Architecture-aware review: when an `architecture.json` (archlint's config) is present, inject a summary of its layers + import-boundary rules into the prompt so the LLM can flag boundary-crossing imports. One-way read; missing/malformed file = no-op. `false` disables it; `--no-architecture` overrides per-run. See [Architecture-aware review](Review-command#architecture-aware-review). |
| `review.architecture_file` | string | `""` | Override the `architecture.json` discovery path (relative to the repo root, or absolute). Empty = auto-discover `architecture.json` at the repo root. A configured-but-missing path is an error. |
| `review.timeout` | string | `""` | Bound the **whole command run** and raise the provider's own ceiling (CLI-tool providers 5m, ollama 5m, Anthropic SDK 10m) — a context deadline alone can only shorten a run. A Go duration (`"10m"`, `"90s"`, `"1h30m"`) or a bare whole number of seconds (`"600"`). Empty or `"0"` keeps every built-in. `--timeout` overrides per-run, and `--timeout 0` cancels this key for one run. Validated on write, so `config set review.timeout ten-minutes` is rejected rather than breaking every later run. See [Global flags](Global-flags#timeout). |

## Unknown keys

A key in `config.yml` with no matching field above is a **hard load error** by default —
loading fails before a review, `doctor`, or any other command runs:

```
config: ~/.commitbrief/config.yml: unknown key "guard.secret_patterns[0].regexp" (allowed: name, regex); did you mean "regex"?
```

The message names the file, the exact dotted path, the allowed siblings at that level,
and — when one is close enough to be a plausible typo — a "did you mean" suggestion.

- **`x-` exemption, top level only.** A root key that exists purely to hold a YAML anchor
  for `<<:` merging is exempt when prefixed `x-` (the docker-compose/OpenAPI convention):

  ```yaml
  x-defaults: &defaults { ttl_days: 3 }
  cache: { <<: *defaults, enabled: true }
  ```

  The same prefix **inside** a known section (e.g. `guard.x-foo`) is still rejected — it's
  far more likely a typo there than a real anchor holder.
- **`providers.<name>` and `providers.<name>.pricing.<model>` are free-form** — any name
  is accepted at those two levels (`providers.notaprovider: {...}` loads cleanly); only
  the fields nested *inside* them (`api_key`, `model`, `base_url`, `pricing`,
  `input_per_1m`, …) are validated.
- **`--ignore-unknown-config`** (global flag) downgrades this from a hard error to a
  warning for one run — the key still has no effect, and every ignored key is still
  named on stderr, even under `--quiet`. See [Global flags](Global-flags#configuration).
- **Scope: this only covers *reading* a config file.** `commitbrief config set <key>
  <value>` runs a completely separate check on the **key you're setting** (a fixed,
  per-section argument validator, not the reflection-based one above) that
  `--ignore-unknown-config` does **not** affect — see [`config
  set`](Config-command#config-set-key-value) for that error shape.

## Editing the files

Three options:

1. **Interactive**: `commitbrief setup` (rewrites the provider/model
   block for one provider; non-destructive for others).
2. **Programmatic**: `commitbrief config set <key> <value>` — see
   [Config command](Config-command).
3. **Hand-edit** the YAML files directly. Hand-edits are loaded
   atomically on the next CLI invocation; no daemon to restart.

## File modes and permissions

- `~/.commitbrief/config.yml` is written `0600` (owner read/write).
  The directory is `0700`.
- `<repo>/.commitbrief/config.yml` is written `0600`. The
  `.commitbrief/` directory is `0700`. The repo's `.gitignore` is
  updated to include `.commitbrief/` if not already present.

API keys are masked when printed by `commitbrief config show` and
`commitbrief providers list`; they never appear in logs.

## See also

- [Environment variables](Environment-variables) — env overrides and precedence.
- [Global flags](Global-flags) — flags that override config.
- [Config command](Config-command) — read and set config keys.
- [Providers](Providers) — per-provider settings reference.

See also: [Configuration](https://commitbrief.com/docs/1.x/configuration/)
