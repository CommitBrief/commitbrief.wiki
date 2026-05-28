# CommitBrief Wiki

User guide for [CommitBrief](https://github.com/CommitBrief/commitbrief),
the local LLM-powered code-review CLI for git diffs.

This wiki documents only what ships in the binary. Every command,
flag, and configuration key here was verified directly against the
source.

## Pages

### Getting started
- [Installation](Installation)
- [Quick start](Quick-start)
- [First-time setup](First-time-setup)

### Commands
- [Review (default command)](Review-command)
- [`init`](Init-command)
- [`setup`](Setup-command)
- [`providers`](Providers-command)
- [`config`](Config-command)
- [`doctor`](Doctor-command)
- [`install-hook`](Install-hook-command)
- [`compress`](Compress-command)
- [`cache`](Cache-command)
- [`diff`](Diff-command)
- [`remote pr`](Remote-pr-command)
- [`dry-run`](Dry-run-command)
- [`list`](List-command)

### Configuration
- [Configuration files](Configuration-files)
- [Environment variables](Environment-variables)
- [Global flags](Global-flags)
- [Filtering: ignore + path filters](Filtering)

### Providers
- [Providers overview](Providers)
- [Anthropic](Provider-Anthropic)
- [OpenAI](Provider-OpenAI)
- [Google Gemini](Provider-Gemini)
- [Ollama (local)](Provider-Ollama)
- [`claude-cli` / `gemini-cli`](Provider-CLI-tools)

### Output
- [Output formats](Output-formats)
- [`COMMITBRIEF.md` (review rules)](COMMITBRIEF-md)
- [`OUTPUT.md` (output template)](OUTPUT-md)
- [JSON schema v1](JSON-schema)

### Operations
- [Cache behavior](Cache)
- [Secret scanner](Secret-scanner)
- [Cost preflight](Cost-preflight)
- [`--fail-on` and exit codes](Exit-codes)

### Reference
- [Severity levels](Severity)
- [Localization (en, tr)](Localization)
- [Troubleshooting](Troubleshooting)
