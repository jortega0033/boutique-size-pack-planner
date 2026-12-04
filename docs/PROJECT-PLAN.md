# Boutique Size Pack Planner

Phase 1 of [the program](https://github.com/jortega0033/boutique-size-pack-planner/issues/8). The engine is planned. The runnable scaffold is available now.

## Product requirements

| User story | First-release behavior | Evidence |
| --- | --- | --- |
| As a boutique owner, I want to see the trade-offs at each budget | Find the full frontier over spend, weighted coverage and surplus | Every budget slice agrees with exhaustive reference results on 300 small cases |
| As a boutique owner, I want to trust each purchase choice | Supply a valid quantity witness and a certificate that independently checks its inclusion and the coverage of the frontier | All published complete certificates pass the independent checker |
| As a boutique owner, I want to share a selected order | Save the exact frontier and export the selected sizes and pack counts from offline Chrome | The saved revision and export agree after restart |

## Technical design

### Runtime and boundaries

Use Python 3.12 and the standard library. The local browser scaffold runs on 127.0.0.1. SQLite stores immutable scenario revisions and exact saved results.

Phase 1 targets 200 size lines and 60 pack types with bounded counts and one fixed integer price per pack. It returns an unfinished status when a cap is reached. Supplier tiers and restock rounds are later work.

### Core method

1. Use exact whole cents, size counts and nonnegative coverage weights. A candidate has spent cents, weighted demand covered and units over demand. A point dominates another if it spends no more, covers at least as much and has no more surplus, with at least one strict improvement. Return the complete nondominated set for the maximum entered budget. Slice it at any smaller budget to show feasible trade-offs.
2. Branch in stable pack order over each integer quantity up to availability. Bound a subtree by current spend and surplus as lower bounds and optimistic remaining weighted coverage as an upper bound. Prune when a verified reachable point strictly dominates the optimistic tuple. At the same next pack and clipped coverage state, merge higher spend or surplus states only with a checked covering state. Keep canonical quantity vectors for objective ties.
3. Record a certificate for every frontier point with its quantities and a shared complete search proof. The proof covers every legal quantity branch by a checked leaf, budget rejection, dominance witness or previously covered state. Ensure state references point back to an existing checked record with the same remaining choices. A separate checker reconstructs objective values, bounds, branch coverage and the final frontier without calling the production optimizer.
4. If pack types touch disjoint size groups, compute exact component frontiers and then join them under the shared budget. Coverage, spend and surplus add across groups. Check the component partition and each multiplication-and-filter frontier transition in the same certificate. A node, support or time cap exports an unfinished result with feasible points and unresolved bounds.

### Data contracts

- Purchase case has budget, per-size demand and weights, and pack IDs with whole price, fixed size quantities and a maximum count.
- Frontier result has ordered trade-off points, witnessed choices, per-size gaps, proof status and certificate reference. The proof records finite branch coverage and each pruning reason.

### Benchmark case

Use BP-Large with 20 disjoint product groups of 10 size lines, three pack types in each group and a shared 160-cent budget. Within a group the three packs cover size indices 0 to 3, 3 to 6 and 6 to 9 at one unit each. Prices are 3, 4 and 5 cents, and each type is available twice. Use per-size demand two and weights that cycle through 1, 2 and 3. Check phases 0 and 1 of the weight cycle as two generated inputs. Phase 1 targets a complete certified frontier within 120 seconds per case on the recorded CPU. Record Python version, CPU, peak states, frontier size and independent certificate result.

### Local workflow and failure boundaries

Run the exact optimizer and the separate certificate checker through local commands. Chrome is a thin viewer. Save the input, full frontier, chosen budget slice and exact witnesses. Reopen after restart and export the same view and certificate references.

## Verification fixtures

These are expected results for the future engine. Keep the fixture expectations independent of production code.

1. Demand S=2, M=3, L=1 and weights 1,2,1. Pack A has (1,2,0) for four cents and B has (1,0,1) for three cents. At budget seven the frontier (spend, weighted coverage, surplus) is (0,0,0), (3,2,0), (4,5,0), (7,7,0). The last point buys both and leaves one M missing.
2. At budget three the frontier retains the empty choice and B. Extra units above demand add surplus without raising weighted coverage.
3. Changing a pack count or omitting a proof branch makes the independent checker fail. A run that hits its cap is unfinished.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/boutique-size-pack-planner/issues/1) lists the finish line. Estimated effort is 118 engineer hours.

1. Match exact coverage, surplus, spend and the full frontier on 300 independently enumerated small cases. Check every integer budget on the main example.
2. Accept every complete certificate with the independent checker and reject a tampered witness or missing branch. A capped run reports unfinished with feasible points.
3. Complete and verify two generated BP-Large cases of 200 size lines and 60 pack types within 120 seconds each on the recorded CPU.
4. In offline Chrome, inspect a budget slice, save, reopen and export the same points and witness. Run the Python suite on Linux and Windows.

| Ticket | Work | Prerequisites | Estimated hours |
| --- | --- | --- | ---: |
| #2 BP-01 | Define exact inputs and purchase states | Current scaffold | 17 |
| #3 BP-02 | Search with exact bounds and dominance | #2 | 22 |
| #4 BP-03 | Build the frontier certificate and checker | #3 | 22 |
| #5 BP-04 | Run the independent 300-case exhaustive reference | #3 | 20 |
| #6 BP-05 | Build the budget frontier and scale benchmarks | #4, #5 | 21 |
| #7 BP-06 | Build the thin offline viewer and export | #6 | 16 |

BP-01 fixes states and exact inputs. BP-02 provides the bounded search. BP-03 builds the checker while BP-04 compares against independent enumeration. BP-05 covers the finished frontier and benchmarks, and BP-06 exposes the offline viewer.
