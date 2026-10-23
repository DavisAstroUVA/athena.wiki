### MPI Parallelization
Athena++ is parallelized using the standard Message Passing Interface (MPI). To enable it, configure the code with the `-mpi` option. The Monte Carlo module uses the same domain decomposition as the rest of Athena++: each rank owns a set of `MeshBlock`s, and each `MeshBlock` has a `MonteCarloBlock` holding the fluid state in cgs units, the photons currently inside it, the radiation moments accumulated in its cells and its own random-number stream. A run needs at least as many blocks as ranks, so the `<meshblock>` size has to be chosen with the rank count in mind; a problem generator that reads a snapshot (`grid_from_file`) takes the block structure from the file.

To start simulations, launch the code with the MPI launcher of the system:

    mpirun -np 64 athena -i athinput.example

A build with `-mpi` runs on one rank as a singleton without the launcher.

#### Emission and sample counts
The `nphot` samples of an interval are distributed over the ranks in proportion to the emission the blocks on each rank hold (a multinomial draw), and within a rank over its blocks the same way, so every cell's share of the samples is what the weighting scheme prescribes (see [[Sampling and Weighting]]). The run report prints the totals of samples emitted, escaped, absorbed and destroyed summed over ranks.

#### Photon exchange
A photon that leaves its block is handed to the neighbouring block, on the same rank or on another. The transport loop exchanges photons between ranks while transporting (`rank_exchange = true`, the default) rather than only between sweeps, and ends an interval when every rank agrees that no photon is in flight. The number of photons a rank holds at once is capped by `max_resident_photons` (default one million): emission pauses on a rank that reaches the cap until transport has reduced the count, which bounds the memory in runs where many photons are emitted into optically thick gas. `max_resident` in a `phlist` output block caps the escaped photons buffered before a list is written.

Because photons arrive at a block in an order that depends on timing, a run on several ranks is not bitwise reproducible from one execution to the next, and the random draws are consumed in an order that depends on the arrival order; the results are statistically equivalent. A one-rank run reproduces its photon lists exactly.

#### Outputs in parallel
Mesh-based outputs (the radiation moments) are written as in the rest of Athena++, one file per output. Photon lists are written by every rank, as `problem.out1.proc<rank>.<output>.list`, each holding the photons that escaped from that rank's blocks; the analysis tools read any number of them together, so joining is not required (see [[Photon List Analysis]]). Spectrum outputs are reduced to one file per output.

#### Load balancing
Ranks hold different amounts of transport work, since the cost of a block is set by its optical depth rather than its cell count. The module measures each block's transport time and can redistribute blocks between ranks through the mesh's load balancer, between output intervals and within a transport; see [[Load Balancing]].

#### Memory
Each rank holds its blocks' fluid arrays, moments and photons. On a two-million-cell spherical-polar mesh with Compton scattering and table opacities, 48 ranks used 0.4 to 0.6 GB per rank, and with the two-band split's per-cell arrays 0.6 GB; with fewer ranks each holds more of the mesh. `<opacitytable> table_storage = global` keeps the table opacities out of the per-cell arrays where that matters (see [[Table Opacities]]).

#### OpenMP
Configuring with `-omp` compiles the OpenMP build of Athena++; the Monte Carlo transport loop is not threaded, and MPI over blocks is the parallelism to use.
