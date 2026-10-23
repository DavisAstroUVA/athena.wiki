### Load Balancing
The cost of transporting a block's photons is set by its optical depth, not its cell count, so a domain decomposition that balances cells leaves some ranks with most of the work. The module measures every block's transport time, adds it to the mesh's per-block cost, and lets the mesh's balancer redistribute blocks between ranks so that the predicted cost of the busiest rank is as small as possible; the photons resident on a block, its moment arrays and its random-number state move with it. Costs are measured, not modelled, so the first transport of a run starts with whatever layout the mesh built, and every later decision uses what the previous transport cost. The full account is the [load-balancing guide](pdf/load_balancing_guide.pdf).

Two things follow. The layout can only improve once a transport has been timed, so a run of one output interval gains nothing unless a cost file from an earlier run or the photon-count guess below is given. And costs are comparable only when the work per photon is stationary, which holds for a static run over its intervals and for the repeated transports of a dynamic run.

#### The two cadences
**Between output intervals**, with the mesh's own keys in `<loadbalancing>`: at the start of each transport the mesh compares the most expensive rank against the mean, and if `interval` transports have passed since the last check and the busiest rank costs more than (1 + `tolerance`) times the average, it repartitions. In a static run each output interval is one transport, so `interval = 1` considers a redistribution at every interval with the costs of the one just finished.

**Mid-transport**, enabled by `lb_check_interval > 0` in `<montecarlo>`: in the asynchronous loop (the MPI production case) a check happens each time `lb_check_fraction` of the interval's photons have finished since the last one; in the synchronous loop every `lb_check_interval` rounds. A check gathers the block costs, every rank evaluates the same partition, and a redistribution is taken only if the predicted busiest rank improves by at least `lb_min_gain`, at most `lb_max_per_transport` times per transport. Before a mid-transport move the ranks drain: they stop transporting, deliver the photons in flight, and make the collective call only when every rank reports the same sent and received totals twice in a row. With `nout > 1` the counters are local to each interval.

#### The keys
| key | default | meaning |
|---|---|---|
| `<loadbalancing>` | | |
| `balancer` | `default` | `automatic` balances on measured cost; `default` turns balancing off |
| `tolerance` | 0.5 | a between-interval redistribution needs the busiest rank above (1 + `tolerance`) times the mean |
| `interval` | 10 | transports between between-interval checks; set 1 for a static run with several outputs |
| `cost_file` | none | read block costs from this file before the first transport and write them after each, so a rerun starts balanced |
| `<montecarlo>` | | |
| `lb_initial` | `none` | `photons`: with no costs on hand, balance the first transport on each block's share of the photons to emit; useful with `weights = equal` or `biased`, where that share follows the emission, and does nothing with `weights = emission` |
| `lb_check_interval` | 0 | enables mid-transport checks; in the synchronous loop, the rounds between them |
| `lb_check_fraction` | 0.1 | asynchronous loop: fraction of the interval's photons finished between checks |
| `lb_max_per_transport` | 4 | cap on redistributions within one transport |
| `lb_min_window` | `lb_check_interval` | synchronous loop: rounds after a redistribution before the next check |
| `lb_min_gain` | 0.05 | required fractional improvement of the predicted busiest rank |
| `lb_partition` | `optimal` | contiguous partition of the block list: `optimal` minimises the busiest rank exactly, `greedy` is the mesh's cheaper heuristic |
| `lb_cost_decay` | 1.0 | after a check that keeps the layout, multiply the accumulated costs by this; below 1 forgets old cost |
| `lb_report` | `false` | print the per-rank and per-block cost report after each transport and the cost of each move |
| `lb_test_repack`, `lb_test_costs` | `none`, `measured` | test knobs; leave at their defaults |

#### Recommended settings
Static run with several output intervals:
```
<loadbalancing>
balancer  = automatic
tolerance = 0.2
interval  = 1
cost_file = costs.dat

<montecarlo>
lb_initial        = photons
lb_check_interval = 1
lb_check_fraction = 0.1
lb_report         = true
```
The first interval runs on the photon-count guess or the cost file, the mid-transport checks catch the imbalance within it, and every later interval starts from measured costs. Keep `lb_report` on until the busiest rank is within a few tens of percent of the fair share. `tolerance = 0.5` is the hydro default and is loose for a transport dominated by a few blocks.

Single output interval: between-interval balancing never fires; use a `cost_file` from an earlier run of the same snapshot, else `lb_initial = photons` with the mid-transport checks.

Dynamic run: each cycle is a transport, `interval` counts cycles, costs accumulate unless `lb_cost_decay` is below 1, and the mid-transport machinery is not used.

#### What to expect
* A move carries each block's random-number state, so a balanced run is not bitwise equal to an unbalanced one; spectra agree within noise and photon counts are conserved exactly. The report prints the sent and received totals of every move.
* A move costs a collective and the transfer of every resident photon of the blocks that move; `lb_min_gain` keeps moves from being made for less than they cost.
* The partition is contiguous in the block list, so one very expensive block cannot be split and the best achievable busiest rank is at least that block's cost; the per-block report shows whether the imbalance is one block or many.
* Table opacities, the importance and escape tables of biased sampling, and the two-band arrays are rebuilt on the receiving rank, so every generator can be balanced (`repack_equivalence.py` holds a repacked run byte-identical to the plain one). User block data (`ruser_meshblock_data`) is not carried; a generator that keeps state there rebuilds it in `UserWorkAfterRebalance`.
