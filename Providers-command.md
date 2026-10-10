[Home](Home) / [Commands](Home#commands) / providers

# `commitbrief providers`

Non-destructive operations on the provider/model configuration. The
parent command does nothing on its own; use one of the three
subcommands.

```
commitbrief providers list
commitbrief providers use <name> [--local]
commitbrief providers test <name>
```

## `providers list`

Show every provider — registered in the binary plus any custom names
present in the merged config — alphabetically. An asterisk marks the
active provider; the model and API-key status (masked) are shown. A heading
line comes first and a hint line closes the output.

```
Configured providers (active marked with '*'):
* anthropic   model=claude-opus-5-5              key=sk-ant-…abcd
  gemini      model=gemini-3.8-flash             key=AIzaSyB…wxyz
  ollama      model=qwen2.5-coder:14b            key=http://localhost:11434
  openai      model=gpt-5.4-mini                  key=(not set)
Switch with 'commitbrief providers use <name>'; add a new key with 'commitbrief setup'.
```

The example is abbreviated; every registered provider (plus any custom config name) gets a row.

For Ollama (which needs no API key) the right column shows the
configured `base_url` instead. For all other providers the key is
masked to first 7 chars + dots + last 4 chars (`sk-ant-…abcd`).
Keys shorter than 12 characters are summarised as `(configured)` so
low-entropy strings never leak.

`list` reads but does not write.

## `providers use <name>`

Switch the active default provider. Takes one positional argument:
the provider name (must be a registered provider — `anthropic`,
`openai`, `gemini`, `ollama`, `deepseek`, `mistral`, `cohere`,
`claude-cli`, `gemini-cli`, `codex-cli`).

```sh
commitbrief providers use openai
```

> [!IMPORTANT]
> If the chosen provider has no API key (and is not `ollama`), `use`
> emits a warning but proceeds. The active selection still updates;
> the next review will fail at the credentials check if you have not
> run `setup` for that provider.

| Flag | Notes |
|------|-------|
| `--local` | Write to `<repo>/.commitbrief/config.yml` instead of the user-level file. |

`use` rewrites only the targeted file (user-level or repo-local) so
merged state from one scope does not promote to the other.

## `providers test <name>`

Ping a configured provider to verify the API key and reachability.
Reports the round-trip latency on success.

```sh
$ commitbrief providers test gemini
gemini: ok (412ms)
```

Failure surfaces the provider error and exits non-zero. The state
of `config.provider` is not changed.

`test` works for any registered provider — including `ollama` and
the CLI-tool-backed providers, which probe their respective
endpoints / binaries.

The ping inherits [`--timeout`](Global-flags#timeout), which bounds the
probe and raises the provider's own cap:

```sh
commitbrief --timeout 45s providers test ollama
```

## Provider names

The built-in registry includes:

- `anthropic`
- `openai`
- `gemini`
- `ollama`
- `deepseek`
- `mistral`
- `cohere`
- `claude-cli`
- `gemini-cli`
- `codex-cli`

See [Providers](Providers) for what each one needs and supports.

## See also

- [Providers](Providers) — what each provider needs and supports.
- [Setup command](Setup-command) — write API keys for a provider.
- [Configuration files](Configuration-files) — where the provider selection is stored.
- [Doctor command](Doctor-command) — diagnose provider reachability and credentials.

See also: [Providers](https://commitbrief.com/docs/1.x/providers/)
