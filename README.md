# Boutique Size Pack Planner

Small clothing shop size pack purchasing. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8860/ in Chrome.

    python -m boutique_size_pack_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline exact purchase frontier over budget, weighted size coverage and surplus. Give every point a checked certificate and extend the model to supplier tiers, availability and later restock rounds.

**Score.** Count wrong frontier points, invalid certificates and incorrect budget slices against exhaustive small references. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Prove the full boutique size-pack trade-off frontier. Match exact coverage, surplus, spend and the full frontier on 300 independently enumerated small cases. Check every integer budget on the main example. | 118 | [#1](https://github.com/jortega0033/boutique-size-pack-planner/issues/1) |
| 2 | Supplier quantity tiers. Sixty tiered cases match exhaustive price and capacity results. | 89 | [#9](https://github.com/jortega0033/boutique-size-pack-planner/issues/9) |
| 3 | Alternative product packs. Seventy multi-product pack cases reproduce the optimum. | 88 | [#10](https://github.com/jortega0033/boutique-size-pack-planner/issues/10) |
| 4 | Restock rounds. Fifty time-based outcomes match independent price and coverage models. | 92 | [#11](https://github.com/jortega0033/boutique-size-pack-planner/issues/11) |
| 5 | Pinned and amended orders. One hundred edits preserve the chosen purchase commitments. | 88 | [#12](https://github.com/jortega0033/boutique-size-pack-planner/issues/12) |
| 6 | Purchase comparison bundles. Thirty archived orders replay exact price, size and supply evidence. | 90 | [#13](https://github.com/jortega0033/boutique-size-pack-planner/issues/13) |

Phase 1 is estimated at 118 engineer hours. The full program is estimated at 565 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/boutique-size-pack-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
