> **This wiki is archived and no longer updated.** CommitBrief's documentation lives at
> [commitbrief.com/docs](https://commitbrief.com/docs/). For this topic, see
> **[CommitBrief documentation](https://commitbrief.com/docs/)**. The content below is kept for reference and may not match the
> current release.

---

# CommitBrief Wiki

[![Latest release](https://img.shields.io/github/v/release/CommitBrief/commitbrief?include_prereleases&sort=semver&label=release&color=2ea043)](https://github.com/CommitBrief/commitbrief/releases) [![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)](https://github.com/CommitBrief/commitbrief) [![Go](https://img.shields.io/github/go-mod/go-version/CommitBrief/commitbrief?label=go&color=00ADD8)](https://github.com/CommitBrief/commitbrief) [![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20macOS%20%7C%20Windows-informational)](https://github.com/CommitBrief/commitbrief/releases)

**Local, LLM-powered code review for your git diffs.** CommitBrief reviews
staged and unstaged changes, arbitrary `git diff` ranges, and GitHub pull
requests against your project's own rules — from the terminal, with the
provider of your choice.

> [!NOTE]
> This wiki documents only what ships in the binary. Every command, flag,
> and configuration key here was verified directly against the source.

## How it works

1. **Pick a scope** — staged/unstaged changes, a `diff` range, or a GitHub PR.
2. **CommitBrief builds the prompt** — your `COMMITBRIEF.md` rules plus the
   filtered diff, with secret and cost guards in front of every provider call.
3. **A provider reviews it** — Anthropic, OpenAI, Gemini, Ollama, or a host
   CLI (`claude` / `gemini`).
4. **You get structured findings** — severity-coded cards, JSON, or markdown,
   with optional `--fail-on` gating for CI.

## Quick reference

| I want to… | Run | Page |
|---|---|---|
| Install CommitBrief | `brew install CommitBrief/tap/commitbrief` | [Installation](Installation) |
| Configure a provider | `commitbrief setup` | [setup](Setup-command) |
| Review staged changes | `commitbrief` | [Review](Review-command) |
| Review the working tree | `commitbrief --unstaged` | [Review](Review-command) |
| Review a commit range | `commitbrief diff HEAD~3 HEAD` | [diff](Diff-command) |
| Review a GitHub PR | `commitbrief remote pr 123` | [remote pr](Remote-pr-command) |
| Summarize a range in plain language | `commitbrief summary main...develop` | [summary](Summary-command) |
| Generate a message and commit | `commitbrief commit` | [commit](Commit-command) |
| Preview without spending tokens | `commitbrief dry-run --staged` | [dry-run](Dry-run-command) |
| Gate CI on severity | `commitbrief --fail-on=high` | [Exit codes](Exit-codes) |
| Get machine-readable output | `commitbrief --json` | [Output formats](Output-formats) |
| Install a git hook | `commitbrief install-hook` | [install-hook](Install-hook-command) |
| Let an AI agent review before it submits | `commitbrief mcp` | [MCP server](MCP-server) |
| Gate a change against a policy budget | `commitbrief guard` | [Guard](Guard-command) |
| Find committed credentials | `commitbrief leaks` | [leaks](Leaks-command) |
| See which commits a filter selects | `commitbrief map` | [map](Map-command) |
| Diagnose a broken setup | `commitbrief doctor` | [doctor](Doctor-command) |
| Update to the latest version | `commitbrief upgrade` | [upgrade](Upgrade-command) |

## Getting started

- [Installation](Installation) — Homebrew, Scoop, `go install`, raw binaries.
- [Quick start](Quick-start) — fresh install to first review in three steps.
- [First-time setup](First-time-setup) — what `setup` writes, and where.

## Commands

**Reviewing**
- [Review (default command)](Review-command) — review staged / unstaged changes.
- [`diff`](Diff-command) — review any `git diff` range or commit.
- [`remote pr`](Remote-pr-command) — review a GitHub pull request end to end.

**Summarizing**
- [`summary`](Summary-command) — plain-language digest of a change set, grouped by area (read-only).

**Committing**
- [`commit`](Commit-command) — generate a commit message and run `git commit`.

**Setup & configuration**
- [`init`](Init-command) — scaffold `COMMITBRIEF.md` and `OUTPUT.md`.
- [`setup`](Setup-command) — interactive provider / model wizard.
- [`config`](Config-command) — get, set, and show config keys.
- [`providers`](Providers-command) — list, switch, and test providers.
- [`doctor`](Doctor-command) — health-check the whole pipeline.

**Integration**
- [`install-hook`](Install-hook-command) — wire CommitBrief into a git hook.
- [`mcp`](MCP-server) — run an MCP server so an AI agent/host can call CommitBrief as a review gate.
- [`guard`](Guard-command) — gate a review against a declarative `.commitbrief/policy.yml` (a per-severity budget, richer than `--fail-on`).

**Inspect (no tokens spent)**
- [`dry-run`](Dry-run-command) — show the resolved pipeline and cost estimate.
- [`leaks`](Leaks-command) — audit the working tree and git history for committed credentials; exits 1 on a hit, so it gates CI.
- [`map`](Map-command) — draw the commit graph, highlighting exactly which commits a filter selected; `--branches` for topology.
- [`list`](List-command) — full command / flag reference plus active config.

**Maintenance**
- [`compress`](Compress-command) — shrink `COMMITBRIEF.md` via the provider.
- [`cache`](Cache-command) — inspect and prune the review cache.
- [`upgrade`](Upgrade-command) — check GitHub Releases and install a newer CommitBrief, the right way for however you installed it.

## Configuration

- [Configuration files](Configuration-files) — the two-tier YAML and merge order.
- [Environment variables](Environment-variables) — keys and runtime overrides.
- [Global flags](Global-flags) — flags shared by every command.
- [Filtering](Filtering) — the three-layer ignore plus path-filter pipeline.

## Providers

- [Providers overview](Providers) — the nine review backends compared.
- [Anthropic](Provider-Anthropic)
- [OpenAI](Provider-OpenAI)
- [Google Gemini](Provider-Gemini)
- [DeepSeek / Mistral / Cohere](Provider-OpenAI-compatible) — OpenAI-compatible APIs.
- [Ollama (local)](Provider-Ollama)
- [`claude-cli` / `gemini-cli` / `codex-cli`](Provider-CLI-tools) — host-CLI-backed providers.

## Output

- [Output formats](Output-formats) — cards, JSON, markdown, clipboard.
- [`COMMITBRIEF.md`](COMMITBRIEF-md) — the review-rules system prompt.
- [`OUTPUT.md`](OUTPUT-md) — the local rendering template.
- [JSON schema v1](JSON-schema) — the locked `--json` contract.

## Operations

- [Cache behavior](Cache) — keys, location, TTL, and savings.
- [Secret scanner](Secret-scanner) — the pre-send credential guard.
- [Cost preflight](Cost-preflight) — token-cost estimation and thresholds.
- [Signal control](Review-command#signal-control) — baseline + inline `commitbrief-ignore` suppression to cut repeat noise.
- [Architecture-aware review](Review-command#architecture-aware-review) — feed archlint's `architecture.json` into the review so the LLM flags boundary-crossing imports.
- [`--fail-on` and exit codes](Exit-codes) — CI gating semantics.

## Reference

- [Severity levels](Severity) — what critical / high / medium / low / info mean.
- [Localization (en, tr)](Localization) — language selection and parity.
- [Troubleshooting](Troubleshooting) — common symptoms and fixes.
