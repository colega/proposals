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

> TL;DR: Allow PromQL vector-matching binary operators to match across labels with different names on each side, by extending the `on(...)` and `group_left(...)`/`group_right(...)` lists to accept `lhs_label as rhs_label` (and `rhs_label as lhs_label`) pairs. The change replaces the `label_replace(..., "(.*)")` idiom that plagues queries spanning data sources with mismatched label naming.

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
* Keep the syntax explicit about which side each name belongs to. No magic guessing of which side carries which label name.
* Generate result metrics whose label set matches the LHS-side naming convention by default, since the LHS is the conventional "subject" of an enrichment join.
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

The keyword `as` is currently not reserved by the PromQL lexer ([`promql/parser/lex.go:108-150`](https://github.com/prometheus/prometheus/blob/main/promql/parser/lex.go) lists the reserved identifiers — `as` is not among them and is not used by any existing function or modifier).

For `on(a as b)` the semantics are:

* The series on the LHS contributes its label `a` to the match signature, under the canonical name `a`.
* The series on the RHS contributes its label `b` to the match signature, under the same canonical name `a`.
* The resulting matched series carry the LHS-side name `a`. Label `b` is *not* preserved on the result.

For `group_left(c as d)` (and symmetrically `group_right`) the semantics are:

* The "one" side's label `d` is copied into the result under name `c`.
* The original `d` is not added to the result.

`on()` and `group_x()` aliases are independent of each other. Multiple aliases in the same list are allowed. Bare labels and aliased labels can be mixed:

```promql
container_fs_reads_total{}
* on (pod as exported_pod, namespace) group_left (pool as exported_pool)
  some_custom_pod_info{}
```

is equivalent to:

```promql
container_fs_reads_total{}
* on (pod, namespace) group_left (pool)
  label_replace(
    label_replace(some_custom_pod_info{}, "pod", "$1", "exported_pod", "(.*)"),
    "pool", "$1", "exported_pool", "(.*)"
  )
```

except for the differences in result-label cleanup spelled out below.

#### Direction of the `as` operator

The pattern is **LHS-side-name `as` RHS-side-name**, mirroring the existing convention that `on(label_x)` keeps the LHS series' identity (`promql/engine.go:3199-3228`'s `resultMetric` already keeps LHS labels and overlays the "one" side's `Include` labels). In particular, for `*`, `/`, `+`, `-`, `==`, `>` etc. binary operators, the result drops the metric name and keeps the LHS-side identifying labels; this proposal does not change that. The name preserved is the LHS-side name.

Two alternative orderings — `rhs_name as lhs_name` and `lhs_name = rhs_name` — were considered and rejected (see [Alternatives — direction and operator choice](#4-on-a-as-b-vs-on-b-as-a--direction-and-operator-choice)).

#### Many-to-one and one-to-many

`group_left` and `group_right` already designate which side is the "one" side. The grammar is unchanged: `on (lhs as rhs) group_left (include_as include_rhs)` reads "LHS's `lhs` matches RHS's `rhs`; include RHS's `include_rhs` in the result under name `include_as`".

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

1. `VectorMatching` ([`promql/parser/ast.go:307-323`](https://github.com/prometheus/prometheus/blob/main/promql/parser/ast.go)) gains a parallel slice describing the RHS-side names. When the slice is unset, both sides use the same `MatchingLabels` slice — preserving the current behaviour. When set, the slices are the same length and aligned by index.
2. `rangeEval` produces a per-side `sigf`. The LHS uses `MatchingLabels` (existing behaviour); the RHS uses the RHS-aliased names but writes them into the signature buffer under the LHS names. Concretely, the cheap implementation is to copy the RHS series's labels into a small builder, rename the aliased labels in place, and hash the result — only the labels referenced by the match key are touched.

Producing a canonical (LHS-side-named) sigf on both sides means the rest of the matching algorithm in `VectorBinop` ([`promql/engine.go:3030-3194`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)) does not need to change.

#### Result metric

`resultMetric` ([`promql/engine.go:3199-3240`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)) builds the result by keeping the LHS labels (`enh.lb.Keep(matching.MatchingLabels...)` for `on()`), then overlaying `Include` labels from the RHS. With `as` aliases:

* For `on (a as b)`, the LHS label `a` is already kept by name; nothing changes on the LHS side. The RHS label `b` is *not* added to the result.
* For `group_left (c as d)` (and `group_right` symmetric), the RHS label `d` is fetched and written to the result under name `c`. If `c` already exists on the LHS, the conflict-detection rule below applies.

#### Conflict detection

The engine should raise a clear error at evaluation time (or, when possible, at parse time) for:

1. **`on` alias target collides with an existing LHS label other than itself.** `on (a as b)` where the LHS series already has a label `a` is fine (we keep it). However if LHS series carry *both* `a` and `b` natively, the resulting matched series will still keep only `a`, dropping `b`. This is consistent with the principle "no `b` ends up on the result", but is worth noting in docs.
2. **`group_x` alias would overwrite an LHS label with a different value.** `group_left (c as d)` where `c` exists on the LHS with a value different from the RHS's `d`. The current code path (`promql/engine.go:3231`) silently overwrites; for the aliased variant we should error, mirroring the existing one-to-one collision check.
3. **`on` alias target conflicts with a `group_x` alias target.** `on (a as b) group_left (a as e)` is a self-inflicted collision because `a` is both kept from the LHS and overwritten by the RHS's `e`. Reject statically with the message `"alias target 'a' conflicts with matching label"`.
4. **Same alias source or target twice in the same list.** `on (a as b, a as c)` or `on (a as b, c as b)`. Reject statically.
5. **Alias target is `__name__`.** Currently `label_replace` permits writing into `__name__`; this proposal does *not*, to keep the join-time semantics aligned with the existing dropping-of-metric-name rule for arithmetic operators. Reject statically.

Errors should follow the wording of the existing `"found duplicate series for the match group"` (`promql/engine.go:3066`) and `"multiple matches for labels"` (`promql/engine.go:3119`) messages.

#### Interaction with existing modifiers

* `bool`: orthogonal, unchanged.
* `fill`/`fill_left`/`fill_right` (PROM-70): the alias only affects how matches are computed; fill semantics on either side are unaffected. The synthesised filled-in series uses `MatchLabels(matching.On, matching.MatchingLabels...)` (`promql/engine.go:3167`), so already lives on the LHS naming side.
* `ignoring`: not supported with `as`. Statically rejected by the parser.

### Equivalence to `label_replace`

For every join expressible with `as` there is a (more verbose) `label_replace` form:

```promql
A * on(x) group_left(y) label_replace(label_replace(B, "x", "$1", "x'", "(.*)"), "y", "$1", "y'", "(.*)")
≡
A * on(x as x') group_left(y as y') B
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
* on(pod as exported_pod) group_left
  some_custom_pod_info{}
```

A second motivating case from [#15146](https://github.com/prometheus/prometheus/issues/15146) and [#14984](https://github.com/prometheus/prometheus/issues/14984), enriching with multiple info metrics through aliased labels:

```promql
rate(http_server_request_duration_seconds_count[2m])
* on (job, instance) group_left (k8s_cluster_name as "k8s.cluster.name")
  target_info
```

— letting users keep the conventional `k8s_cluster_name` snake-case naming in their dashboards even when ingesting OTel resource attributes that arrive as `k8s.cluster.name`.

### Implementation steps

The change is contained:

1. **Lexer/parser** ([`promql/parser/lex.go`](https://github.com/prometheus/prometheus/blob/main/promql/parser/lex.go), [`promql/parser/generated_parser.y`](https://github.com/prometheus/prometheus/blob/main/promql/parser/generated_parser.y)). Add `AS` as a contextual token (only recognised inside `grouping_label_list`, to avoid breaking metric/label names that may legitimately be `as`). Extend `grouping_label` to accept `label "as" label`.
2. **AST** ([`promql/parser/ast.go`](https://github.com/prometheus/prometheus/blob/main/promql/parser/ast.go)). Add an optional `MatchingLabelsRHS []string` (and `IncludeRHS []string` for `group_x`) to `VectorMatching`, aligned by index. Document the invariant in the struct comment.
3. **Printer** ([`promql/parser/printer.go:148-189`](https://github.com/prometheus/prometheus/blob/main/promql/parser/printer.go)). Emit `lhs as rhs` when the slices differ at an index; emit a bare label otherwise. Round-trip property tests against the existing PromQL test suite.
4. **Evaluator** ([`promql/engine.go`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)). Per-side `sigf` in `rangeEval`. Conditional alias copy in `resultMetric`. Add unit + table-driven tests in `promql/promqltest/testdata/` covering: simple `on as`, `group_left` rename, `group_right` rename, multiple aliases, alias colliding with existing label, alias colliding with `__name__`, mixing aliased and bare labels, alias with quoted UTF-8 label names, alias inside `bool` and `fill` modifiers.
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
* **Misreading the direction.** Users may write `on (exported_pod as pod)` expecting "treat exported_pod as pod". This is the *opposite* of the proposed convention. The promql linter should warn when both sides of `as` exist as label names on the *same* series matrix involved in the binop, suggesting the alternative spelling.
* **Composition with `info()`.** `info()` returns enriched series that may include OTel-style dotted labels. A subsequent join via `on (snake as "dotted.label")` is well-defined and should be added as an explicit test case.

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

### 2. A `with (rhs_label as lhs_label) (...)` expression

Proposed by @colega in [#15146](https://github.com/prometheus/prometheus/issues/15146):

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
* SQL's `JOIN ... ON a.x = b.y` is a *condition* with an explicit symmetric meaning. `on (a=b)` lacks the side annotations and visually doubles down on the wrong mental model. `as` is asymmetric by convention and inherits the SQL `SELECT col AS alias` mental model — the destination/canonical name is the alias on the left of `as`.

### 4. `on (a as b)` vs `on (b as a)` — direction and operator choice

Variants considered:

* **`lhs_name as rhs_name`** (this proposal): "Match LHS's `lhs_name` against RHS's `rhs_name`; canonical name is `lhs_name`."
* **`rhs_name as lhs_name`**: reads naturally in English ("treat `exported_pod` as `pod`") but is *asymmetric in the wrong direction*: it commits to the RHS being the side being renamed, even though that is convention, not a hard rule. With `group_left` and `group_right` we already let either side be the "one" side; the alias direction should not encode side-ness.
* **`lhs.name = rhs.name`**: explicit but more verbose, and introduces `.` as a label namespace separator (PromQL has so far used `.` only inside UTF-8 label names like `service.name`, which is now legal).

The chosen form has the property that *the LHS name is always on the left of `as`*, regardless of `group_left` vs `group_right`, regardless of side cardinalities. This is the same convention as the result-metric labelling.

### 5. `ignoring` with `as`

We considered allowing `ignoring (a as b)` to mean "ignore `a` on the LHS and `b` on the RHS". Rejected:

* `ignoring` removes labels from the match key; the names of removed labels don't propagate to the result, so the asymmetric naming has no observable effect.
* The semantics are confusing: `ignoring(a as b)` could be read as "rename `b` to `a` and then ignore it" — what does that mean? Reject statically with a parser error.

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
