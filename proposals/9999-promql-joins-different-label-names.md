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

> TL;DR: Allow PromQL vector-matching binary operators to match across labels with different names on each side by extending the modifier syntax with three operators chosen so that the operator itself states the semantics: `==` for the match condition in `on(...)`, `<-` for the rename binding in `group_left(...)`, and `->` for the rename binding in `group_right(...)`. The arrow always points to the destination (the label name that ends up on the result), and the arrow direction matches the modifier direction. `A * on(pod == exported_pod, namespace) group_left(node <- exported_node) B` reads as "match LHS's `pod` against RHS's `exported_pod`, and `namespace` on both; include `node`, sourced from RHS's `exported_node`". The change replaces the `label_replace(..., "(.*)")` idiom that plagues queries spanning data sources with mismatched label naming.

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
* Pick syntax whose operator already carries the right semantics in the languages our audience writes daily, so the meaning is obvious on first read.
* Reuse the position convention already established by PromQL binary operators (the side to the left of the operator is LHS, the side to the right is RHS).
* Have the engine evaluate the new form at least as efficiently as the equivalent `label_replace(..., "(.*)")` workaround.
* Preserve full backward compatibility: every currently-valid PromQL query keeps the same semantics and printed form.

### Audience

Prometheus maintainers, PromQL clients (Grafana, parsers, linters, code generators), users that author joins.

## Non-Goals

* Renaming labels outside of a vector-matching binary operator. A general-purpose `label_rename` function or a `with (...)` expression is discussed under [Alternatives](#alternatives) and explicitly left for future work.
* Joining on label *expressions* (e.g. `on(lower(left.x) == right.y)`, `on(left.x == right.y or left.x == right.z)`) as suggested by [@ringerc in #15146](https://github.com/prometheus/prometheus/issues/15146#issuecomment-2458118035). PromQL has no general scalar manipulation over label values; introducing it is a much larger change. The chosen syntax does, however, leave space for that future extension (see [Alternative 3](#3-side-prefixed-join-predicates-lhsx--rhsy)).
* Outer-join semantics (covered by [PROM-70](https://github.com/prometheus/proposals/blob/main/proposals/0070-binop-fill-modifier.md)). This proposal composes with `fill` modifiers but does not change their behaviour.
* `ignoring` with renaming. `ignoring` lists labels to *exclude* from the join key; renaming an excluded label has no operational meaning. See [Alternatives — `ignoring` with rename](#7-ignoring-with-rename).
* Aggregation `by`/`without` modifiers. The dev-summit consensus (cited by @colega and confirmed by @bboreham in [#15146](https://github.com/prometheus/prometheus/issues/15146)) was to leave aggregations alone.

## How

### Syntax

Extend the grammar of `on(...)`, `group_left(...)` and `group_right(...)`. Each modifier hosts a comma-separated list of items; each item is one of:

* a bare label name (existing behaviour, name on both sides identical);
* inside `on(...)` only — a **match predicate** `LHS_label == RHS_label`;
* inside `group_left(...)` only — a **rename binding** `dst <- src`, where `src` is the RHS source name;
* inside `group_right(...)` only — a **rename binding** `src -> dst`, where `src` is the LHS source name.

```ebnf
on_item            = label_name | label_name "==" label_name ;
group_left_item    = label_name | label_name "<-" label_name ;
group_right_item   = label_name | label_name "->" label_name ;

on_list            = on_item          { "," on_item } ;
group_left_list    = group_left_item  { "," group_left_item } ;
group_right_list   = group_right_item { "," group_right_item } ;
```

Operator choice:

* **`==` in `on(...)`** mirrors C, C++, Go, Java, JavaScript, Rust, etc.: `==` is a comparison. Match condition between LHS and RHS series → `==` reads correctly.
* **`<-` in `group_left(...)` and `->` in `group_right(...)`** are arrows whose head points to the destination (the label name that survives on the result) and whose tail points to the source (the label name on the "one" side). The arrow direction matches the modifier direction, so `group_left` always uses `<-` and `group_right` always uses `->`. This removes the per-modifier convention readers would otherwise have to learn.

#### Semantics — `on(LHS_label == RHS_label)`

* `LHS_label` is read from the LHS series; `RHS_label` is read from the RHS series. Position is *physical*: the side written to the left of the binary operator is LHS, the side written to the right is RHS, regardless of whether `group_left` or `group_right` is also present.
* The match signature uses `LHS_label`'s value from the LHS and `RHS_label`'s value from the RHS. Series match when the two values are equal.
* On the result, the matching label keeps its **LHS name** (`LHS_label`). This follows the existing rule for `on()` — `resultMetric` in [`promql/engine.go:3199-3228`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go) starts from the LHS labels and keeps only the listed names. For `group_right`, the engine swaps sides internally ([`promql/engine.go:3043-3046`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)) so the "many" side becomes RHS; the LHS-named convention applied *before swap* still selects the user's intended canonical name (the one written to the left of `==`).
* Bare labels in the list behave as today: `on(a)` ≡ `on(a == a)`.
* `LHS_label` and `RHS_label` may both be quoted UTF-8 names (`on("k8s.pod.name" == pod)`), supporting OTel-flavoured label names introduced by [PROM-28](https://github.com/prometheus/proposals/blob/main/proposals/0028-utf8.md).

#### Semantics — `group_left(dst <- src)`

* The RHS series's label `src` is copied into the result under the name `dst`.
* The RHS's original `src` is not added to the result under name `src`.
* Bare labels behave as today: `group_left(a)` ≡ `group_left(a <- a)`.
* Both `dst` and `src` may be quoted UTF-8 names.

#### Semantics — `group_right(src -> dst)`

* The LHS series's label `src` is copied into the result under the name `dst`.
* The LHS's original `src` is not added to the result under name `src`.
* Bare labels behave as today: `group_right(a)` ≡ `group_right(a -> a)`.
* Both `src` and `dst` may be quoted UTF-8 names.

In both arrow forms the **destination is at the arrowhead**; the source is at the arrowtail. Reading left-to-right, the arrow shows data flow from the source side toward the result. The arrow direction is the same as the modifier direction (`group_left` → arrow points left, `group_right` → arrow points right), so neither symbol is legal in the other modifier.

Each operator is scoped to its modifier: `==` is only legal inside `on(...)`, `<-` only inside `group_left(...)`, `->` only inside `group_right(...)`. The parser rejects the wrong operator in the wrong scope with a clear message.

#### Backward compatibility

Every currently-valid `on()` / `group_left()` / `group_right()` list keeps its meaning. The new operators are pure additions; no existing token's behaviour changes.

#### Quoted UTF-8 names

The grammar rule `grouping_label : maybe_label | STRING` in [`promql/parser/generated_parser.y:418-433`](https://github.com/prometheus/prometheus/blob/main/promql/parser/generated_parser.y) already accepts double-quoted UTF-8 names. The new rules accept them on either side of `==` and `=`:

```promql
* on("k8s.pod.name" == pod) group_left(cluster <- "k8s.cluster.name") target_info
```

### Worked examples

The original issue's example:

```promql
container_fs_reads_total{}
* on(pod) group_left
  label_replace(some_custom_pod_info{}, "pod", "$1", "exported_pod", "(.*)")
```

becomes:

```promql
container_fs_reads_total{}
* on(pod == exported_pod) group_left
  some_custom_pod_info{}
```

Read aloud: "Match `container_fs_reads_total` against `some_custom_pod_info` on `pod` (LHS) equal to `exported_pod` (RHS)."

Combined match + include rename:

```promql
container_fs_reads_total{}
* on(pod == exported_pod, namespace) group_left(node <- exported_node)
  some_custom_pod_info{}
```

Read aloud: "Match on `pod` ↔ `exported_pod` and on `namespace` on both sides; include `node`, sourced from RHS's `exported_node`."

OTel-flavoured `target_info` enrichment ([#14984](https://github.com/prometheus/prometheus/issues/14984)):

```promql
rate(http_server_request_duration_seconds_count[2m])
* on(job, instance) group_left(k8s_cluster_name <- "k8s.cluster.name")
  target_info
```

Users keep the conventional snake-case `k8s_cluster_name` on the result even when the ingested OTel resource attribute arrives as `k8s.cluster.name`.

`group_right` mirrored example — keep the RHS series as the "subject" and pull an info label in from the LHS, renaming on the way:

```promql
target_info
* on(job, instance) group_right(label_from_lhs -> exported_label)
  rate(http_server_request_duration_seconds_count[2m])
```

### Semantics — engine details

#### Match signature

`rangeEval` builds the per-side match signature in [`promql/engine.go:1447-1488`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go) by hashing each series's labels through one of two functions, keyed today by a single `MatchingLabels` slice:

```go
if matching.On {
	sigf = func(lset labels.Labels) string { return string(lset.BytesWithLabels(buf, names...)) }
} else { // "without"
	sigf = func(lset labels.Labels) string { return string(lset.BytesWithoutLabels(buf, names...)) }
}
```

For predicate-form items the engine needs the source label name to differ per side:

1. `VectorMatching` ([`promql/parser/ast.go:307-323`](https://github.com/prometheus/prometheus/blob/main/promql/parser/ast.go)) gains an optional parallel slice (e.g. `MatchingLabelsRHS []string`) aligned by index with the existing `MatchingLabels` (LHS-side names, also the result names). When unset, both sides use `MatchingLabels` — preserving current behaviour.
2. `rangeEval` produces a per-side `sigf`. The LHS uses `MatchingLabels`. The RHS reads labels by their per-index RHS source names but writes them into the signature buffer under the LHS canonical names. The cheap implementation rewrites RHS labels with a small `labels.Builder` once per series at the top of the binop, mutating only the labels referenced by the match key.

Producing canonically-named signatures on both sides keeps the rest of `VectorBinop` ([`promql/engine.go:3030-3194`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)) unchanged.

#### Result metric

`resultMetric` ([`promql/engine.go:3199-3240`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)) keeps LHS labels and overlays `Include` labels from the RHS. With the new operators:

* `on(a == b)`: LHS series already has `a` natively, and `enh.lb.Keep(matching.MatchingLabels...)` keeps `a`. RHS's `b` is *not* added to the result.
* `group_left(c <- d)`: the engine fetches RHS's `d` and writes it under name `c`. If `c` already exists on the LHS, the conflict-detection rule below applies. `Include` becomes an aligned pair of slices in `VectorMatching` (`Include []string` is the destination/result names; new `IncludeSource []string` is the source names on the "one" side).
* `group_right(d -> c)`: symmetric — RHS-side names take the "many" / result role after the internal swap; LHS's `d` is fetched and written under `c`.

#### Conflict detection

The engine should raise a clear error at evaluation time (or, when possible, at parse time) for:

1. **Same LHS canonical listed twice in `on(...)`.** `on(a == b, a == c)` — LHS's `a` cannot match two different RHS labels simultaneously. Reject statically.
2. **Same RHS source listed twice in `on(...)`.** `on(a == b, c == b)` — symmetric ambiguity. Reject statically.
3. **Mixed bare and predicate that collide.** `on(a, a == b)` — same canonical listed both bare and renamed. Reject statically.
4. **`group_x` rename `dst` collides with `on(...)` canonical with a different value.** `on(a == b) group_left(a <- e)` overlays `a` on the result with the RHS's `e` value while `a` was kept from the LHS. Self-collision; reject statically.
5. **`group_x` rename `dst` collides with an existing LHS label.** Mirror the existing one-to-one collision check in `promql/engine.go:3231`, which silently overwrites today; for the renamed form we error.
6. **`dst` is `__name__`.** `label_replace` permits writing `__name__`; this proposal does not, to keep join-time semantics aligned with the existing drop-of-metric-name rule for arithmetic operators. Reject statically.
7. **Wrong operator in wrong scope.** Each operator is legal only in one modifier. Parser rejects with a hint:
   * `on(a <- b)` or `on(a -> b)` → `"use '==' inside on(...)"`.
   * `group_left(a == b)` or `group_left(a -> b)` → `"use '<-' inside group_left(...)"`.
   * `group_right(a == b)` or `group_right(a <- b)` → `"use '->' inside group_right(...)"`.

Error messages follow the wording of the existing `"found duplicate series for the match group"` ([`promql/engine.go:3066`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)) and `"multiple matches for labels"` ([`promql/engine.go:3119`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)) messages.

#### Interaction with existing modifiers

* `bool`: orthogonal, unchanged.
* `fill` / `fill_left` / `fill_right` ([PROM-70](https://github.com/prometheus/proposals/blob/main/proposals/0070-binop-fill-modifier.md)): the rename only affects how matches are computed; fill semantics are unaffected. Synthesised filled-in series use `MatchLabels(matching.On, matching.MatchingLabels...)` ([`promql/engine.go:3167`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)), which already operates with the canonical names.
* `ignoring`: not compatible with `==`. Statically rejected by the parser.

### Equivalence to `label_replace`

For every join expressible with the new operators there is a (more verbose) `label_replace` form:

```promql
A * on(x) group_left(y) label_replace(label_replace(B, "x", "$1", "x_src", "(.*)"), "y", "$1", "y_src", "(.*)")
≡
A * on(x == x_src) group_left(y <- y_src) B
```

Modulo two intentional differences, both improvements:

1. The new form does *not* leave the original RHS label name on the resulting series. `label_replace` does, because it adds a new label without removing the source. Users typically wrap the join in `sum without(...)` to clean up; this proposal makes that wrapping unnecessary.
2. The new form raises errors on conflicts where `label_replace` silently overwrites.

### Implementation steps

1. **Lexer/parser** ([`promql/parser/lex.go`](https://github.com/prometheus/prometheus/blob/main/promql/parser/lex.go), [`promql/parser/generated_parser.y`](https://github.com/prometheus/prometheus/blob/main/promql/parser/generated_parser.y)). `==` (EQLC) is already lexed for value comparison. `<-` and `->` are not lexed today; add them as two-character operators next to the existing `<=`/`>=`/`</`/`>/` paths at `promql/parser/lex.go:468-487`. They are pure additions and do not conflict with any existing token (`<` and `>` continue to lex as `LSS`/`GTR` unless followed by `-`). Extend `grouping_label_list` to accept the predicate / binding shapes.
2. **AST** ([`promql/parser/ast.go`](https://github.com/prometheus/prometheus/blob/main/promql/parser/ast.go)). Add `MatchingLabelsRHS []string` (aligned with `MatchingLabels`) and `IncludeSource []string` (aligned with `Include`) to `VectorMatching`. Document the alignment invariant in the struct comment.
3. **Printer** ([`promql/parser/printer.go:148-189`](https://github.com/prometheus/prometheus/blob/main/promql/parser/printer.go)). Emit `lhs == rhs` for differing `on()` items, `dst <- src` for differing `group_left` items, `src -> dst` for differing `group_right` items; bare label otherwise. Round-trip property tests against the existing PromQL test suite.
4. **Evaluator** ([`promql/engine.go`](https://github.com/prometheus/prometheus/blob/main/promql/engine.go)). Per-side `sigf` in `rangeEval`. Conditional rename copy in `resultMetric`. Add unit + table-driven tests in `promql/promqltest/testdata/` covering: simple `on (a == b)`, multi-label match with mixed bare and predicate items, `group_left` rename, `group_right` rename, multiple renames, `dst` colliding with existing LHS label, `dst` equal to `__name__` (must error), renaming with quoted UTF-8 label names, interaction with `bool`, interaction with `fill` / `fill_left` / `fill_right`.
5. **Web UI grammar** ([`web/ui/module/lezer-promql/src/promql.grammar`](https://github.com/prometheus/prometheus/blob/main/web/ui/module/lezer-promql/src/promql.grammar)). Recognise `==` inside `on(...)`, `<-` inside `group_left(...)`, and `->` inside `group_right(...)`. Update `web/ui/module/codemirror-promql` autocompletion and linting (the linter should hint when the wrong operator is used in the wrong scope).
6. **Documentation.** Update [Operators / Vector matching](https://prometheus.io/docs/prometheus/latest/querying/operators/#vector-matching). Cross-link from [`label_replace`](https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace) pointing users to the new syntax when their use of `label_replace` is a pure rename.
7. **Release notes / migration.** Pure addition, no migration needed. Mention in the changelog under `[FEATURE]`.

### Open questions ("known unknowns")

* **Feature flag.** Gating the new syntax behind `--enable-feature=promql-experimental-functions` (as `info()` was — see [PROM-37 — Action Plan](https://github.com/prometheus/proposals/blob/main/proposals/0037-native-support-for-info-metrics-metadata.md)) for one or two releases gives downstream parsers time to catch up. Promote to stable once the wider ecosystem ships a compatible parser. Recommendation: **yes, experimental for one or two releases, then promote**.
* **Lezer/CodeMirror plugin versioning.** The web UI and the [Grafana PromQL CodeMirror plugin](https://github.com/prometheus/prometheus/tree/main/web/ui/module/codemirror-promql) need updating in lock-step with the parser to avoid red squiggles under the new operators.
* **Linting.** `promtool check rules` and Grafana's `promtool`-equivalent should hint at the new syntax when they detect a pure-rename `label_replace`. Out of scope of this proposal but worth a follow-up issue.

### How we will test and verify

* Round-trip tests: parse → print → parse must be a fixed point for every accepted query.
* Equivalence tests in `promql/promqltest/testdata/operators.test`: a representative join expressed both with the new operators and with `label_replace` must produce identical samples and labels (modulo the documented result-cleanup difference).
* Conflict tests: each of the seven rejection cases in [§ Conflict detection](#conflict-detection) has a dedicated parse-error or eval-error test.
* Benchmark: a join with 10k series where the rename is on the "many" side; compare `BenchmarkRangeQuery` against the `label_replace` form and against the `info()` form. Expectation: the new form is at least as fast as `label_replace`, since the rename only affects the per-step signature buffer rather than rebuilding `labels.Labels` for every series. Numbers reported via `benchstat` in the implementation PR (per the project's [PERF PR guidelines](https://github.com/prometheus/prometheus/blob/main/AGENTS.md#performance-work)).

### Risks

* **Conceptual overload of `==`.** `==` is already PromQL's numeric-equality operator (`metric == 5`). Inside `on(...)`, it now also means "label-name match condition between LHS and RHS series". Scoping by position (only legal inside `on(...)`'s list of comma-separated items) disambiguates for the parser, but readers must accept a second sense. We argue the overload is mild because in both cases `==` means "things compared for equality"; the only difference is what's being compared (label values vs. expression values). C, Java and most C-derived languages do the same: `==` in an `if` condition and `==` in a query expression are both "equality".
* **Arrow tokens new to PromQL.** `<-` and `->` are not used elsewhere in the language. Two-character operators next to the existing `<=`/`>=`/`</`/`>/` are a small, local lexer addition. Risk is small but real: clients that did not previously expect to see `<` followed by `-` inside a parenthesised list need to update.
* **Downstream parsers and dashboard tooling.** Third-party PromQL parsers exist (Thanos query planner, Mimir query frontends, prom-client libraries). Each must accept the new operators in `on(...)`/`group_left(...)`/`group_right(...)`. The change is purely additive; old parsers reject queries that use the new operators but continue to work for all other queries.
* **Position-based direction in `on(LHS == RHS)`.** The rule "left of the binary operator is LHS, right is RHS" is the same convention every PromQL user already applies. The remaining risk is a user who writes `on(exported_pod == pod)` (RHS-first) by mistake. The linter can flag cases where both names exist as labels on the *same* matrix involved in the binop.
* **Arrow direction.** The arrowhead always points to the destination — left for `group_left`, right for `group_right`. Users who internalise "arrow points the way data flows" get it correct on first read. The risk is the user who reads `<-` as "leftward becomes" generically; documentation and the linter should reinforce the "head points to destination" mnemonic.

## Alternatives

### 1. `source as alias` keyword in `on()` and `group_x()`

An earlier draft of this proposal extended the same lists with a SQL-style `as` alias:

```promql
A * on(exported_pod as pod, namespace) group_left(exported_node as node) B
```

Following the SQL `SELECT col AS alias` and Python `import foo as bar` convention: source on the left of `as`, canonical/result name on the right.

**Pros**

* One operator works for both match and rename — single mnemonic across `on()` and `group_left()`/`group_right()`.
* `as` is not currently reserved by the PromQL lexer ([`promql/parser/lex.go:108-150`](https://github.com/prometheus/prometheus/blob/main/promql/parser/lex.go)), so the keyword is free.
* Familiar to anyone who reads SQL, Python `import`, TypeScript `import { x as y }`, or Rust `use foo as bar`.

**Cons / why we don't prefer it**

* In `group_left(exported_node as node)` many readers interpret it as "the result label is `exported_node`, just like the source"; the assertion that the alias on the right is the destination is *correct* but takes a moment because PromQL has never had `as` before. The dual chosen syntax (`==` for match, `=` for rename) leverages C-family operator intuition that every programmer already has — `=` is assignment, `==` is comparison — so there is no new convention to internalise.
* `as` requires the lexer to learn a new keyword. Reserving the identifier `as` (even contextually) imposes a quoting requirement on UTF-8 labels that happen to be named `as`.
* The `as` direction works the same way in both `on()` and `group_x()`, but the *semantics* differ (match vs. copy). The chosen syntax mirrors that semantic split with two distinct operators, making the meaning explicit at the token level instead of relying on the reader's awareness of which modifier they're inside.

### 2. Per-side positional lists with `;` separator

Two parallel label lists per modifier; the semicolon splits LHS labels from RHS labels; positions align.

```promql
A * on(pod, namespace ; exported_pod, namespace) group_left(node ; exported_node) B
```

Backward-compat: `on(x, y)` ≡ `on(x, y ; x, y)`. Inspired by pandas `left_on=`/`right_on=` and dplyr `by = c("a" = "b")`.

**Pros**

* Position is unambiguous: before `;` is always LHS, after is always RHS.
* Reuses the existing `;` token, no new keyword.
* Scales nicely to many labels — `on(a, b, c ; a, b, d)` makes the one differing label visually obvious.
* Generalises trivially to label expressions later (positional alignment stays).
* Familiar to dataframe users (pandas, dplyr, Polars).

**Cons**

* Repetition when only one label needs renaming: `on(a, b, c, d ; a, b, c_src, d)` repeats three names just to rename one.
* `;` inside `()` is uncommon in PromQL; readers may misparse as a statement separator.
* Position alignment is *implicit* — reorder one list and the meaning silently changes, with no operator to anchor the pairing.
* Single-pair case (`on(pod ; exported_pod)`) reads less directly than `on(pod == exported_pod)`.
* Diff noise: any LHS reorder forces touching the RHS list.

### 3. Side-prefixed join predicates `$lhs.x == $rhs.y`

Labels carry an explicit side designator with a sigil prefix; `on()` content is a predicate.

```promql
A
* on($lhs.pod == $rhs.exported_pod, $lhs.namespace == $rhs.namespace)
  group_left($lhs.node = $rhs.exported_node)
  B
```

Long form `$left.`/`$right.` is equivalent. Borrowed from Kusto (`$left.x == $right.y`) and from LINQ (`on x.foo equals y.bar`).

Note: dot-free prefixes alone (bare `left.pod` / `right.pod`, without `$`) are **not viable** because `.` is a legal character in UTF-8 label names ([PROM-28](https://github.com/prometheus/proposals/blob/main/proposals/0028-utf8.md)); `left.pod` is ambiguous with a label literally named `left.pod`. The `$` sigil is required.

**Pros**

* Side annotation is explicit on every name; zero positional or directional guesswork.
* Natural extension path to the label expressions @ringerc asked for in [#15146](https://github.com/prometheus/prometheus/issues/15146#issuecomment-2458118035): `on($lhs.pod == lower($rhs.exported_pod))`, `on($lhs.a == $rhs.b OR $lhs.a == $rhs.c)`.
* `==` reads as a join condition exactly like SQL `JOIN ON a.x = b.y`.
* Generalises consistently to `group_left`/`group_right` and future modifiers without a per-modifier convention.

**Cons**

* `$` is a new sigil in PromQL; the lexer must learn it as a contextual token (sigil only inside `on(...)`/`group_x(...)`).
* Verbose for the common case where labels match. `on($lhs.pod == $rhs.pod, $lhs.namespace == $rhs.namespace)` instead of `on(pod, namespace)`. A bare-label shortcut for the same-name case is needed and that introduces a mixed grammar (bare names *and* sigil predicates).
* Two sigil aliases (`$lhs` / `$left`, `$rhs` / `$right`) is a bikeshed.
* Bigger parser change than the chosen syntax: `on(...)` becomes an expression sub-grammar.

This alternative is the right one to revisit if label-expression joins become a goal. Until then, the chosen syntax delivers the same simple cases with less syntax.

### 4. A `label_rename(v, "dst", "src", ...)` function

A variadic syntactic sugar over `label_replace(v, "dst", "$1", "src", "(.*)")`, proposed by both @npazosmendez and @ringerc in [#15146](https://github.com/prometheus/prometheus/issues/15146).

```promql
container_fs_reads_total{}
* on(pod) group_left
  label_rename(some_custom_pod_info{}, "pod", "exported_pod")
```

**Cons / why we don't prefer it**

* The query body is still cluttered with the join's "plumbing" (a function call wrapping the RHS) rather than the join itself.
* It doesn't compose well with `group_left(dst = src)` — to rename an included label, the user would need to pre-rename it with `label_rename` and then accept that the original label leaks into the result, requiring a `sum without`.
* It still treats joins as a foreign concept that needs labels prepared beforehand, instead of teaching the join itself to be label-name-aware.

`label_rename` could still be added as a complement (cheaper than `label_replace`, useful outside a join). It is out of scope for this proposal but is not foreclosed.

### 5. A `with (...)` outer-rename expression

Proposed by @colega in [#15146](https://github.com/prometheus/prometheus/issues/15146):

```promql
container_fs_reads_total{}
* on(pod) group_left(info_label)
  with (exported_pod as pod) (some_custom_pod_info{})
```

**Pros**: composable with any future label transformation; resembles SQL `WITH` and gives a foundation for a future query-fragment / `let` mechanism ([#11609](https://github.com/prometheus/prometheus/issues/11609), [#6146](https://github.com/prometheus/prometheus/issues/6146)).

**Cons**:

* The reader still has to mentally hop from `on(pod)` to `with (...)` to know what is happening on the right.
* It is a new top-level expression form with grammar precedence implications (does it bind tighter than `or` or only group selectors?). More invasive to the parser than operators inside `on(...)`.
* Without parentheses (`with (...) <selector>`), ambiguous around offsets and `[5m]` ranges.

A `with` expression is a strictly more powerful future feature that could subsume part of this proposal, but adopting it now would push back the simple case (which is the case 95% of users hit) behind a larger design.

### 6. Selector-level inline relabel (`{src -> dst}`)

Attach the rename to the selector inside the brace block:

```promql
A * on(pod) group_left(node) some_custom_pod_info{exported_pod -> pod, exported_node -> node}
```

**Cons**

* Doesn't compose with non-selector RHS — subqueries, function calls, vector aggregations. Need a postfix `(...){...}` wrapper which then reads awkwardly.
* Overloads the brace block, which already carries label matchers (`{a="b"}`) and native-histogram literals (`{{ ... }}`). Distinguishing `{a="b"}` from `{a -> b}` is by operator only — easy to miss.
* The rename now lives at the *operand* site rather than at the join site, splitting the cognitive payload of a join across two places.

This is essentially a `label_rename` function in different clothing, with stronger composition limits. Not pursued.

### 7. `ignoring` with rename

We considered allowing `ignoring(a == b)` to mean "ignore `a` on the LHS and `b` on the RHS". Rejected:

* `ignoring` removes labels from the match key; the names of removed labels don't propagate to the result, so the per-side naming has no observable effect.
* The semantics are confusing: `ignoring(a == b)` reads as "match `a` against `b` and then ignore" — meaningless. Reject statically.

### 8. Do nothing, recommend recording rules

Pre-materialising the renamed RHS as a recording rule sidesteps the problem at ingest time. It works but:

* Increases TSDB index size (the renamed metric is fully indexed).
* Adds evaluation latency.
* Multiplies storage by the number of renames.
* Doesn't help dashboards built against existing series.

Recording rules are appropriate for hot pre-aggregations, not for shape-shifting label names of an entire metric.

## Action Plan

* [ ] Land the grammar/parser changes behind `--enable-feature=promql-experimental-functions` for one or two releases, then promote.
* [ ] Update `promql/parser/ast.go`, `printer.go`, and `prettier.go`.
* [ ] Implement evaluator changes in `promql/engine.go` (per-side `sigf` in `rangeEval`, conflict checks in `resultMetric`).
* [ ] Add `promql/promqltest/testdata/operators.test` cases for the new syntax (including equivalence with `label_replace` and each conflict case).
* [ ] Update the Lezer/CodeMirror grammar (`web/ui/module/lezer-promql`) and CodeMirror PromQL linter (`web/ui/module/codemirror-promql`); the linter should hint when the wrong operator is used in the wrong scope.
* [ ] Documentation: `/docs/querying/operators.md` and a cross-link from `/docs/querying/functions.md#label_replace`.
* [ ] Optional follow-up: introduce a complementary `label_rename` function (separate proposal).
* [ ] Optional follow-up: a `with` / `let` expression for query reuse (separate proposal, references [#6146](https://github.com/prometheus/prometheus/issues/6146) and [#11609](https://github.com/prometheus/prometheus/issues/11609)).
