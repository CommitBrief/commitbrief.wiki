[Home](Home) / [Providers](Home#providers) / Ollama

# Provider: Ollama (local)

Talks to a locally-running [Ollama](https://ollama.com/) instance.

> [!NOTE]
> No API key, no per-token cost — but you supply the GPU/CPU time.

## Configuration

```yaml
provider: ollama
providers:
  ollama:
    base_url: http://localhost:11434
    model: qwen2.5-coder:14b
```

Equivalent CLI / env:

```sh
commitbrief config set provider ollama
commitbrief config set providers.ollama.base_url http://localhost:11434
commitbrief config set providers.ollama.model qwen2.5-coder:14b

# Or via env (sets base_url only — model still needs config/wizard):
export OLLAMA_HOST=http://localhost:11434
```

## Requirements

- [Ollama](https://ollama.com/download) installed and running.
- At least one model pulled — `ollama pull qwen2.5-coder:14b` etc.
- The configured `base_url` reachable from the machine running
  `commitbrief`. The default `http://localhost:11434` works for a
  local Ollama install.

## Request timeout

Each request is capped at **5 minutes** by the HTTP client — a hard
whole-request ceiling, not a connect timeout. A large model on modest
hardware, or a big diff, can outlast it. Raise it with
[`--timeout`](Global-flags#timeout), which replaces the cap rather than
just bounding the run:

```sh
commitbrief --staged --timeout 30m         # one run
commitbrief config set review.timeout 30m  # every run
```

## Model discovery

The setup wizard queries `<base_url>/api/tags` to list models you
have pulled, then offers them as a pick-list. If discovery fails
(Ollama not running, wrong URL, network issue), the wizard falls
back to a free-text input — you can type any model identifier and
it is stored verbatim.

## Pricing

`provider.Pricing{}` — all zero. The cost preflight
short-circuits and the verbose footer prints no cost line. The token counts are still reported.

## Context window

Ollama does not expose the context window over `/api/chat`, so CommitBrief
uses a small built-in map (`qwen2.5-coder:14b` and `:7b` 32,768;
`llama3.3:latest` and `llama3.2:latest` 128,000) and falls back to 8,192 tokens
for any other model. If you raise `num_ctx` in a Modelfile the real ceiling can
be larger than what CommitBrief assumes.

## Structured findings

CommitBrief calls Ollama's native `/api/chat` endpoint with
`format: json`, plus a prompt-side JSON contract. Reliability depends on the model — a
small instruct model may produce malformed JSON more often than
the API providers, in which case the recovery ladder kicks in: valid JSON wrapped in ` ```json ` fences is salvaged
with no retry, a genuine parse failure triggers one repair-oriented
retry, and only a second failure degrades (a `warning: LLM produced
malformed JSON; falling back to plain-text view.` on stderr).

## See also

- [Providers](Providers) — overview.
- [Configuration files](Configuration-files) — full YAML schema.

See also: [Providers](https://commitbrief.com/docs/1.x/providers/)
