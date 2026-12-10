# Query Forge

Here is a query and the work each plan does to answer it:

```sql
SELECT a.segment, COUNT(*) AS n, SUM(e.value) AS total
FROM accounts a JOIN events e ON a.id=e.account_id
JOIN marks m ON e.account_id=m.account_id
WHERE m.tag='keep' AND e.value>=10
GROUP BY a.segment;
```

In the [saved plan comparison](explain/demo.json), both executors return the same two groups. The reference checks 100,644 nested-loop pairs; the optimized plan builds 31 hash rows and makes 805 probes. With projection pushdown it materializes 2,568 cells instead of 5,132. Because the filters run earlier, predicate applications go up from 99 to 1,204. The counters measure different kinds of work; they are not a latency ratio.

## Inspect a plan

```bash
python -m pip install -e .
python -m query_forge demo --output artifacts/plan-comparison.json
python -m query_forge explain --sql "SELECT COUNT(*) FROM events WHERE value IS NOT NULL"
python -m query_forge query --sql "SELECT account_id, SUM(value) FROM events GROUP BY account_id LIMIT 5"
python -m unittest discover -s conformance -v
```

Query Forge needs Python 3.11 or newer and nothing outside the standard library. `--reference` keeps the original join order and uses nested loops; `--batch-size` sets the operator batch size. The CLI uses a seeded catalog. For other data, build typed `Table` snapshots and pass them to `Engine`. SQL written by an agent goes through the same parser and binder as any other input.

## Compilation and execution

```mermaid
flowchart LR
  S[SQL] --> L[Lexer and parser]
  L --> B[Column and type binding]
  B --> P[Predicate and projection pushdown]
  P --> J[Connected bushy join search]
  J --> E[Batch relational operators]
  E --> R[Rows and work counts]
  B --> N[Nested-loop reference]
  N --> C[Bag comparison]
  R --> C
  Q[SQLite oracle] --> C
```

The grammar covers selected columns or unqualified `*`, aliases, inner equijoins, comparisons, NULL predicates, boolean expressions, five aggregates, grouping, and LIMIT. It excludes ordering, outer joins, subqueries, DDL/DML, arbitrary functions, and text/numeric affinity coercion. Unsupported SQL fails with an error; the engine never hands it to SQLite or to Python evaluation.

A comparison with NULL yields UNKNOWN, and filters keep only rows where the condition is TRUE. Hash buckets skip NULL keys and keep duplicate cross products. NULL grouping keys form one group. A global aggregate over empty input returns one row, with COUNT zero and the other results NULL; a grouped aggregate over empty input returns no rows.

## Numeric aggregates and LIMIT

Join order can change floating-point rounding, and it can decide whether an intermediate integer sum overflows. SUM and AVG therefore use exact accumulators with conservative order-stability certificates. INTEGER SUM bounds the positive and negative subtotals separately. Floating-point aggregation needs a common binary grid on which the scaled absolute subtotal fits in 53 bits and the absolute-value bound stays finite.

Both plans reject `1e16,-1e16,1` and some decimal sequences that SQLite accepts. The certificate is intentionally narrower than arbitrary finite SQL aggregation. It prevents a join rewrite from silently changing the answer. The [SQL and numeric contract](manual/sql-and-numeric-contract.md) derives the rule.

LIMIT without ORDER BY does not specify which rows come back. The differential checks test the row count and duplicate-aware membership in the unlimited SQLite result, and they make no assumption about SQLite's physical row order.

## Repository guide

```text
src/query_forge/syntax.py        lexer, grammar and expression nodes
src/query_forge/engine.py        typed plans, DP search and batch operators
conformance/                    SQLite, NULL, duplicate and numeric cases
catalogs/                       seeded catalog reference
explain/                        actual plans and comparison reports
manual/                         grammar, optimizer math and findings
tools/review_mutations.py        targeted NULL and multiplicity regressions
tools/check_engine.py            repository checker
```

The [plan-work record](manual/plan-work-counts.md) includes 75 seeded differential queries, with catalog analysis reported separately. The [conformance findings](manual/conformance-findings.md) cover randomized checks and cancellation regressions. Operators pass Python batches to each other and do not use native SIMD vectors. Hash joins keep the build side in memory, and there is no spill, index, distributed backend, or host resource sandbox.
