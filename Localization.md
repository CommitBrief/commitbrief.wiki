[Home](Home) / [Reference](Home#reference) / Localization

# Localization

CommitBrief ships catalogs for two locales:

- `en` — English (default)
- `tr` — Türkçe

All other locale codes are silently coerced to `en` (since v0.9.2,
UC-09). The pre-v0.9.2 binary advertised 15 languages in its
`langNames` map but only shipped two real catalogs — the
intermediate codes (de/fr/es/…) fell through to English at i18n
load time, leaving the dry-run footer claiming "Lang: Deutsch"
while the actual output was in English. Now the surface matches
shipped reality.

## What localization affects

**Localized** (text goes through the catalog):

- CLI prompts ("Continue?", "Replace COMMITBRIEF.md?", …), including
  the Yes/No button labels on the interactive (TTY) confirm toggle.
- Progress messages ("Searching for changes…", "Thinking…").
- Doctor check labels and detail messages.
- Init / setup / providers / cache / config status lines.
- Error prefix ("Error:") and a fixed set of common error messages.

**Not localized** (intentionally English):

- The system prompt sent to the LLM ("review in <lang>" *is*
  translated into the requested locale, but the rule scaffolding
  itself is English).
- Tabular output (dry-run columns, compress savings table) —
  debug-grade output where English keeps column widths
  predictable.
- `%w` error wrappers wrapped from internal/Go packages.
- The JSON schema field names (`severity`, `file`, `line`, …).

The split is documented at the i18n source (`internal/i18n/messages.en.yml`)
and enforced by `TestKeyParity`: every key present in `en` must
also exist in `tr`. CI fails if the catalogs drift.

## Resolution order

Active locale is determined by the first non-empty source:

1. `--lang <code>` CLI flag.
2. Repo-local config (`<repo>/.commitbrief/config.yml` →
   `output.lang`).
3. Global config (`~/.commitbrief/config.yml` → `output.lang`).
4. `LANG` env var (first two letters; `tr_TR.UTF-8` → `tr`).
5. Built-in default: `en`.

The Resolution carries a `Source` field (`cli flag` / `repo config`
/ `global config` / `LANG env` / `default`) which surfaces in the
dry-run footer for attribution.

## Coercion (UC-09)

Whatever level resolves the active code, if it is not `en` or
`tr`, it is coerced to `en` while the `Source` is preserved:

| Input | Resolved code | Resolved name | Source preserved? |
|-------|---------------|---------------|-------------------|
| `--lang=tr` | `tr` | Türkçe | ✓ |
| `--lang=de` | `en` (coerced) | English | ✓ (still `cli flag`) |
| `output.lang: fr` | `en` (coerced) | English | ✓ (`global config`) |
| `LANG=es_ES.UTF-8`, no config | `en` (coerced) | English | ✓ (`LANG env`) |
| (nothing set) | `en` | English | `default` |

The coercion is silent. No warning is emitted. Rationale: a
developer laptop with `LANG=de_DE.UTF-8` is a legitimate setup,
and a loud warning on every invocation would be noise.

## Helpers

- `lang.CoerceCLIFlag(raw string) Resolution` — public helper that
  applies the same coercion as the config-file path. Used by the
  CLI layer to route `--lang` through the same UC-09 logic.

## i18n keys

The catalog is YAML, one key per line, dotted prefixes for
grouping. Example slice:

```yaml
guard.warning_header: "⚠  This review includes changes under .commitbrief/:"
guard.prompt: "   Continue?"
common.yes_short: "y"
common.yes_long: "yes"
common.prompt_yn: "[y/N]"
common.affirmative: "Yes"
common.negative: "No"
init.wrote: "Wrote %s"
init.skipped: "Skipped %s (already exists; pass --force to overwrite)"
```

`common.yes_short` / `common.yes_long` / `common.prompt_yn` are
catalog-driven so a Turkish session's **line-based fallback** prompts
with `[e/H]` and accepts both `y/yes` (EN) and `e/evet` (TR) as
affirmative answers. `common.affirmative` / `common.negative` are the
Title-cased button labels on the **interactive** (TTY) Yes/No toggle
— Turkish renders `Evet` / `Hayır`.

## Dead-key check

`make i18n-check` (and the CI workflow's `i18n-deadkey-check` job)
fails on any catalog key that has no Go source reference. Catches
stale strings during refactors.

## Adding a new locale

Not currently a user-facing operation. A new locale requires:

1. New `messages.<code>.yml` in `internal/i18n/` with every key
   from `messages.en.yml` translated.
2. New entry in `internal/lang/locale.go::langNames`.
3. `TestKeyParity` re-runs (catches missed keys).

Locale additions are tracked as roadmap items; this is a v1.x
contribution path, not a runtime option.

## See also

- [Configuration files](Configuration-files) — `output.lang` field.
- [Environment variables](Environment-variables) — `LANG` env var.
- [Global flags](Global-flags) — `--lang` flag.
