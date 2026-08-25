# ontology-3-015

This branch records the completed clean-room execution tracked by
https://github.com/hh9527/telora/issues/133.

## Final state

- Artifact DAG: `complete=true`, `quiescent=true`
- Execution workspace: `/tmp/oc-exp-ontology-3-015-9y308uxx/ws`
- Runtime: OpenCode with five long-lived roles, generated from the portable Telora plan
- Aggregate active time: 6,015,826 ms
- Aggregate fresh tokens: 1,214,381
- Host interventions: 13, all recorded under `execution/host-interventions/`
- Produced code: 4,795 lines across 27 files
- Produced documents: 1,834 lines across 13 files

## Task metrics

| Role | Tasks | Task wall time | Fresh tokens | Telora commands | Longest thinking |
| --- | ---: | ---: | ---: | ---: | ---: |
| A1 | 2 | 1,654.348 s | 231,313 | 72 | 355.595 s |
| A2 | 5 | 2,161.066 s | 378,877 | 134 | 251.149 s |
| A3 | 8 | 1,617.886 s | 369,517 | 100 | 118.404 s |
| A4 | 4 | 436.346 s | 120,900 | 16 | 86.113 s |
| A5 | 17 | 236.763 s | 56,403 | 0* | 22.733 s |

`A5` used the fixed `just make-query` wrapper. The current metric matcher records direct Telora
commands but does not recognize that wrapper, so the displayed zero is not an execution count.
The role transcript records 12 fixed-query validations across qualification and production work,
including failed candidates used for diagnosis.

## A5 production results

1. Delivered packages by carrier, July 2026, East China, Top 5: succeeded.
2. Units shipped by service, April-June 2026, Gold customers, Top 3: succeeded.
3. Product-category scale: rejected the unsafe package measure, then used the explicitly allowed
   units-shipped fallback and succeeded.
4. Missing region: requested clarification; succeeded after Host supplied East China.
5. Missing end month: requested clarification; succeeded for the inclusive January-June range.
6. Orders by product category: faithfully rejected after `dimension not safely reachable`.
7. Lost-delivery exception: faithfully rejected after `unauthorized dimension`.
8. Ambiguous fulfillment volume: requested a business metric; succeeded after selecting delivered
   packages.
9. Ambiguous recent period and importance: requested both values; succeeded for May-July 2026 and
   delivered packages.
10. Ambiguous category performance: requested a metric; succeeded with units shipped and the
    canonical `North` region value.

All successful answers produced parameterized SQL and non-empty bindings. Clarification responses
did not modify `intent.json` or execute a guessed candidate.

## Findings

- QueryBuilder initially could not order by aggregate projections; A1 fixed it after A2/A3 review.
- The eDSL initially excluded textual range filters; A2 fixed it after A3 review.
- The A5 Host scaffold still described the older QueryRequest contract. It was aligned with A3's
  public `Request` before qualification.
- `resume --force` successfully recreated missing role sessions, but automatic pull wake-up remains
  inconsistent across roles.
- Qualification was temporarily contaminated when Host used the editable intent file for a gate
  test. The artifact was revoked and the file reset; both attempts remain visible in task history.
- Independent language/runtime findings are tracked by Telora issues #135, #136 and #137. The
  adapter permission issue found in the invalid pre-run is tracked and resolved by #134.

The portable experiment plan remains in the Telora repository. This branch is evidence only and is
not an input to future executions.
