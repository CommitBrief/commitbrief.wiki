[Home](Home) / [Providers](Home#providers) / Anthropic

# Provider: Anthropic

Direct HTTPS API integration with `api.anthropic.com`.

## Configuration

```yaml
provider: anthropic
providers:
  anthropic:
    api_key: sk-ant-...
    model: claude-opus-5-5
```

Equivalent CLI / env:

```sh
commitbrief config set provider anthropic
commitbrief config set providers.anthropic.api_key sk-ant-...
commitbrief config set providers.anthropic.model claude-opus-5-5

# Or via env:
export ANTHROPIC_API_KEY=sk-ant-...
```

Get an API key from <https://console.anthropic.com/>.

## Supported models

The static list registered by the binary:

| Model ID | Default? | Notes |
|----------|----------|-------|
| `claude-opus-5-5` | ✓ | Current flagship; 1M-token context. Thinks by default — see cost note below. |
| `claude-sonnet-5` | — | Mid-tier; 1M-token context. |
| `claude-fable-5-1` | — | 1M-token context. |
| `claude-fable-5-2` | — | 1M-token context. Thinks by default. |
| `claude-sonnet-5-5` | — | Newest mid-tier; 1M-token context. Thinks by default. |
| `claude-haiku-5-5` | — | Fastest, cheapest; 1M-token context. Thinks by default. |
| `claude-opus-4-8` | — | Previous flagship; 1M-token context. |
| `claude-sonnet-4-6` | — | Previous mid-tier; 1M-token context. |
| `claude-haiku-4-5-20251001` | — | Previous fast tier. |

The setup wizard offers all nine with list price and a "not
measured" quality label — no model here carries a quality claim,
Anthropic's or CommitBrief's. Any model name accepted by the
Anthropic Messages API works at runtime — the static list is just
for the wizard's pick-list. Pressing Enter on the picker accepts
the default (`claude-opus-5-5`).

`claude-opus-5-5` became the default in v1.18.0, replacing
`claude-opus-4-8`; pin the old model explicitly to keep the old
behavior.

## Pricing (per 1M tokens)

Snapshot from the binary's pricing table:

| Model | Input | Output | Cached input |
|-------|-------|--------|--------------|
| `claude-opus-5-5` | $4.00 | $20.00 | $0.20 |
| `claude-sonnet-5` | $2.00 | $10.00 | $0.20 |
| `claude-fable-5-1` | $10.00 | $50.00 | $0.25 |
| `claude-fable-5-2` | $8.00 | $40.00 | $0.20 |
| `claude-sonnet-5-5` | $2.00 | $10.00 | $0.10 |
| `claude-haiku-5-5` | $0.10 | $0.50 | $0.01 |
| `claude-opus-4-8` | $5.00 | $25.00 | $0.50 |
| `claude-sonnet-4-6` | $3.00 | $15.00 | $0.30 |
| `claude-haiku-4-5-20251001` | $1.00 | $5.00 | $0.10 |

`claude-haiku-5-5` has a second rate card for prompts above 100K
input tokens ($0.50 input / $2.50 output); only the base card is
snapshotted, so the verbose cost footer may under-report on very
large inputs.

The cost preflight (`cost.warn_threshold_usd`) uses these figures
plus an output-token heuristic to estimate per-review spend before
firing. `claude-opus-5-5` thinks by default and the estimate does
not count thinking tokens, so the billed amount can run higher than
the preflight estimate — in the worst case (output at the
16,000-token ceiling plus one JSON repair retry) a single review
can reach roughly $0.88 without the cost warning appearing.

Rates are updated when Anthropic changes them; check
`internal/provider/anthropic/pricing.go` against
<https://www.anthropic.com/pricing> if accuracy matters.

## Context window

| Model | Context window |
|-------|----------------|
| `claude-opus-5-5` | 1,000,000 tokens |
| `claude-sonnet-5` | 1,000,000 tokens |
| `claude-fable-5-1` | 1,000,000 tokens |
| `claude-fable-5-2` | 1,000,000 tokens |
| `claude-sonnet-5-5` | 1,000,000 tokens |
| `claude-haiku-5-5` | 1,000,000 tokens |
| `claude-opus-4-8` | 1,000,000 tokens |
| `claude-sonnet-4-6` | 1,000,000 tokens |
| `claude-haiku-4-5-20251001` | 200,000 tokens |

Reported by the provider for `dry-run` and the cost preflight's
"will this fit?" check.

## Prompt caching

CommitBrief uses Anthropic's ephemeral prompt-caching (5-minute
TTL) to cut repeated-input cost ~10×. The cache happens on
Anthropic's side; CommitBrief sends the system-prompt section
marked for caching. Cache hits show in the verbose footer's
Tokens line as `(provider cached: N)`.

## Structured findings

The Anthropic integration uses a tool-call to get
structured JSON back (forced via `tool_choice` for most models;
`claude-opus-5-5`, `claude-fable-5-1`, `claude-fable-5-2` and
`claude-sonnet-5-5` reject a forced tool choice, so they use `tool_choice: auto` and the model calls the tool voluntarily), then parses against the v1 schema. If the
first attempt produces unparseable JSON, one retry fires with a
nudge to produce strict JSON. A second failure falls back to
markdown rendering and prints a `warning: LLM produced malformed
JSON; falling back to plain-text view.`

## See also

- [Providers](Providers) — overview + comparison.
- [Cost preflight](Cost-preflight) — how the estimate is computed.
- [JSON schema](JSON-schema) — the v1 findings schema.

See also: [Providers](https://commitbrief.com/docs/1.x/providers/)
