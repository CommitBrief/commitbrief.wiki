[Home](Home) / [Providers](Home#providers) / Gemini

# Provider: Google Gemini

Direct HTTPS API integration with
`generativelanguage.googleapis.com`.

## Configuration

```yaml
provider: gemini
providers:
  gemini:
    api_key: AIza...
    model: gemini-2.5-pro
```

Equivalent CLI / env:

```sh
commitbrief config set provider gemini
commitbrief config set providers.gemini.api_key AIza...
commitbrief config set providers.gemini.model gemini-2.5-flash

export GEMINI_API_KEY=AIza...
```

Get an API key from <https://aistudio.google.com/>.

## Supported models

| Model ID | Default? | Context window |
|----------|----------|----------------|
| `gemini-2.5-pro` | ✓ | 2,000,000 tokens |
| `gemini-2.5-flash` | — | 1,000,000 tokens |
| `gemini-1.5-flash` | — | 1,000,000 tokens |

Gemini has the largest free-tier context windows of any supported
provider — useful for reviews of very large diffs that would not
fit elsewhere.

## Pricing (per 1M tokens, paid tier)

| Model | Input | Output | Cached input |
|-------|-------|--------|--------------|
| `gemini-2.5-pro` | $1.25 | $10.00 | $0.31 |
| `gemini-2.5-flash` | $0.30 | $2.50 | $0.075 |
| `gemini-1.5-flash` | $0.075 | $0.30 | $0.01875 |

Gemini's context-caching API is separate from inline prompt caching
and is not currently wired into the CommitBrief integration; the
cached-input rate is tracked for accurate reporting when it is.

Rates from <https://ai.google.dev/gemini-api/docs/pricing>; the
binary's table is in `internal/provider/gemini/pricing.go`.

## Max output tokens

The SDK takes `int32` for max-output-tokens; CommitBrief bounds the
request to `[1, math.MaxInt32]` with a default of 4096 so a
malformed config never wraps to a negative number (UC-115 in
v1.0.0-rc.1 security audit).

## Structured findings

The Gemini client uses `ResponseSchema` to constrain the model to
the v1 findings JSON shape. Same retry-once-then-degrade behavior
as the other API providers.

## See also

- [Providers](Providers) — overview + comparison.
- [Cost preflight](Cost-preflight) — how the estimate is computed.
- [JSON schema](JSON-schema) — the v1 findings schema.
