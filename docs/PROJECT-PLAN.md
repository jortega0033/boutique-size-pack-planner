# Boutique Size Pack Planner

Phase 1 of [the program](https://github.com/jortega0033/boutique-size-pack-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| See what fits the budget | Check exact pack prices and quantity limits | A and B use all seven cents |
| Fill the important sizes | Weight covered demand and show all gaps | The worked order leaves one M short |
| Share a purchase decision | Save and export the source pack list and chosen counts | Browser and export show the same order |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 uses up to eight sizes, 14 pack types, integer prices and an entered upper limit per pack. A state budget yields an unfinished result when reached.

### Core method

1. Each pack type has price, size counts and an available quantity. Each size has target demand and a nonnegative coverage weight. Normalize missing size counts to zero. Reject negative counts, zero price and duplicate pack keys.
2. Process pack types in sorted order. A state has spent cents, demand coverage clipped per size, and accumulated surplus. Extend by each allowed number of packs within budget. Add new surplus whenever coverage plus incoming units exceeds its target. Keep the lowest surplus for equal spent and coverage, then use a stable pack-count witness tie.
3. At the end maximize weighted covered demand, then minimize surplus and spend. Backtrack the pack quantities and independently recompute raw counts and all objective values. An exhaustive small reference enumerates quantity vectors without state compression.

### Data contracts

- Purchase case has budget, per-size demand and weights, and pack IDs with price, quantities and availability limit.
- Result has ordered pack counts, raw size quantities, clipped coverage, shortage, surplus, spent cents and proof status.

### Local workflow and failure boundaries

Open the worked pack catalog, compare the two budgets and export the selected purchase with its size gaps. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Demand S=2, M=3, L=1 and weights 1,2,1. Pack A has (1,2,0) for four cents and B has (1,0,1) for three cents. Each can be bought once. Budget seven buys A and B, covers (2,2,1), and leaves one M missing.
2. Budget three buys B only. Budget zero yields no packs and all six units missing.
3. A pack that pushes a size above demand counts extra units as surplus. Extra units do not raise coverage.

Match exact weighted coverage, surplus and spend on 300 exhaustive cases. The main example buys A and B and leaves one medium short.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/boutique-size-pack-planner/issues/1) lists the finish line. Estimated effort is 87 engineer hours.

1. Match exact weighted coverage, surplus and spend on 300 exhaustive cases. The main example buys A and B and leaves one medium short.
2. Verify every returned pack witness, including budget and availability. A capped run marks the result unfinished.
3. In offline Chrome, compare the seven-cent and three-cent budgets, save and reopen one order and export the same quantities.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 BP-01 Define size demand, budget and pack inputs | The current scaffold | 13 |
| 2 | #3 BP-02 Build exact purchase-state transitions | #2 BP-01 | 16 |
| 3 | #4 BP-03 Choose and verify the best purchase | #3 BP-02 | 18 |
| 4 | #5 BP-04 Compare exhaustive purchase quantities | #2 BP-01 | 14 |
| 5 | #6 BP-05 Build the shop order comparison screens | #4 BP-03 | 13 |
| 6 | #7 BP-06 Connect offline order replay and export | #5 BP-04, #6 BP-05 | 13 |

Freeze inputs in BP-01. The engine follows BP-02 and BP-03. Reference work in BP-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
