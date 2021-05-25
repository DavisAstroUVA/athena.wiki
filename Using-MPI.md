### MPI Parallelization
Athena++ is parallelized using standard Message Passing Interface (MPI-2). To enable this, configure the code with `-mpi` option. The time-dependent version of Athena++ implements parallelization via domain decomposition but the current Monte Carlo reads in the entire grid as a single domain and then distributes photon sample integrations across processes.  This means that each process needs its own copy of the simulation grid, which can become memory prohibitive for large simulation domains. (Shared memory via OpenMP was abandoned due to poor efficiency in testing.) Work is underway to transition to a domain decomposition based parallelization of the Monte Carlo module.

Each MPI process owns its own MonteCarloBlock, which has a copy of the MeshBlock quantities needed for integrating photon samples.  Currently a single manager process directs other process and handles output and initialization. The manager process assigns photon blocks to worker processess as they are completed and keeps track of the total number of photon samples completed and remaining. When a number totalling `nphot` or `cadence` are completed, the worker processes send copies of radiation variables (moments) and Monte Carlo spectrum outputs to the manager process.  For photon lists (and trajectories) each worker process writes its own photon list output file.

To start simulations, simply launch the code using the mpiexec/mpirun commands, etc.

    > mpirun -np 65 athena -i athinput.example

This run would assign 64 worker processes and one manager process.
