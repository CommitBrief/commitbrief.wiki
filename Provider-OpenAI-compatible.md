> **This wiki is archived and no longer updated.** CommitBrief's documentation lives at
> [commitbrief.com/docs](https://commitbrief.com/docs/). For this topic, see
> **[Providers](https://commitbrief.com/docs/1.x/providers/)**. The content below is kept for reference and may not match the
> current release.

---

[Home](Home) / [Providers](Home#providers) / OpenAI-compatible (DeepSeek, Mistral, Cohere)

# Providers: `deepseek`, `mistral`, `cohere`

These three providers talk to OpenAI-compatible Chat Completions
endpoints, so CommitBrief drives them through the same `openai-go` SDK it
uses for OpenAI — just pointed at a different base URL. **No extra
dependency** is pulled in for them.

| Provider | Default base URL | API key env | Default model | Other models |
|----------|------------------|-------------|---------------|--------------|
| `deepseek` | `https://api.deepseek.com` | `DEEPSEEK_API_KEY` | `deepseek-chat` | `deepseek-reasoner` |
| `mistral` | `https://api.mistral.ai/v1` | `MISTRAL_API_KEY` | `mistral-large-latest` | `mistral-small-latest`, `codestral-latest` |
| `cohere` | `https://api.cohere.ai/compatibility/v1` | `COHERE_API_KEY` | `command-r-plus` | `command-r`, `command-a-03-2025` |

## Setup

```sh
commitbrief setup            # pick DeepSeek / Mistral / Cohere + enter the key
# or set the key in config / via the env var, then:
commitbrief providers use deepseek
commitbrief --provider mistral --staged
```

The API key can come from config (`providers.<name>.api_key`) or the
matching environment variable above.

## Structured output

Unlike the OpenAI provider, these do **not** send a `response_format`
JSON-schema directive — their strict-JSON support varies by provider and
model. The findings JSON shape comes from the system prompt's contract,
and the [salvage → repair-retry → degrade](Output-formats) pipeline
(ADR-0031) handles output that doesn't parse — fenced JSON is salvaged
with no retry, a real parse failure gets one repair-oriented retry, and
only then does it fall back to rendering the raw text — exactly the way
Ollama works. In practice capable models follow the prompt; smaller ones
may degrade to plain-text output.

## Pricing

Per-1M-token rates are hard-coded snapshots (`internal/provider/<name>/pricing.go`)
and shown in the `--verbose` footer. Refresh them when a provider changes
prices. No automatic prompt-cache discount is assumed for Mistral/Cohere;
DeepSeek's cache-hit rate is listed but may not be reported through the
compatibility usage payload.

## See also

- [Providers](Providers) — all backends + capability comparison.
- [OpenAI](Provider-OpenAI) — the native OpenAI provider (uses strict `response_format`).
- [Output formats](Output-formats) — structured findings vs graceful degrade.
