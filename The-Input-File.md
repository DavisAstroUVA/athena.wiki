### Input File Format
Athena++ requires an input file containing runtime parameters. Usually this file is given the name `athinput.<problem-name>`, where `<problem-name>` is an identifier of the problem. Sample input files are provided in `inputs/mc/`.

Within the input file, parameters are grouped into named blocks, with the name of each block appearing on a single line within angle brackets, for example
```
<montecarlo>
nphot = 10000       # Number of photon samples to be run
iseed = 12345       # seed for random number generator
```
Block names must always appear in angle brackets on a separate line (blank lines above and below the block names are not required, but can be used for clarity).

Below each block name is a list of parameters, with syntax
```
parameter = value [# comments]
```
White space after the parameter name, after the `=`, and before the `#` character is ignored. Everything after (and including) the `#` character is also ignored. Only one parameter value can appear per line. Comment lines (i.e. lines beginning with `#`) are allowed for documentation purposes. Both block names and parameter names are case sensitive.

Any parameter can be overridden from the command line as `block/parameter=value`, for example `athena -i athinput.mctde montecarlo/nphot=1000000`. The parameter must already exist in the file for the override to apply.

### List of Input Blocks and Parameters

The following is a list of the blocks and parameters used by the Monte Carlo module. Static (post-processing) runs transport photons through a fixed fluid state; dynamic runs (`dynamic = true`) alternate hydrodynamic cycles with transport and apply the radiation source terms to the gas, see [[Dynamic Runs]]. A more complete description of the MHD features can be found in the standard Athena++ documentation.

* `<comment>` (optional) : for documentation purposes
  * `problem` (optional) : problem description
  * `reference` (optional) : journal reference (if any)
  * `configure` (optional) : suggested configuration parameters
* `<job>` (**mandatory**)
  * `problem_id` (**mandatory**) : used in the output file names
* `<output[n]>` (optional) : output information (`[n]` is an integer); see [[Outputs]] for the Monte Carlo output types `phlist`, `spec` and `traj` and their own parameters
  * `file_type` (**mandatory**) : output format (`hdf5`, `vtk`, `rst`, `phlist`, `spec`, `traj`, etc.)
  * `dt` (depends) : output interval in simulation time (dynamic runs)
  * `variable` (depends) : variable(s) to be output
  * `file_number` (optional) : number of the next file; written back on restart so that a restarted run continues the numbering
  * for an `mcscat` output: `ne`, `emin`, `emax` (eV), the bins of the scattering mean intensity it writes (see [[Outputs]])
* `<mesh>` (**mandatory**) : grid configuration
  * `nx1,nx2,nx3` (**mandatory**) : the number of cells in the x1, x2, x3 directions, respectively (`nx3=1` means 2D, `nx2=1` implies 1D)
  * `x1min,x1max`, etc. (**mandatory**) : positions of the minimum and maximum surfaces (i.e., the box size)
  * `x1rat`, etc. (optional) : size ratio between neighboring cells in the given direction (see standard Athena++ documentation)
  * `ix1_mc_bc,ox1_mc_bc`, etc. (**mandatory**) : Monte Carlo boundary conditions (see [[Boundary Conditions]])
  * The problem generators that read a snapshot can build the mesh from it instead: with `<montecarlo> grid_from_file` set to an athdf file, the mesh, its refinement and the fluid state come from the file and the `<mesh>` and `<meshblock>` sizes are taken from it (see [[Problem Generators]]).
* `<meshblock>` (optional) : the block size for domain decomposition; a run needs at least as many blocks as MPI ranks (see [[Using MPI]])
* `<hydro>` (**mandatory**) : parameters of hydrodynamics
  * `gamma` (**mandatory** for adiabatic EOS) : adiabatic index
* `<coord>` (depends) : parameters for GR coordinate systems
  * `m` (depends) : mass of black hole
  * `a` (depends) : spin of black hole
* `<montecarlo>` (**mandatory**) : parameters for Monte Carlo transfer, listed below by topic
* `<sampling>` (optional) : how samples are allocated and weighted, the roulette, the weight window and path stretching (see [[Sampling and Weighting]])
* `<loadbalancing>` (optional) : the mesh's balancer and the module's checks that drive it (see [[Load Balancing]])
* `<randomwalk>` (optional) : the random-walk acceleration of optically thick cells (see [[Random Walk Acceleration]])
* `<ddmc>` (optional) : discrete diffusion Monte Carlo in optically thick cells (see [[Discrete Diffusion]])
* `<opacitytable>` (depends) : the opacity table and the two-band split, needed when `emission = table` or `absorption = table` (see [[Table Opacities]])
* `<problem>` (optional) : problem-specific parameters, including the unit conversions the snapshot readers use (`rho_cgs`, `tgas_cgs`, `vel_cgs`, `l_cgs`, `tfloor_cgs`)

### The `<montecarlo>` Block

**Samples and seeds**
* `nphot` (**mandatory**) : number of photon samples per output interval (a 64-bit integer, so values above 2^31 are allowed)
* `iseed` (**mandatory**) : seed integer for pseudorandom numbers; each block derives its own stream from it (see [[Pseudo Random Numbers]])
* `nout` (optional) : number of output intervals, each of `nphot` samples, with an output after each (default = `1`); the scatter between the intervals is the error estimate to trust (see [[Outputs]])

**Physics**
* `scattering` (optional) : specifies mechanism for photon scattering (see [[Scattering]]). Choices:
  * `none` (default) : photons will not be scattered
  * `isotropic` : coherent isotropic scattering
  * `thomson` : electron scattering in the coherent, non-relativistic Thomson limit
  * `compton` : electron scattering in the incoherent, Compton limit
  * `resonance` : resonance line scattering
  * `dust` : dust scattering
  * `user` : user scattering function will be provided in problem generator
* `upar_sampler` (optional) : the sampler of the scattering atom's velocity along the photon in resonance scattering, `seon` (default; Seon & Kim 2020, a ratio-of-uniforms scheme whose cost does not grow with |x|) or `zheng` (Zheng & Miralda-Escudé 2002); the two are exact and statistically interchangeable but draw different random sequences, so a run is bitwise reproducible only under the sampler it was made with, and `seon` is cheaper wherever photons scatter in the wing (see [[Scattering]])
* `absorption` (optional) : specifies absorption opacity (see [[Opacity]]). Choices:
  * `none` (default) : photons will not be absorbed
  * `freefree` : free-free absorption
  * `dust` : dust absorption
  * `table` : tabulated multigroup opacity (see [[Table Opacities]])
  * `user` : user absorption function will be provided in problem generator
* `emission` (optional) : specifies mechanism for photon emission (see [[Emission]]). Choices:
  * `none` (default) : no emission array is created
  * `user` : create emission array (initialization function must be provided in problem generator)
  * `freefree` : emission array initialized to the free-free emissivity of each cell
  * `blackbody` : blackbody emission
  * `multi` : several emission types at once (see [[Emission]])
  * `table` : tabulated multigroup emission (see [[Table Opacities]])
* `emission_geometry` (optional) : `volume` (default) or `area`, and `emission_face` for emission from a boundary face (see [[Emission]])
* `polarized` (optional) : `none` (default) unpolarized transfer, `linear` linear polarization (`true` is accepted), `circular` all four Stokes parameters
* `boosts` (optional) : `true` transform to the comoving frame for matter interactions, `false` do not distinguish between comoving and lab frames (default = `false`)
* `initialize_comoving` (optional) : `true` emit photons in the comoving frame of the cell, `false` in the lab frame (default = `true`)
* `comptonio` (optional) : `1` (default) build the Compton cross-section table, `0` read it from `comptontable.out`, `2` build and write it (see [[Opacity]])
* `abs_method` (optional) : specifies method for handling absorption (see [[Radiation Transfer]]). Choices:
  * `weight` (default) : reduce the weight by the absorption share at each interaction
  * `prob` : terminate the sample with probability equal to the absorption share
  * `tau` : reduce the weight by exp(-alpha dl) along the path

**Transport**
* `general_pusher` (optional) : `true` integrate geodesics in any coordinate system, `false` move cell by cell on straight lines where the coordinates allow (default = `false`; always true in GR, see [[Transport]])
* `stepsize` (optional) : step of the geodesic integration (default = `1.0e-3`); with `varystep = true` a fraction of the cell size, which the general pusher needs in flat spacetime
* `varystep` (optional) : `true` step size scales with cell size, `false` step size is fixed (default = `false`)
* `mc_coord` (optional) : the Monte Carlo coordinate system where it differs from the configured one, `kerr_schild_cartesian` or `snake` (see [[Coordinate Systems]])
* `boyerlindquist` (optional) : `true` use Boyer-Lindquist in place of Kerr-Schild coordinates (default = `false`; see [[General Relativity]])
* `tmax` (optional) : maximum time a sample is followed, in code units (default: unlimited)
* `max_resident_photons` (optional) : cap on the photons held on a rank at once; emission pauses when it is reached (default = `1000000`)
* `rank_exchange` (optional) : `true` deliver photons to other ranks while transporting, `false` only between sweeps (default = `true`; see [[Using MPI]])

**Dynamic runs** (see [[Dynamic Runs]])
* `dynamic` (optional) : `true` couple the transport to the hydrodynamics (default = `false`)
* `coupled` (optional) : apply the radiation source terms to the gas
* `cadence` (optional) : run the transport every this many cycles (default = `1`)
* `cadence_frac` (optional) : also run it when the held source would change a cell's energy by this fraction (default = `0`, off)

**Diagnostics**
* `verbose` (optional) : print the per-transport report (default = `true`)
* `checkscat` (optional) : warn about a sample after this many scatterings (default = `10000`)

### The `<sampling>` Block
See [[Sampling and Weighting]] for what each does.
* `weights` (optional) : how samples are allocated to cells and weighted. Choices:
  * `emission` (default) : cells drawn uniformly, the cell's emission in the weight
  * `equal` : cells drawn in proportion to their emission, nearly equal weights
  * `biased` : cells drawn in proportion to emission times an importance, with further keys `bias_mix`, `bias_energy`, `bias_energy_mix`
* `minweight` (optional) : weight, relative to the emission scale, below which a sample plays Russian roulette (default = `1.e-20`)
* `roulette` (optional) : survival probability of the roulette (default = `0.1`)
* `window_top`, `window_bottom`, `window_max_split`, `window_energy`, `window_interp` (optional) : the weight window, splitting heavy samples and rouletting light ones (default off)
* `stretch`, `stretch_taucell`, `stretch_bound` (optional) : path stretching (default `1`, off)

### The `<loadbalancing>` Block
The mesh's own keys `balancer`, `tolerance`, `interval` and `cost_file`, and the module's `initial`, `check_interval`, `check_fraction`, `max_per_transport`, `min_window`, `min_gain`, `partition`, `cost_decay`, `report`, `test_repack` and `test_costs`; see [[Load Balancing]].

### The `<randomwalk>` Block
`enable`, `domain`, `tau`, `face_tau`, `pmax`, `kgreens_file`, `report`; see [[Random Walk Acceleration]].

### The `<ddmc>` Block
`enable`, `tau`, `emergence`, `report`, `kgreens_file`, and for the Lyman alpha frequency lattice `line`, `line_temp`, `xmax`, `dx`, `core_width`, `core_min` (the narrowest core node a cell may hold, in its own Doppler widths) and `visit_file` (where the core-visit table is cached between runs); see [[Discrete Diffusion]].

### Keys outside their block
The keys of the `<sampling>`, `<loadbalancing>` and `<randomwalk>` blocks and the bins of the `mcscat` output are read only from those blocks. An input file that sets one of them in `<montecarlo>` (under the names `lb_*`, `accel_*`, `wwin_*`, `nf_scat` and so on) stops at start-up with a message naming the block and key that holds it, so such a file cannot be silently misread.
