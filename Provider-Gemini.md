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
    model: gemini-3.8-flash
```

Equivalent CLI / env:

```sh
commitbrief config set provider gemini
commitbrief config set providers.gemini.api_key AIza...
commitbrief config set providers.gemini.model gemini-3.8-flash

export GEMINI_API_KEY=AIza...
```

Get an API key from <https://aistudio.google.com/>.

## Supported models

| Model ID | Default? | Context window |
|----------|----------|----------------|
| `gemini-3.8-flash` | ✓ | 1,000,000 tokens |
| `gemini-3.5-flash` | — | 1,000,000 tokens |
| `gemini-3.5-flash-lite` | — | 1,000,000 tokens |
| `gemini-3.1-pro-preview` | — | 1,000,000 tokens |
| `gemini-3.1-flash-lite` | — | 1,000,000 tokens |
| `gemini-4-carbon` | — | 1,000,000 tokens |
| `gemini-4-neon` | — | 1,000,000 tokens |
| `gemini-4-hydrogen` | — | 1,000,000 tokens |

The Gemini 4 family is not labelled Pro/Flash/Lite: `gemini-4-carbon`
is the strongest reasoning model, `gemini-4-neon` sits between it and
`gemini-4-hydrogen` (the upgrade target for `gemini-3.1-pro-preview`),
and `gemini-4-hydrogen` is the fast, cost-efficient Flash-class model.
All three think by default. Google has deprecated `gemini-3.5-flash`
and routes it to `gemini-3.6-flash`; it stays in the list so existing
configs keep their pricing row.

`gemini-3.8-flash` became the default in v1.18.0, replacing
`gemini-3.5-flash`; pin the old model explicitly to keep the old
behavior. It was picked by list price under an interim rule (the
cheapest model in the vendor's current mid tier whose typical-diff
estimate stays under the default `cost.warn_threshold_usd`), not by
a quality measurement.

`gemini-3.8-flash` has since been measured on the 129-fixture review
corpus (three runs): recall 0.9731, false-positive rate 0.0303, cost
$0.006407 per review at list rate, which includes thinking tokens. It
passes all three quality thresholds. The other Gemini models are not
measured.

`gemini-3.1-pro-preview` is a **preview** model — the public pricing
page lists the Pro tier only under that ID. The model constant will
be updated to the stable ID once Google promotes it. The 1M context
window is the documented Gemini 3.x baseline; exact per-model limits
for these preview models were not broken out in the model docs at
integration time, so 1M is used as the safe floor for the
over-context guard.

## Pricing (per 1M tokens, paid "Standard" tier)

| Model | Input | Output | Cached input |
|-------|-------|--------|--------------|
| `gemini-3.8-flash` | $0.75 | $3.75 | $0.075 |
| `gemini-3.5-flash` | $1.50 | $9.00 | $0.15 |
| `gemini-3.5-flash-lite` | $0.30 | $2.50 | $0.03 |
| `gemini-3.1-pro-preview` | $2.00 | $12.00 | $0.20 |
| `gemini-3.1-flash-lite` | $0.25 | $1.50 | $0.025 |
| `gemini-4-carbon` | $4.00 | $20.00 | $0.20 |
| `gemini-4-neon` | $3.00 | $15.00 | $0.15 |
| `gemini-4-hydrogen` | $1.50 | $7.50 | $0.075 |

`gemini-3.1-pro-preview` has tiered pricing — requests above 200K
input tokens are billed at $4 input / $18 output for the whole
session. The binary snapshots the ≤200K base tier, so the verbose
cost footer may under-report on very large inputs.

`gemini-4-carbon` is snapshotted at the rate Google lists from
2026-12-01; its introductory $2 / $10 / $0.10 rate ends 2026-11-30.

The cached-input rate above is the officially published "Context
caching" read price for each model, not an approximation. Gemini's
context-caching API is separate from inline prompt caching and is
not currently wired into the CommitBrief integration.

Rates from <https://ai.google.dev/gemini-api/docs/pricing>; the
binary's table is in `internal/provider/gemini/pricing.go`.

## Max output tokens

The SDK takes `int32` for max-output-tokens; CommitBrief bounds the
request to the model's output limit — `[1, 65536]`, or `[1, 32768]`
for `gemini-4-carbon` (the limit the API reports) — so a malformed config
never wraps to a negative number (UC-115 in v1.0.0-rc.1 security audit)
and an oversized one is capped. The default is
16384 for the thinking models (`gemini-3.8-flash`, `gemini-3.5-flash`,
`gemini-3.1-pro-preview`, and the three Gemini 4 models), whose thought tokens share that budget, and
4096 for the Lite models; an explicit `max_tokens` always wins. Thought
tokens are counted as output tokens in cost figures. If a response
comes back empty at the token limit, the client doubles the limit and
retries once, never above the model's output limit; both calls' usage is added to the cost.

## Structured findings

The Gemini client uses `ResponseSchema` to constrain the model to
the v1 findings JSON shape. Same retry-once-then-degrade behavior
as the other API providers.

## See also

- [Providers](Providers) — overview + comparison.
- [Cost preflight](Cost-preflight) — how the estimate is computed.
- [JSON schema](JSON-schema) — the v1 findings schema.

See also: [Providers](https://commitbrief.com/docs/1.x/providers/)
