## Simpler PromQL joins on labels with different names

* **Owners:**
  * Oleg Zaytsev [@colega](https://github.com/colega) [oleg.zaytsev@grafana.com](mailto:oleg.zaytsev@grafana.com)

* **Implementation Status:** `Not implemented`

* **Related Issues and PRs:**
  * https://github.com/prometheus/prometheus/issues/15146 — simpler syntax for joins on labels with different names (this proposal's primary issue).
  * https://github.com/prometheus/prometheus/issues/2204 — Joining different labels (originating discussion, 2017).
  * https://github.com/prometheus/prometheus/issues/3094 — Making joins simpler in PromQL.
  * https://github.com/prometheus/prometheus/issues/959 — Add label manipulation functions (introduced `label_replace`).
  * https://github.com/prometheus/prometheus/issues/11609 — PromQL: Support common labels (query reuse, adjacent).
  * https://github.com/prometheus/prometheus/issues/13625 — Outer-join semantics (handled by [PROM-70](https://github.com/prometheus/proposals/blob/main/proposals/0070-binop-fill-modifier.md)).

* **Other docs or links:**
  * [PROM-37 — Simplify joins with info metrics in PromQL](https://github.com/prometheus/proposals/blob/main/proposals/0037-native-support-for-info-metrics-metadata.md).
  * [PROM-70 — Allow providing default values for missing series in binary operations](https://github.com/prometheus/proposals/blob/main/proposals/0070-binop-fill-modifier.md).
  * [PromQL Binary operators documentation](https://prometheus.io/docs/prometheus/latest/querying/operators/#vector-matching).
  * [PromQL `label_replace` documentation](https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace).

> TL;DR: Allow PromQL vector-matching binary operators to match across labels with different names on each side, by extending the `on(...)` and `group_left(...)`/`group_right(...)` lists to accept `source as alias` pairs (read as in SQL `SELECT col AS alias` and Python `import foo as bar`). The change replaces the `label_replace(..., "(.*)")` idiom that plagues queries spanning data sources with mismatched label naming.

## Why

Vector-matching binary operations are the only way to enrich one set of series with labels coming from another. They require the matching labels to have the same name on both sides. In practice, label names diverge frequently:

* **`honor_labels=false` collisions.** Prometheus's [default scrape behaviour](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config) renames any label clashing with a server-side label (e.g. `instance`, `job`) by prepending `exported_`. The collision can be unintentional or arise from federation/remote-write topologies the query author does not own.
* **OTLP ingestion.** Resource attributes are surfaced as labels of the synthetic `target_info` series and the per-metric labels diverge from the conventions used by classic Prometheus exporters (e.g. `service.namespace` vs `namespace`, `k8s.pod.name` vs `pod`). The [`info()` function (PROM-37)](https://github.com/prometheus/proposals/blob/main/proposals/0037-native-support-for-info-metrics-metadata.md) only addresses joining with info-pattern metrics; non-info joins still hit the same problem.
* **Cross-source naming drift.** Different exporters/SDKs use different names for the same concept: `node` vs `instance`, `user` vs `user_id`, `pod` vs `exported_pod`, `cluster` vs `k8s_cluster_name`. Consolidating monitoring of heterogeneous systems means writing joins across this drift.

Today the only in-query workaround is `label_replace` used purely for renaming:

```promql
container_fs_reads_total{}
* on(pod) group_left(some_info_label)
  label_replace(some_custom_pod_info{}, "pod", "$1", "exported_pod", "(.*)")
```

The five-argument form was designed for general regex-based label rewriting ([#959](https://github.com/prometheus/prometheus/issues/959)); using it as a renamer is verbose, requires authors to look up argument order on every use, hides intent in a regex (`"$1"`, `"(.*)"`), and pushes the rename into the query plan as a per-step rewrite that allocates labels and rebuilds a metric set just to feed a join.

### Pitfalls of the current solution

* **Readability.** `label_replace(m, "to", "$1", "from", "(.*)")` is opaque to readers and difficult to write correctly. The argument order is "destination, replacement, source, regex" — an order that even experienced authors get wrong. Dashboards accumulate copy-pasted variants; alert authors hesitate.
* **Verbosity in dashboards and alerts.** When several enrichment joins are chained (a common Kubernetes pattern: `kube_pod_info` → `kube_pod_labels` → `kube_pod_container_info`), the surrounding `label_replace` wrappers can dominate the query body. The example walked through in [#14984](https://github.com/prometheus/prometheus/issues/14984) demonstrates this.
* **Misuse risk.** `label_replace` performs a full regex match; users sometimes write greedy patterns or fail to anchor the regex, producing surprising results. Engine-side, [`promql/functions.go:2061`](https://github.com/prometheus/prometheus/blob/main/promql/functions.go) wraps the user regex in `^(?s:...)$` already, but the substitution itself (`"$1"`) and the dummy capturing group `"(.*)"` remain user-supplied and an easy place to err.
* **Cost.** The function rebuilds a `labels.Labels` for every series at every evaluation step (`promql/functions.go:2073-2087`) and re-runs the regex. For a pure rename this is overhead the engine could avoid by mutating only the matching signature, not the materialised result.
* **Asymmetric, only-RHS-rename-friendly.** Conventional patterns rewrite the right-hand side because the left-hand side carries the "subject" series; people who want to keep the right-hand side's label name end up using `label_replace` plus `without`/`on()` gymnastics. The current syntax forces the author to choose a side.
* **Information loss is hidden.** `label_replace` writes a *new* label on the series. The original label is retained, and the new label may collide with an existing label on the same series, silently overwriting it. A dedicated rename operator can flag the conflict.

The community has raised the request three times across nine years ([#2204](https://github.com/prometheus/prometheus/issues/2204) in 2017, [#3094](https://github.com/prometheus/prometheus/issues/3094) in 2017, [#15146](https://github.com/prometheus/prometheus/issues/15146) in 2024). The Prometheus dev summit discussed the question in June 2025; [beorn7 summarised the outcome](https://github.com/prometheus/prometheus/issues/15146#issuecomment-3014215929) as "in general, the Prometheus community would like to try this out", with this proposal as the follow-up.

## Goals

* Allow vector-matching binary operators to join two sides whose matching labels are not identically named, without auxiliary functions.
* Allow `group_left`/`group_right` to bring in labels under a different name than they carry on the "one" side.
* Keep the syntax direction unambiguous and aligned with the well-known `source as alias` convention (SQL, Python, TypeScript). The result-carried name is always the alias on the right of `as`.
* Have the engine evaluate the new form at least as efficiently as the equivalent `label_replace(..., "(.*)")` workaround.
* Preserve full backward compatibility: every currently-valid PromQL query keeps the same semantics and printed form.

### Audience

Prometheus maintainers, PromQL clients (Grafana, parsers, linters, code generators), users that author joins.

## Non-Goals

* Renaming labels outside of a vector-matching binary operator. A general-purpose `label_rename` function or a `with (a as b)` expression is discussed under [Alternatives](#alternatives) and explicitly left for future work.
* Joining on label *expressions* (e.g. `on (left.x = lower(right.y))`, `on (left.x == right.y or left.x == right.z)`) as suggested by [@ringerc in #15146](https://github.com/prometheus/prometheus/issues/15146#issuecomment-2458118035). PromQL has no general scalar manipulation over label values; introducing it is a much larger change.
* Outer-join semantics (covered by [PROM-70](https://github.com/prometheus/proposals/blob/main/proposals/0070-binop-fill-modifier.md)). This proposal composes with `fill` modifiers but does not change their behaviour.
* `ignoring` with renaming. `ignoring` lists labels to *exclude* from the join key; renaming an excluded label has no operational meaning. See [Alternatives — `ignoring` with `as`](#5-ignoring-with-as).
* Aggregation `by`/`without` modifiers. The dev-summit consensus (cited by @colega and confirmed by @bboreham in [#15146](https://github.com/prometheus/prometheus/issues/15146)) was to leave aggregations alone.

## How

### Syntax

Extend the grammar of `on(...)`, `group_left(...)` and `group_right(...)` so each list element can optionally be an alias instead of a bare label:

```ebnf
grouping_label      = label_name | label_name "as" label_name ;
grouping_label_list = grouping_label { "," grouping_label } ;
```

`source as alias` reads exactly like SQL `SELECT col AS alias`, Python `import foo as bar`, and TypeScript `import { foo as bar }`: **source on the left of `as`, new name on the right**. The new name is the canonical name that ends up on the result.

The keyword `as` is currently not reserved by the PromQL lexer ([`promql/parser/lex.go:108-150`](https://github.com/prometheus/prometheus/blob/main/promql/parser/lex.go) lists the reserved identifiers — `as` is not among them and is not used by any existing function or modifier).

For `on(b as a)` the semantics are:

* The RHS series's label `b` is treated as if it had name `a` for the purpose of matching. The LHS series contributes its label `a` natively.
* The matching signature uses the canonical name `a` on both sides.
* The resulting matched series carry the canonical name `a`. The RHS's original label `b` is *not* preserved on the result.

For `group_left(d as c)` (and symmetrically `group_right`) the semantics are:

* The "one" side's label `d` is copied into the result under the canonical name `c`.
* The "one" side's original `d` is not added to the result under name `d`.

In both cases the canonical name (the `alias` after `as`) is the name the result carries. The proposal does not change which side is the result's "subject": `on()` still keeps LHS-side identity and `group_left`/`group_right` still overlay the "one" side's `Include` labels (`promql/engine.go:3199-3228`).

`on()` and `group_x()` aliases are independent of each other. Multiple aliases in the same list are allowed. Bare labels and aliased labels can be mixed:

```promql
container_fs_reads_total{}
* on (exported_pod as pod, namespace) group_left (exported_node as node)
  some_custom_pod_info{}
```

is equivalent to:

```promql
container_fs_reads_total{}
* on (pod, namespace) group_left (node)
  label_replace(
    label_replace(some_custom_pod_info{}, "pod", "$1", "exported_pod", "(.*)"),
    "node", "$1", "exported_node", "(.*)"
  )
```

except for the differences in result-label cleanup spelled out below.

#### Direction of the `as` operator

The mnemonic is **`source as alias`**, the same direction as SQL, Python `import`, TypeScript imports, Kusto `extend X = Y` (reversed but equally directional). The label name that survives on the result is the alias, on the right of `as`.

For `on(...)`, this means the RHS label name is being aliased to the LHS canonical name (since the LHS is the side whose identifying labels survive). For `group_left(...)`, the RHS-side ("one"-side) source is being aliased to the canonical name that will appear on the result. For `group_right(...)`, the LHS-side ("one"-side) source is being aliased.

The two alternative orderings — `alias as source` (canonical-first) and `lhs_name = rhs_name` — were considered and rejected (see [Alternatives — direction and operator choice](#4-direction-and-operator-choice-of-the-as-syntax)).

#### Many-to-one and one-to-many

`group_left` and `group_right` already designate which side is the "one" side. The grammar is unchanged: `on (rhs_src as canonical) group_left (rhs_src_inc as canonical_inc)` reads "match LHS's `canonical` against RHS's `rhs_src` aliased to `canonical`; include RHS's `rhs_src_inc` on the result under the canonical name `canonical_inc`".

#### Quoted UTF-8 label names

Since UTF-8 label names are now supported ([PROM-28](https://github.com/prometheus/proposals/blob/main/proposals/0028-utf8.md), [PROM-30](https://github.com/prometheus/proposals/blob/main/proposals/0030-utf8-migration.md), grammar rule `grouping_label : maybe_label | STRING` in [`promql/parser/generated_parser.y:418-433`](https://github.com/prometheus/prometheus/blob/main/promql/parser/generated_parser.y)), aliases must accept quoted names on either side:

```promql
* on ("service.name" as service_name)
```

### Semantics

#### Match signature

`rangeEval` builds the per-side match signature in [`promql/engine.go:1447-1488`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go) by hashing each series's labels through one of two functions, both keyed by the same `MatchingLabels` slice:

```go
if matching.On {
	sigf = func(lset labels.Labels) string { return string(lset.BytesWithLabels(buf, names...)) }
} else { // "without"
	sigf = func(lset labels.Labels) string { return string(lset.BytesWithoutLabels(buf, names...)) }
}
```

To handle distinct label names per side, two changes are needed:

1. `VectorMatching` ([`promql/parser/ast.go:307-323`](https://github.com/prometheus/prometheus/blob/main/promql/parser/ast.go)) gains a parallel slice describing the RHS-side source names. `MatchingLabels` stays as the canonical (alias) names — the names used on the result and on the LHS. The new slice (e.g. `MatchingLabelsRHSSource []string`, aligned by index with `MatchingLabels`) holds the RHS source names; when unset, both sides use `MatchingLabels` — preserving the current behaviour.
2. `rangeEval` produces a per-side `sigf`. The LHS uses `MatchingLabels` (existing behaviour). The RHS reads its source names but writes them into the signature buffer under the canonical names. Concretely, the cheap implementation is to copy each RHS series's relevant labels into a small builder, rename them to the canonical names, and hash the result — only the labels referenced by the match key are touched.

Producing a canonical-named sigf on both sides means the rest of the matching algorithm in `VectorBinop` ([`promql/engine.go:3030-3194`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)) does not need to change.

#### Result metric

`resultMetric` ([`promql/engine.go:3199-3240`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)) builds the result by keeping the LHS labels (`enh.lb.Keep(matching.MatchingLabels...)` for `on()`), then overlaying `Include` labels from the RHS. With `as` aliases:

* For `on (b as a)`, the LHS label `a` is already kept by name; nothing changes on the LHS side. The RHS label `b` is *not* added to the result.
* For `group_left (d as c)` (and `group_right` symmetric), the RHS label `d` is fetched and written to the result under the canonical name `c`. If `c` already exists on the LHS, the conflict-detection rule below applies.

#### Conflict detection

The engine should raise a clear error at evaluation time (or, when possible, at parse time) for the cases below. We name the alias as `source as canonical` throughout, so that `b as a` means "RHS source `b`, canonical name `a`".

1. **`on` canonical collides with a different RHS-side label.** `on (b as a)` where the RHS series carry *both* `a` and `b` natively, with different values. After aliasing, the RHS series ends up with two labels both named `a` — one natively, one via the alias. The engine should error rather than silently picking one. (A consistent shortcut is to require: if RHS has a native `a`, the alias must match its value.)
2. **`group_x` canonical would overwrite an LHS label with a different value.** `group_left (d as c)` where the LHS has a label `c` with a different value than the RHS's `d`. The current code path (`promql/engine.go:3231`) silently overwrites; for the aliased variant we error, mirroring the existing one-to-one collision check.
3. **`on` canonical conflicts with a `group_x` canonical.** `on (b as a) group_left (e as a)` is a self-inflicted collision because `a` is both kept from the LHS and overwritten by the RHS's `e`. Reject statically with the message `"alias target 'a' conflicts with matching label"`.
4. **Same source or canonical twice in the same list.** `on (b as a, c as a)` or `on (b as a, b as c)`. Reject statically.
5. **Canonical is `__name__`.** Currently `label_replace` permits writing into `__name__`; this proposal does *not*, to keep the join-time semantics aligned with the existing drop-of-metric-name rule for arithmetic operators. Reject statically.

Errors should follow the wording of the existing `"found duplicate series for the match group"` (`promql/engine.go:3066`) and `"multiple matches for labels"` (`promql/engine.go:3119`) messages.

#### Interaction with existing modifiers

* `bool`: orthogonal, unchanged.
* `fill`/`fill_left`/`fill_right` (PROM-70): the alias only affects how matches are computed; fill semantics on either side are unaffected. The synthesised filled-in series uses `MatchLabels(matching.On, matching.MatchingLabels...)` (`promql/engine.go:3167`), so already lives on the LHS naming side.
* `ignoring`: not supported with `as`. Statically rejected by the parser.

### Equivalence to `label_replace`

For every join expressible with `as` there is a (more verbose) `label_replace` form:

```promql
A * on(x) group_left(y) label_replace(label_replace(B, "x", "$1", "x_src", "(.*)"), "y", "$1", "y_src", "(.*)")
≡
A * on(x_src as x) group_left(y_src as y) B
```

The reverse direction is also true, modulo two intentional differences:

1. The `as` form does *not* leave the original RHS label name on the resulting series. `label_replace` does, because `label_replace` adds a new label without removing the source. (Authors typically wrap the join in `sum without(...)` to clean up; this proposal makes that wrapping unnecessary for pure renames.)
2. The `as` form raises errors on conflicts where `label_replace` silently overwrites.

These two differences are improvements; we document them as such rather than as a compatibility break.

### Worked example

The original issue's example:

```promql
container_fs_reads_total{}
* on(pod) group_left
  label_replace(some_custom_pod_info{}, "pod", "$1", "exported_pod", "(.*)")
```

becomes:

```promql
container_fs_reads_total{}
* on(exported_pod as pod) group_left
  some_custom_pod_info{}
```

Read aloud: "Match `container_fs_reads_total` against `some_custom_pod_info` on `pod`, where on the right side `pod` is called `exported_pod`."

A second motivating case from [#15146](https://github.com/prometheus/prometheus/issues/15146) and [#14984](https://github.com/prometheus/prometheus/issues/14984), enriching with `target_info` whose OTel-flavoured labels carry dots:

```promql
rate(http_server_request_duration_seconds_count[2m])
* on (job, instance) group_left ("k8s.cluster.name" as k8s_cluster_name)
  target_info
```

— letting users keep the conventional snake-case `k8s_cluster_name` in their dashboards even when the ingested OTel resource attribute arrives as `k8s.cluster.name`.

### Implementation steps

The change is contained:

1. **Lexer/parser** ([`promql/parser/lex.go`](https://github.com/prometheus/prometheus/blob/main/promql/parser/lex.go), [`promql/parser/generated_parser.y`](https://github.com/prometheus/prometheus/blob/main/promql/parser/generated_parser.y)). Add `AS` as a contextual token (only recognised inside `grouping_label_list`, to avoid breaking metric/label names that may legitimately be `as`). Extend `grouping_label` to accept `label "as" label`.
2. **AST** ([`promql/parser/ast.go`](https://github.com/prometheus/prometheus/blob/main/promql/parser/ast.go)). Add an optional `MatchingLabelsRHS []string` (and `IncludeRHS []string` for `group_x`) to `VectorMatching`, aligned by index. Document the invariant in the struct comment.
3. **Printer** ([`promql/parser/printer.go:148-189`](https://github.com/prometheus/prometheus/blob/main/promql/parser/printer.go)). Emit `lhs as rhs` when the slices differ at an index; emit a bare label otherwise. Round-trip property tests against the existing PromQL test suite.
4. **Evaluator** ([`promql/engine.go`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)). Per-side `sigf` in `rangeEval`. Conditional alias copy in `resultMetric`. Add unit + table-driven tests in `promql/promqltest/testdata/` covering: simple `on (src as alias)`, `group_left` rename, `group_right` rename, multiple aliases, alias canonical colliding with existing LHS label, alias canonical equal to `__name__` (must error), mixing aliased and bare labels, alias with quoted UTF-8 label names, alias inside `bool` and `fill` modifiers.
5. **Web UI grammar** ([`web/ui/module/lezer-promql/src/promql.grammar`](https://github.com/prometheus/prometheus/blob/main/web/ui/module/lezer-promql/src/promql.grammar)). Recognise `as` inside `MatchingModifierClause` and `GroupingLabels`. Update `web/ui/module/codemirror-promql` autocompletion and linting.
6. **Documentation.** Update [Operators / Vector matching](https://prometheus.io/docs/prometheus/latest/querying/operators/#vector-matching) docs. Add an example to the [`label_replace`](https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace) page pointing users to the new syntax when their use of `label_replace` is a pure rename.
7. **Release notes / migration.** Pure addition, no migration needed. Mention in the changelog under `[FEATURE]`.

### Open questions ("known unknowns")

* **Feature flag.** Should the new syntax be gated behind `--enable-feature=promql-experimental-functions` (as `info()` was — see [PROM-37 — Action Plan](https://github.com/prometheus/proposals/blob/main/proposals/0037-native-support-for-info-metrics-metadata.md)) for the first release? Recommendation: **no for general availability**, because (unlike `info()`) the change is purely syntactic sugar over existing semantics, and a feature flag for a parser-level change creates parsing ambiguities for clients/dashboards across versions. A short experimental period (e.g. behind `promql-experimental-functions`) during the first one or two releases is acceptable to let downstream parsers catch up; remove the flag before promoting.
* **Lezer/CodeMirror plugin versioning.** The web UI and the [Grafana PromQL CodeMirror plugin](https://github.com/prometheus/prometheus/tree/main/web/ui/module/codemirror-promql) need updating in lock-step with the parser. Out-of-date plugins will misclassify the `as` keyword as a metric/label name; suggest making `as` a *contextual* token in the lezer grammar too, so older queries that legitimately contain a `as` identifier elsewhere still parse.
* **Linting.** Encourage `promtool check rules` and Grafana's `promtool`-equivalent to recommend the new syntax when they detect a pure-rename `label_replace`. Out of scope of this proposal but worth a follow-up.

### How we will test and verify

* Round-trip tests: parse → print → parse must be a fixed point for every accepted query.
* Equivalence tests in `promql/promqltest/testdata/operators.test`: a representative join expressed both with `as` and with `label_replace` must produce identical samples and labels (modulo the documented result-cleanup difference).
* Conflict tests: each of the five rejection cases in [§ Conflict detection](#conflict-detection) has a dedicated parse-error or eval-error test.
* Benchmark: a join with 10k series where the rename is on the "many" side; compare `BenchmarkRangeQuery` against the `label_replace` form and against the `info()` form. Expectation: the `as` form is at least as fast as `label_replace`, since the rename only affects the per-step signature buffer rather than rebuilding `labels.Labels` for every series. Numbers reported via `benchstat` in the implementation PR (per the project's [PERF PR guidelines](https://github.com/prometheus/prometheus/blob/main/AGENTS.md#performance-work)).

### Risks

* **Parser ambiguity if `as` becomes contextual.** If `as` is recognised only inside `grouping_label_list`, a user's metric or label literally named `as` (allowed in UTF-8 label names) keeps working everywhere except inside `on(...)`/`group_x(...)`, where it would need quoting (`"as"`). Acceptable; we document and `promtool` lint.
* **Downstream parsers and dashboard tooling.** Third-party PromQL parsers exist (Thanos query planner, Mimir query frontends, prom-client libraries, Loki LogQL's shared lexer where applicable). Each must accept the new token in the matching modifier. Cushion: the change is purely additive; old parsers reject queries that use `as` but continue to work for all other queries.
* **Misreading the direction.** The chosen `source as alias` direction matches SQL/Python/TS, but PromQL has historically had no `as` keyword, so users may not have a strong prior. The risk is largely mitigated by the universal convention; the linter can additionally warn when both names in an alias exist as label names on the *same* series matrix involved in the binop, which usually signals a swapped direction.
* **Composition with `info()`.** `info()` returns enriched series that may include OTel-style dotted labels. A subsequent join via `on ("dotted.label" as snake)` is well-defined and should be added as an explicit test case.

## Alternatives

### 1. A `label_rename(v, "dst", "src", ...)` function

This is the lowest-impact alternative: a variadic syntactic sugar over `label_replace(v, "dst", "$1", "src", "(.*)")` proposed by both @npazosmendez (issue #15146) and @ringerc.

```promql
container_fs_reads_total{}
* on(pod) group_left
  label_rename(some_custom_pod_info{}, "pod", "exported_pod")
```

**Why we don't prefer it as the primary solution:**

* The query body is still cluttered with the join's "plumbing" (a function call wrapping the RHS) rather than the join itself.
* It doesn't compose well with `group_left(... as ...)` — to rename an included label, the user would need to either pre-rename it with `label_rename` (and accept that the original label leaks into the result, requiring a `sum without`) or accept that this part of the problem is unsolved.
* It still treats joins as a foreign concept that needs labels prepared beforehand, instead of teaching the join itself to be label-name-aware.

`label_rename` could still be added as a complement (cheaper than `label_replace`, useful outside a join). It is **out of scope** for this proposal but is not foreclosed.

### 2. A `with (source as alias) (...)` expression

Proposed by @colega in [#15146](https://github.com/prometheus/prometheus/issues/15146) (using the same `source as alias` direction as this proposal):

```promql
container_fs_reads_total{}
* on(pod) group_left(info_label)
  with (exported_pod as pod) (some_custom_pod_info{})
```

**Pros**: composable with any future label transformation; resembles SQL `WITH` and KQL's `extend`; gives a foundation for a future query-fragment / `let` mechanism ([#11609](https://github.com/prometheus/prometheus/issues/11609), [#6146](https://github.com/prometheus/prometheus/issues/6146)).

**Cons**:

* The reader still has to mentally hop from `on(pod)` to `with (exported_pod as pod)` to know what is happening on the right.
* It is a new top-level expression form with grammar precedence implications (does it bind tighter than `or` or only group selectors?). It is more invasive to the parser than `as` inside `on(...)`.
* Without parentheses (`with (...) <selector>`), it is ambiguous around offsets and `[5m]` ranges.

A `with` expression is a strictly more powerful future feature that could subsume part of this proposal. Adopting it now would push back the simple case (which is the case 95% of users hit) behind a larger design.

### 3. Reuse `=` instead of `as`

@fabxc proposed `on(pod_name=pod)` in [#2204](https://github.com/prometheus/prometheus/issues/2204) (2017). `=` reads naturally and is already used in matchers.

**Why `as` instead:**

* `=` inside `on(...)` is ambiguous when read in isolation: it looks like a label matcher, and several parsers/linters in the ecosystem already special-case the `name=value` shape for selectors.
* Inside `group_left(c=d)` the `=` reads like "set `c` to literal `d`", not "include `d` and call it `c`".
* SQL's `JOIN ... ON a.x = b.y` is a *condition* with an explicit symmetric meaning. `on (a=b)` lacks the side annotations and doubles down on the wrong mental model. `as` is directional by convention and inherits the SQL `SELECT col AS alias` mental model — the source is on the left of `as`, the canonical/result name on the right.

### 4. Direction and operator choice of the `as` syntax

Variants considered:

* **`source as alias`** (this proposal): source on the left of `as`, canonical/result name on the right. Matches SQL `SELECT col AS alias`, Python `import foo as bar`, TypeScript `import { foo as bar }`. For `on (exported_pod as pod)` the reader's universal mental model gives the correct semantics on first read.
* **`alias as source`** (canonical-first): would read "the canonical name is on the left of `as`" — `on (pod as exported_pod)`. This is the order an earlier draft of this proposal used. It was rejected because:
  * It contradicts every well-known language with an `X as Y` alias form (SQL, Python, TS, Kusto `extend Y = X` aside).
  * For `group_left (node as exported_node)` it reads "label `node` becomes `exported_node`" — the opposite of what happens; readers consistently misinterpret it (see the discussion that prompted the flip, in the proposal's review thread).
  * It encodes a "LHS is always the canonical side" invariant; with `group_right` the canonical side is the RHS, so the invariant either breaks or forces the user to remember a different rule per modifier. With `source as alias`, the rule is uniform: "what's after `as` is what you'll see on the result".
* **`lhs.name = rhs.name`**: explicit but more verbose, and introduces `.` as a label namespace separator that conflicts with the legal use of `.` inside UTF-8 label names (`service.name`, see [PROM-28](https://github.com/prometheus/proposals/blob/main/proposals/0028-utf8.md)).
* **`name=other_name`** (reuse `=`, see also Alternative 3): rejected for the symmetry reasons discussed there; the `=` token is also already overloaded in label matchers.

The chosen form has the property that **whatever name appears to the right of `as` is the name carried on the result**, irrespective of `on()` vs `group_left` vs `group_right`. This is a single rule, not three.

### 5. `ignoring` with `as`

We considered allowing `ignoring (b as a)` to mean "ignore `b` on the RHS and `a` on the LHS". Rejected:

* `ignoring` removes labels from the match key; the names of removed labels don't propagate to the result, so the asymmetric naming has no observable effect.
* The semantics are confusing: `ignoring(b as a)` would read as "rename `b` to `a` and then ignore it" — what does that mean? Reject statically with a parser error.

### 6. Pre-built "info-style" or schema metadata

[PROM-37](https://github.com/prometheus/proposals/blob/main/proposals/0037-native-support-for-info-metrics-metadata.md) and the `info()` function address a closely related problem by attaching label-set metadata to info-type series and producing a one-call join. That work is complementary: it solves the case where the join *direction* and *identifying label set* are intrinsic to the data. This proposal solves the case where the join is **ad-hoc** and the schema is not known to Prometheus. Both should coexist; users who can write `info(...)` should prefer it.

### 7. Do nothing, recommend recording rules

Pre-materialising the renamed RHS as a recording rule sidesteps the problem at ingest time. It works but:

* Increases TSDB index size (the renamed metric is fully indexed).
* Adds evaluation latency.
* Multiplies storage by the number of renames.
* Doesn't help dashboards built against existing series.

Recording rules are appropriate for hot pre-aggregations, not for shape-shifting label names of an entire metric.

## Action Plan

* [ ] Land the grammar/parser changes behind `--enable-feature=promql-experimental-functions` for one or two releases, then promote.
* [ ] Update `promql/parser/ast.go`, `printer.go`, and `prettier.go`.
* [ ] Implement evaluator changes in `promql/engine.go` (per-side `sigf`, conflict checks in `resultMetric`).
* [ ] Add `promql/promqltest/testdata/operators.test` cases for the new syntax (including equivalence with `label_replace` and each conflict case).
* [ ] Update the Lezer/CodeMirror grammar (`web/ui/module/lezer-promql`) and CodeMirror PromQL linter (`web/ui/module/codemirror-promql`).
* [ ] Documentation: `/docs/querying/operators.md` and a cross-link from `/docs/querying/functions.md#label_replace`.
* [ ] Optional follow-up: introduce a complementary `label_rename` function (separate proposal).
* [ ] Optional follow-up: a `with` / `let` expression for query reuse (separate proposal, references [#6146](https://github.com/prometheus/prometheus/issues/6146) and [#11609](https://github.com/prometheus/prometheus/issues/11609)).
