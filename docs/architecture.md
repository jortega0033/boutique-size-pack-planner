# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `boutique_size_pack_planner/server.py` | BP-01 | Loopback entry point and static resource allowlist. |
| `boutique_size_pack_planner/catalog.py` | BP-01 | Define size demand, budget and pack inputs. |
| `boutique_size_pack_planner/states.py` | BP-02 | Build exact purchase-state transitions. |
| `boutique_size_pack_planner/optimizer.py` | BP-03 | Choose and verify the best purchase. |
| `boutique_size_pack_planner/oracle.py` | BP-04 | Compare exhaustive purchase quantities. |
| `boutique_size_pack_planner/browser.py` | BP-05 | Build the shop order comparison screens. |
| `boutique_size_pack_planner/verification.py` | BP-06 | Connect offline order replay and export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
