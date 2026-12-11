### Problem Generator File
When configuring the code, a problem generator must be specified using the `--prob` option. The Monte Carlo generators are the `mc_*.cpp` files in `src/pgen`; a list of all generators is given in the help message of the configuration script (`-h`).

Problem generators contain problem-specific functions and variables: initial conditions, user-defined boundary conditions, user mesh and block data, user Monte Carlo data, the photon initialization, and the hooks that modify the module's defaults. It helps to read the standard Athena++ Programmer Guide to understand the data structures well enough to write a new generator; the existing files are the templates.

#### The generators that exist
| generator | what it is |
|---|---|
| `mc_readhdf` | reads an athdf snapshot of a flat-spacetime simulation (Cartesian or spherical-polar) and post-processes it; with `grid_from_file` the mesh and its refinement come from the snapshot |
| `mc_readhdf_gr` | the same for a GR simulation in Cartesian Kerr-Schild (`--coord gr_user`, `mc_coord = kerr_schild_cartesian`); excludes cells above `tcut`, below `dcut` and inside the horizon; the production generator for X-ray binaries and tidal disruptions |
| `mc_disksim` | a disk simulation read from VTK snapshots |
| `mc_isoth`, `mc_isoth_gr`, `mc_isoth_mink` | isothermal atmospheres and boxes in flat spacetime, Kerr-Schild and Minkowski coordinates; the convergence and disk-atmosphere tests; `<problem> kappa_abs` enrolls a grey absorption opacity in cm²/g for `absorption = user` (the coupling test) |
| `mc_isoth_opac` | the same atmosphere or box with `emission = table` and `absorption = table`: the test bed of the table opacities |
| `mc_sphere_isoth` | a uniform isothermal sphere on any Cartesian grid, point source or free-free emission, escape surface at `radius`, at rest or moving (`velocity` along z, or `velocity_profile = homologous` for a homologous expansion with `velocity` at the surface): the Compton sphere test |
| `mc_lya_lattice`, `mc_sphere_ion` | Lyman alpha escape from a uniform sphere (see [[Example: Lyman  alpha]]), or from a slab when the radius is pushed past a mesh one cell wide in two periodic directions; the medium is the cells whose centres lie inside the radius, the rest empty, so a multi-cell input file must set `<hydro> dfloor` and `pfloor` below the empty cells' density (the generator refuses the default floors); `velocity_profile = uniform` or `homologous` as `mc_sphere_isoth`; built with `--coord=spherical_polar` the medium fills the mesh, the source is a shell at the inner edge behind a reflecting boundary and the escape is the outer boundary; and an ionized sphere (`mc_sphere_ion`) |
| `mc_snake`, `mc_snake_atm` | a uniform box and a stratified atmosphere in sheared snake coordinates; polarization transport tests |
| `mc_poltest`, `mc_sphpol` | single-photon polarized transport tests in `gr_user` and spherical polar |
| `mc_sph_tran`, `mc_sph_mom` | spherical transfer and moment tests |
| `mc_geodesic`, `mc_geokerr`, `mc_geoimg`, `mc_geoimg_cart` | geodesic integration and imaging tests in Kerr spacetime |
| `mc_gr_simple` | a simple GR test problem |
| `mc_hotjupiter` | photoionization of a hot Jupiter atmosphere, a dynamic run with its own number-density hook and transport cadence; `ion_cadence` and `lya_cadence` in `<problem>` set the cadences of its emission types (see [[Dynamic Runs]]); the stellar Lyman alpha and ionizing spectra are sampled from two-column tables of wavelength and intensity with `sample_lya`, `lya_filename`, `sample_euv` and `euv_filename` (the ionizing table is cut at the threshold `numin`), else from a line at `lya_flux` and a blackbody or power law at `ion_flux`; `finite_star` draws the stellar emission from the disk visible from the planet, with the Doppler shift of synchronous stellar rotation; `lyr_eqwt = true` gives the recombination photons equal weights |
| `mc_dust` | dust scattering and absorption |

#### The interfaces
The following functions can be defined in a problem generator for Monte Carlo transfer:
* `void MeshBlock::ProblemGenerator(ParameterInput *pin)`
* `void MonteCarlo::InitUserMonteCarloData(ParameterInput *pin)`
* `void MonteCarloBlock::InitUserMonteCarloBlockData(ParameterInput *pin)`
* `void MonteCarloBlock::MonteCarloProblemGenerator(ParameterInput *pin)`
* `void MonteCarloBlock::InitializePhoton(Photon *pphot, int ips, int ipe, int etype)`
* `void MonteCarloBlock::FinalizePhoton(Photon *pphot, int ip)`
* `void MonteCarloBlock::UserWorkAfterTransfer(int etype)`
* `void MonteCarlo::UserWorkAfterRebalance(ParameterInput *pin)`

These functions are optional, although in practice `MeshBlock::ProblemGenerator` and `MonteCarloBlock::InitializePhoton` are always defined. When a function is not defined, a default that does nothing is used.

##### `MeshBlock::ProblemGenerator`
Sets the initial conditions. For a static Monte Carlo run this means the gas density, velocity and pressure (through the conserved variables), from which the `MonteCarloBlock` derives its density, temperature, velocity and number densities in cgs units. The snapshot readers fill them from the file instead, with the unit conversions `rho_cgs`, `tgas_cgs`, `vel_cgs` and `l_cgs` of the `<problem>` block.

##### `MonteCarlo::InitUserMonteCarloData`
Called at the beginning of a run for allocating and initializing global variables shared by all `MonteCarloBlock`s, and for enrolling user functions:
* Monte Carlo boundary conditions, `EnrollUserMCBoundaryFunction` (see [[Boundary Conditions]])
* the emission array, `EnrollUserEmissionFunction` (see [[Emission]])
* the fluid-derived arrays, `EnrollUserGetDensity`, `EnrollUserGetTemperature`, `EnrollUserGetNumberDensity`; each replaces the module's default for that quantity, and the defaults `DefaultDensity`, `DefaultTemperature` and `DefaultNumberDensity` are public, so a hook can call the default and then modify its result (how `mc_readhdf_gr` zeroes excluded cells, and how `mc_hotjupiter` computes neutral hydrogen)
* opacity and scattering functions, `EnrollUserOpacityFunction`, `EnrollUserScatteringFunction` (see [[Opacity]], [[Scattering]])
* work during transport, `EnrollUserWorkInMove`; user radiation moments, `EnrollUserMoment`; user source terms, `EnrollUserSourcetermUpdate`

##### `MonteCarloBlock::InitUserMonteCarloBlockData`
Similar, for variables belonging to each block; rarely used.

##### `MonteCarloBlock::MonteCarloProblemGenerator`
Called after each `MonteCarloBlock` is initialized, for problem-specific variables that photon initialization uses but that need not be recomputed per photon.

##### `MonteCarloBlock::InitializePhoton`
Called for a range of new photon samples, from index `ips` to `ipe` of the block's photon arrays, of emission type `etype`. All relevant photon variables (position, cell indices, direction, energy, weight, polarization, user variables, status) must be initialized here, usually by calling the emission helpers `PhotonEmitFreeFree`, `PhotonEmitBlackbody` or `PhotonEmitTable` after choosing the cell (see [[Emission]]).

##### `MonteCarloBlock::FinalizePhoton`
Called at the end of every photon's integration, usually to modify photons leaving the domain, for example to copy the scattering count or the emission temperature into user variables for the photon list.

##### `MonteCarloBlock::UserWorkAfterTransfer`
Called after each transport interval, for problem physics driven by the radiation (photoionization rates, for instance). It runs only on transport cycles, so with `cadence > 1` the physics it drives has to be held as a rate and applied each cycle (see [[Dynamic Runs]]).

##### `MonteCarlo::UserWorkAfterRebalance`
Called after the load balancer has moved blocks, for user data that must be rebuilt on the new rank (see [[Load Balancing]]).

### Reading parameters from the input file
Parameters are read in `MonteCarlo::InitUserMonteCarloData(ParameterInput *pin)` and `MeshBlock::ProblemGenerator(ParameterInput *pin)` with
* `int ParameterInput::GetInteger(std::string block, std::string name)`
* `std::int64_t ParameterInput::GetInteger64(std::string block, std::string name)`
* `Real ParameterInput::GetReal(std::string block, std::string name)`
* `std::string ParameterInput::GetString(std::string block, std::string name)`
* `bool ParameterInput::GetBoolean(std::string block, std::string name)`
* `int ParameterInput::GetOrAddInteger(std::string block, std::string name, int value)`
* `Real ParameterInput::GetOrAddReal(std::string block, std::string name, Real value)`
* `std::string ParameterInput::GetOrAddString(std::string block, std::string name, std::string value)`
* `bool ParameterInput::GetOrAddBoolean(std::string block, std::string name, bool value)`

The `Get` functions fail when the parameter is not in the input file; the `GetOrAdd` functions take a default. For example, to read a plasma beta named `beta` in the `<problem>` block,
```c++
Real beta = pin->GetReal("problem", "beta");
```
and with a default of 1000 if it is not given,
```c++
Real beta = pin->GetOrAddReal("problem", "beta", 1000.0);
```
