[Home](Home) / [Reference](Home#reference) / Severity levels

# Severity levels

CommitBrief findings are tagged with one of five severity levels.
The LLM picks the level when emitting each finding (constrained by
the structured-output schema for API providers; prompt-driven for
the rest).

## Ordering

Highest impact → lowest:

```
critical > high > medium > low > info
```

This ordering drives:

- `--fail-on=<severity>` — "fail at this level or worse".
- Cards renderer panel color (severity-coded border and label).
- Compact mode ordering.

## Level definitions

The definitions are a fixed rubric built into the prompt builder and injected
into **every** review, whatever your `COMMITBRIEF.md` says. A custom rules file
cannot drop it, and the literal level *names* are part of the public JSON
schema and cannot be renamed. The rubric reads:

| Level | Definition given to the model |
|-------|-------------------------------|
| `critical` | Exploitable security issue, data corruption, or crash on common input. |
| `high` | Serious bug that should block release; correctness with significant impact. |
| `medium` | Bug or design issue that should be fixed soon but isn't blocking. |
| `low` | Minor improvement or style nit with clear value. |
| `info` | Observation or note; no action required, useful FYI. |

The model is told never to invent new levels and to apply the rubric
consistently across the diff.

## Severity in the JSON schema

```json
{
  "severity": "high"
}
```

String, lowercase, one of `critical | high | medium | low | info`.
See [JSON schema](JSON-schema).

## Severity in `OUTPUT.md`

The Go template gets `.Severity` as a `render.Severity` string
type. To group by severity:

```gotemplate
{{ $bucketed := groupBySeverity .Findings }}
{{ with index $bucketed "critical" }}
## Critical findings
{{ range . }}...{{ end }}
{{ end }}
```

See [OUTPUT.md](OUTPUT-md) for the full template surface.

## Severity in cards rendering

Each finding is drawn as a full rounded panel (`╭ ╮ ╰ ╯`) whose border and
label take the severity color:

| Severity | Color |
|----------|-------|
| `critical` | red (accent `#ff6b8a`) |
| `high` | orange (accent `#ffa86b`) |
| `medium` | yellow (accent `#f0d050`) |
| `low` | blue (accent `#6bb8ff`) |
| `info` | cyan (accent `#6be0e0`, border `#2B5560`) |

(Exact lipgloss colors live in `internal/render/cards.go`.)

## Severity calibration

The severity rubric above is fixed, but you can steer calibration for your
project in `COMMITBRIEF.md` — say what counts as release-blocking in your
codebase. If you find the model over- or under-classifies, tighten that
guidance in your project-local `COMMITBRIEF.md`.

## See also

- [Exit codes](Exit-codes) — how `--fail-on` maps levels to
  pass/fail.
- [JSON schema](JSON-schema) — the wire format.
- [COMMITBRIEF.md](COMMITBRIEF-md) — customising calibration.

See also: [Severity and CI gating](https://commitbrief.com/docs/1.x/severity/)
