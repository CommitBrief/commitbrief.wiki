[Home](Home) / [Output](Home#output) / Rule IDs

# Rule IDs

Every structured finding carries a `rule_id`: the stable name of the kind of
problem it describes, written `<category>.<rule>`. Requires v1.19.0 or later.
The list is closed (30 ids). An empty or unknown value becomes `general.other`;
that is not a parse error and triggers no retry. Ids are never removed or
renamed, so policies, inline markers and baselines that name one keep working.

## Where a rule id is used

| Surface | How |
|---------|-----|
| `--json` | `findings[].rule_id`, see [JSON schema](JSON-schema) |
| [`guard`](Guard-command#rules) | `rules.deny` / `rules.allow` take ids or `<category>.*` |
| [Inline suppression](Review-command#inline-suppression-commitbrief-ignore) | `commitbrief-ignore[sec.injection]: reason` |
| Baseline | The fingerprint is a hash of file, rule id and enclosing symbol |
| [SARIF](SARIF) | `results[].ruleId`; `tool.driver.rules[]` lists all 30 |

## The 30 rules

Categories: `sec` (security), `correctness`, `concurrency`, `perf`, `api`, `test`, `arch`,
`maint`, `style`, `docs`, `general`.

| Rule id | Default level | What it means |
|---------|---------------|---------------|
| `sec.injection` | error | Untrusted input reaches a query, shell, template or interpreter without neutralisation (SQL, command, LDAP, template) |
| `sec.xss` | error | Untrusted data is written into HTML or JS without context-appropriate escaping |
| `sec.path-traversal` | error | A user-controlled path reaches the file system without being confined |
| `sec.ssrf` | error | A user-controlled URL or host is requested server-side without an allowlist |
| `sec.hardcoded-secret` | error | A credential, key or token literal is present in source |
| `sec.authz` | error | An authentication or authorisation check is missing or can be bypassed |
| `sec.unsafe-deserialization` | error | Untrusted bytes are deserialised into objects or code |
| `sec.crypto-misuse` | warning | Weak algorithm, poor randomness, fixed IV or salt, or disabled TLS verification |
| `sec.data-exposure` | warning | A secret or personal data is written to a log, an error or a response |
| `correctness.nil-deref` | error | A value that may be nil, null, undefined or None is dereferenced |
| `correctness.logic-error` | warning | A condition, operator or flow does not do what the code intends |
| `correctness.boundary` | warning | Off-by-one, empty, overflow or other boundary cases are handled wrongly |
| `correctness.error-handling` | warning | An error is ignored, swallowed, wrapped wrongly or not propagated |
| `correctness.resource-leak` | warning | A file, connection, lock or goroutine is not released on every path |
| `correctness.api-misuse` | warning | A library or standard-library API is called against its contract |
| `concurrency.race` | error | Shared state is accessed concurrently without synchronisation |
| `concurrency.deadlock` | error | Lock ordering or a channel wait can block forever |
| `perf.algorithmic` | warning | Asymptotically poor algorithm or repeated work on a hot path |
| `perf.n-plus-one` | warning | A per-item query or IO call inside a loop |
| `perf.allocation` | note | Avoidable memory allocation or copying on a hot path |
| `api.breaking-change` | warning | A public interface or contract changes incompatibly |
| `test.missing` | note | No test covers the changed behaviour |
| `test.flaky` | warning | Test depends on time, order, randomness or network (the static flaky pre-pass also produces this) |
| `arch.boundary-violation` | warning | The change violates a declared architectural constraint (`architecture.json`) |
| `maint.complexity` | note | Structure is hard to follow and could be simplified |
| `maint.duplication` | note | Logic that should be shared has been copied |
| `maint.dead-code` | note | Unreachable or unused code |
| `style.naming` | note | Misleading or inconsistent identifier |
| `docs.mismatch` | note | A comment or document contradicts the code |
| `general.other` | note | None of the above (the fallback) |

**Default level** is the SARIF level the rule is published with (`error`, `warning` or
`note`). It describes the rule, not the individual finding: a finding's own
severity decides the `level` of its SARIF result.

Two ids are also produced without the model. Both are in the closed list the
model chooses from, so a review can label a finding with either. `test.flaky`
also comes from the flaky-test detector; `sec.hardcoded-secret` also comes from
[`leaks`](Leaks-command), whose findings carry no fingerprint. A policy entry on
either id covers both sources: `rules.allow: [sec.hardcoded-secret]` (or
`[sec.*]`) also waives a credential the model reported in a review, and
`rules.deny: [test.flaky]` also blocks a flaky-test finding the model reported.

The id is a model judgement and can be wrong. With `--verbose` (and without
`--quiet`) the number of findings that fell back to `general.other` is written
to stderr as a debug record.

See also: [Rule IDs](https://commitbrief.com/docs/1.x/rules/)
