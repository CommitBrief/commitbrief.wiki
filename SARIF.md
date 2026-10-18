[Home](Home) / [Output](Home#output) / SARIF

# SARIF output

`--sarif` writes a SARIF 2.1.0 log for GitHub Code Scanning and other SARIF
consumers. Requires v1.19.0 or later. It is a local flag on the root review and
on [`diff`](Diff-command) only.

```sh
commitbrief diff origin/main...HEAD --sarif -o commitbrief.sarif
```

Upload with `github/codeql-action/upload-sarif` (permissions `security-events:
write`, plus `actions: read` on private repositories). Use a distinct `category`
so the results do not replace another tool's.

## What a result carries

| SARIF field | Value |
|-------------|-------|
| `ruleId`, `ruleIndex` | The finding's [rule id](Rule-taxonomy) and its index in `tool.driver.rules[]` |
| `level` | `critical`/`high` is `error`, `medium` is `warning`, `low`/`info` is `note` |
| `partialFingerprints["commitbrief/v1"]` | The finding's `fingerprint` |
| `locations[]` | The finding's file and line |
| `properties["commitbrief/severity"]` | The original severity |

A finding with line 0 or less is anchored on line 1 and marked
`properties["commitbrief/file-level"] = true`.

## Failure modes and limits

- Exclusive with `--json`, `--markdown`, `--suggest-commit`, `--cli` and
  `--show-prompt`.
- Refused with a CLI-backed provider, before any call.
- Fails closed: a degraded or unparsed response is an error,
  no file is written, exit 1.
- An empty diff after filtering writes a valid log with `results: []`.
- `--min-severity` does not filter SARIF.
- `guard` and `leaks` do not emit SARIF.

See also: [SARIF and Code Scanning](https://commitbrief.com/docs/1.x/sarif/)
