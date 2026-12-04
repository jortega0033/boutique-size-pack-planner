# Architecture

Use exact whole cents, size counts and nonnegative coverage weights. A candidate has spent cents, weighted demand covered and units over demand. A point dominates another if it spends no more, covers at least as much and has no more surplus, with at least one strict improvement. Return the complete nondominated set for the maximum entered budget. Slice it at any smaller budget to show feasible trade-offs. The engine and independent reference read the same input shapes. Keep their calculations separate. The browser uses the saved revision for inspection and export.

| Path | Ticket | Phase | Responsibility |
| --- | --- | ---: | --- |
| `boutique_size_pack_planner/catalog.py` | #2 BP-01 | 1 | Define exact inputs and purchase states. |
| `boutique_size_pack_planner/states.py` | #2 BP-01 | 1 | Define exact inputs and purchase states. |
| `boutique_size_pack_planner/optimizer.py` | #3 BP-02 | 1 | Search with exact bounds and dominance. |
| `boutique_size_pack_planner/certificate.py` | #4 BP-03 | 1 | Build the frontier certificate and checker. |
| `boutique_size_pack_planner/oracle.py` | #5 BP-04 | 1 | Run the independent 300-case exhaustive reference. |
| `boutique_size_pack_planner/frontier.py` | #6 BP-05 | 1 | Build the budget frontier and scale benchmarks. |
| `boutique_size_pack_planner/benchmark.py` | #6 BP-05 | 1 | Build the budget frontier and scale benchmarks. |
| `boutique_size_pack_planner/browser.py` | #7 BP-06 | 1 | Build the thin offline viewer and export. |
| `boutique_size_pack_planner/verification.py` | #7 BP-06 | 1 | Build the thin offline viewer and export. |

The scaffold entry point starts a loopback server and serves its static page. The planned modules name their implementation tickets. See the [phase 1 plan](PROJECT-PLAN.md) for the engine contracts and fixture values.
