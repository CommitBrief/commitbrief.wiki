[Home](Home) / [Providers](Home#providers) / OpenAI

# Provider: OpenAI

Direct HTTPS API integration with `api.openai.com`.

## Configuration

```yaml
provider: openai
providers:
  openai:
    api_key: sk-...
    model: gpt-5.4-mini
```

Equivalent CLI / env:

```sh
commitbrief config set provider openai
commitbrief config set providers.openai.api_key sk-...
commitbrief config set providers.openai.model gpt-5.4-mini

export OPENAI_API_KEY=sk-...
```

Get an API key from <https://platform.openai.com/>.

## Supported models

| Model ID | Default? |
|----------|----------|
| `gpt-5.4-mini` | ✓ |
| `gpt-5.5` | — |
| `gpt-5.5-pro` | — |
| `gpt-6-astra` | — |
| `gpt-6-sol` | — |
| `gpt-6-luna` | — |
| `gpt-4o` | — |
| `gpt-4o-mini` | — |
| `gpt-6.2-astra` | — |
| `gpt-6.2-sol` | — |
| `gpt-6.1-terra` | — |

The setup wizard offers the same list with list price and a "not
measured" quality label, and pressing Enter accepts the default
(`gpt-5.4-mini`). The OpenAI client uses strict structured-output
mode where supported.

`gpt-5.4-mini` has been measured on the 129-fixture review corpus
(three runs): recall 0.9259, false-positive rate 0.2929, cost $0.003674
per review at list rate. It fails the false-positive threshold (at most
0.10), so it does not pass. The other OpenAI models are not measured.

`gpt-5.5-pro` is served through OpenAI's **Responses API** rather
than Chat Completions (it is not offered on Chat Completions). The
call is synchronous and can take **several minutes** per review;
plan timeouts accordingly. `gpt-6-astra`, `gpt-6-sol`, and
`gpt-6-luna` are also Responses-API-only reasoning models. The
other models use Chat Completions, including the newer reasoning
models `gpt-6.2-astra`, `gpt-6.2-sol`, and `gpt-6.1-terra`.

## Pricing (per 1M tokens)

| Model | Input | Output | Cached input |
|-------|-------|--------|--------------|
| `gpt-5.4-mini` | $0.75 | $4.50 | $0.075 |
| `gpt-5.5` | $5.00 | $30.00 | $0.50 |
| `gpt-5.5-pro` | $30.00 | $180.00 | — |
| `gpt-6-astra` | $10.00 | $50.00 | $1.00 |
| `gpt-6-sol` | $2.00 | $10.00 | $0.20 |
| `gpt-6-luna` | $0.10 | $0.50 | $0.01 |
| `gpt-4o` | $2.50 | $10.00 | $1.25 |
| `gpt-4o-mini` | $0.15 | $0.60 | $0.075 |
| `gpt-6.2-astra` | $8.00 | $40.00 | $0.40 |
| `gpt-6.2-sol` | $2.00 | $10.00 | $0.10 |
| `gpt-6.1-terra` | $1.00 | $5.00 | $0.05 |

OpenAI applies automatic prompt-caching at ≥1024-token repeated
prefixes; cached tokens are reported under
`usage.prompt_tokens_details.cached_tokens` and shown in the
verbose footer.

`gpt-5.5` has tiered pricing — prompts above 272K input tokens
incur 2× input / 1.5× output for the whole session. The binary
snapshots the base (≤272K) tier, so the verbose cost footer may
under-report on very large inputs. `gpt-5.5-pro` offers no
cached-input discount.

Rates from <https://openai.com/api/pricing>; the binary's table is
in `internal/provider/openai/pricing.go`.

## Context window

| Model | Input tokens |
|-------|--------------|
| `gpt-5.4-mini` | 400,000 |
| `gpt-5.5` | 1,050,000 |
| `gpt-5.5-pro` | 1,050,000 |
| `gpt-6-astra` | 1,050,000 |
| `gpt-6-sol` | 1,050,000 |
| `gpt-6-luna` | 1,050,000 |
| `gpt-6.2-astra` | 1,050,000 |
| `gpt-6.2-sol` | 1,050,000 |
| `gpt-6.1-terra` | 1,050,000 |
| `gpt-4o` / `gpt-4o-mini` | 128,000 |

## Structured findings

OpenAI's strict JSON mode rejects optional properties, so the
required-vs-optional split for the v1 schema is enforced at the
provider boundary: `severity`, `file`, `line`, `title`,
`description`, and `suggestion` are required; `line_end`,
`language`, `snippet` are optional and prompt-driven.

## See also

- [Providers](Providers) — overview + comparison.
- [Cost preflight](Cost-preflight) — how the estimate is computed.
- [JSON schema](JSON-schema) — the v1 findings schema.

See also: [Providers](https://commitbrief.com/docs/1.x/providers/)
