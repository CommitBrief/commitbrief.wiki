[Home](Home) / [Providers](Home#providers) / CLI tools

# Provider: `claude-cli`, `gemini-cli`, and `codex-cli`

CLI-tool-backed providers reuse the user's locally-installed
Claude Code (`claude`), Gemini CLI (`gemini`), or Codex CLI (`codex`)
as the review backend. CommitBrief invokes the binary as a subprocess
and streams its stdout back to the user. No HTTPS calls from CommitBrief
itself — your existing subscription handles auth and billing.

The review block is bracketed at the top and bottom with a
`--------------------` rule — the same 20-hyphen separator the prompt
uses between findings — so the whole block reads as one fenced unit
when pasted into chat or piped to a file. The edge rules are added by
CommitBrief; findings in the middle are separated by the model.

## When to use

- You already have a Claude Code or Gemini CLI subscription and
  want to avoid managing a second API key.
- You want to pay through your existing subscription instead of
  per-token API costs.
- You are happy with the host CLI's response shape (markdown-ish
  prose) and do not need structured findings.

## Limitations

- No structured findings → no severity gating, no `--fail-on`,
  no `--copy` of findings.
- `--json` / `--markdown` are **mutually exclusive** with `--cli` at
  the cobra level — passing both is rejected upfront (UC-07).
- `--output <file>` works since v0.9.2 (UC-07): the plain-text
  emit path now routes through the same `openOutput` helper the
  structured renderers use.
- The cost preflight short-circuits (zero pricing). The
  `cost.warn_threshold_usd` config field has no effect.

## Configuration

```yaml
provider: claude-cli      # or gemini-cli / codex-cli
providers:
  claude-cli:
    model: ""             # ignored — Claude Code manages its own selection
  gemini-cli:
    model: ""
  codex-cli:
    model: ""
```

No API key field is needed; the host CLI manages auth.

## Invoking

The dedicated shorthand:

```sh
commitbrief --cli claude --staged
commitbrief --cli gemini --staged
commitbrief --cli codex --staged
```

Equivalent to:

```sh
commitbrief --provider claude-cli --staged
commitbrief --provider gemini-cli --staged
commitbrief --provider codex-cli --staged
```

## Binary detection

- `claude-cli` → expects `claude` on PATH (Anthropic's Claude Code).
- `gemini-cli` → expects `gemini` on PATH (Google's Gemini CLI).
- `codex-cli` → expects `codex` on PATH (OpenAI's Codex CLI).

`commitbrief doctor` runs a per-provider connection ping that
includes resolving the binary path and invoking
`<binary> --version`. A missing binary surfaces as a Warn in the
doctor table.

## Invocation shape

Both providers wrap a single `Spec` from the `clireview` package:

| Field | Anthropic (claude-cli) | Gemini (gemini-cli) | OpenAI (codex-cli) |
|-------|------------------------|---------------------|--------------------|
| Binary | `claude` | `gemini` | `codex` |
| Prompt transport | stdin (`-p -`) — UC-24 since v0.9.2 | argv (`-p <prompt>`) | argv (`exec <prompt>`) |
| Response format | `--output-format text` | (default plain text) | `exec --sandbox read-only --skip-git-repo-check` (headless, read-only) |
| Version probe | `claude --version` | `gemini --version` | `codex --version` |
| Per-call timeout | 5 minutes | 5 minutes | 5 minutes |

> **codex-cli note:** Codex is an *agentic* CLI, so it is driven via its
> non-interactive `codex exec` subcommand with a `--sandbox read-only`
> pin — a review must never let it modify the working tree. Its final
> message streams through verbatim like the other CLI providers. The exact
> `exec` flags are validated against a live `codex` binary under
> `make test-live`; if your Codex CLI version differs, the one-shot
> invocation lives in `internal/provider/codex-cli/codex_cli.go`.

The combined system+user prompt is built the same way as for API
providers (system message wraps `<project_rules>` XML, user message
contains the diff). The two halves are joined with `\n\n` and sent
as a single prompt.

## Why stdin for claude-cli (UC-24)

Mid-to-large diffs combined with rules content frequently exceed
the platform `ARG_MAX` limit (~128 KB on Linux/macOS) when the
prompt is embedded in argv. Past that ceiling the subprocess
exits with `argument list too long` instead of running. claude-cli
switched to stdin transport in v0.9.2 (`claude -p -` reads the
prompt from stdin) and the limit is gone.

gemini-cli stays on argv until upstream documents a reliable stdin
shorthand. For huge diffs, prefer claude-cli or one of the API
providers.

## DefaultModel caching (UC-23, since v0.9.2)

`DefaultModel()` for CLI providers shells out to `<binary>
--version` so cached entries can invalidate across host-CLI
upgrades. The result is memoised per-Backend with `sync.Once` and
the probe runs under a 5-second timeout — a hung host CLI cannot
stall the review pipeline.

## Pricing in the verbose footer

Both providers return `provider.Pricing{}` (all zero). The verbose
footer shows token counts but `—` for the dollar amount, since
you are paying through the host subscription, not per-token to us.

## See also

- [Providers](Providers) — overview + capability comparison.
- [Doctor command](Doctor-command) — provider connection pings.
- [Output formats](Output-formats) — plain-text vs structured rendering.
