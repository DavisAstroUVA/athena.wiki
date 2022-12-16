### Input File Format
Athena++ requires an input file containing runtime parameters. Usually this file is given the name `athinput.<problem-name>`, where `<problem-name>` is an identifier of the problem. Sample input files are provided in `inputs/`.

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

### List of Input Blocks and Parameters

The following is a list of the blocks and parameters used by the Monte Carlo module for steady state post processing.  A more complete description of MHD (etc.) related features can befound in the standard Athena++ documentation but time integration does not currently work when the `-mc` is used to configure the code.

* `<comment>` (optional) : for documentation purposes
  * `problem` (optional) : problem description
  * `reference` (optional) : journal reference (if any)
  * `configure` (optional) : suggested configuration parameters
* `<job>` (**mandatory**)
  * `problem_id` (**mandatory**) : used in the output file names
* `<output[n]>` (optional) : output information (`[n]` is an integer)
  * `file_type` (**mandatory**) : file type (`vtk`, `hdf5`, `rst`, etc.; see [[Outputs]])
  * `dt` (depends) : output interval in computing time
  * `variable` (depends) : variable(s) to be output (see [[Outputs]])
* `<mesh>` (**mandatory**) : grid configuration
  * `nx1,nx2,nx3` (**mandatory**) : the number of cells in the x1, x2, x3 directions, respectively (`nx3=1` means 2D, `nx2=1` implies 1D)
  * `x1min,x1max`, etc. (**mandatory**) : positions of the minimum and maximum surfaces (i.e., the box size)
  * `x1rat`, etc. (optional) : size ratio between neighboring cells in the given direction (see standard Athena++ documentation). Choices:
    * `1.0` (*default*) : uniform coordinate spacing
    * `-1.0` : user-defined mesh generation function
    * `r`= positive Real  : size ratio fixed to `r`. Solver will raise a warning if `0.9 < r < 1.1` due to a possible loss in accuracy.
  * `ix1_mc_bc,ox1_mc_bc`, etc. (**mandatory**) : Monte Carlo boundary conditions (see [[Boundary Conditions]])
* `<hydro>` (**mandatory**) : parameters of hydrodynamics
  * `gamma` (**mandatory** for adiabatic EOS) : adiabatic index
* `<coord>` (depends) : parameters for GR coordinate system
  * `m` (depends) : mass of black hole
  * `a` (depends) : spin of black hole
* `<montecarlo>` (**mandatory**) : parameters for Monte Carlo transfer
  * `nphot` (**mandatory**) : total number of photon samples to be run
  * `iseed` (**mandatory**) : seed integer for pseudorandom numbers
  * `nout` (optional) : number of times to run 'nphot' photon samples, outputing after each run (default = 1, see [[Outputs]])
  * `equal_weight` (optional) : whether to assign nearly equal weights for photon emission (default = `false`)
  * `scattering` (optional) : specifies mechanism for photon scattering (see [[Scattering]]). Choices:
    * `none` (default) : photons will not be scattered
    * `isotropic` : coherent isotropic scattering
    * `thomson` : electron scattering in coherent, non-relativistic Thomson limit
    * `compton` : electron scattering in incoherent, Compton limit
    * `resonance` : resonance line scattering
    * `user` : user scattering function will be provided in problem generator
  * `absorption` (optional) : specifies absorption opacity (see [[Opacity]]), Choices:
    * `none` (default) : photons will not be absorbed
    * `freefree` : free-free absorption
    * `user` : user abosrption function will be provided in problem generator
  * `emission` (optional) : specifies mechanism for photon emission (see [[Emission]]). Choices:
    * `none` : (default) no emission array is created
    * `user` : create emission array (initialization function must be provided in problem generator)
    * `freefree` : emission array and initialize it so that cell values correspond to free-free emissivity
  * `polarized` (optional) : `true` polarized transfer and scattering, `false` unpolarized transfer and scattering (default = `false`)
  * `boosts` (optional) : `true` transform to comoving frame for matter interaction, `false` do not distinguish between comvoing and lab frames (default = `false`)
  * `raytrace` (optional) : `true` do not perform Monte Carlo sampling, `false` perform Monte Carlo sampling of scattering and absorption (default = `false`)
  * `stepsize` (optional) : stepsize for geodesic integration (default = 1.0e-3)
  * `varystep` (optional) : `true` step size scales to cell size, `false` step size is fixed (default = `false`)
  * `boyerlindquist` (optional) : `true` use Boyer-Lindquist in place of Kerr-Schild, `false` use Kerr-Schild (default = `false`).  (Implemented because Athena++ does not have Boyer-Lindquist for general relativistic hydro.)
<<<<<<< HEAD
  * `abs_method` (optional) : specifies method for handling absorption (see [[Radiation Transfer]]). Choices:
    * `weight` (default) : geometrically reduce weight each scattering
    * `prob` : terminate photon with probability depending on absorption to scattering ratio
    * `tau` : handle absorption deterministically
  * `minweight` (optional) : Minimum weight below which a photon sample is absorbed if `abs_weight = true` (default = `1.e-10`)
=======
  * `abs_method` (optional) : `weight` implement absorption through weight reduction, `prob` implement probabilistic absorption, 'tau' implement deterministic absorption (default = `weight`). See [[Radiation Transfer]] for further details.
  * `minweight` (optional) : Minimum weight below which a photon sample is absorbed if `abs_method = 'weight` (default = `1.e-20`)
>>>>>>> Updates
* `<problem>` (optional) : problem-specific parameters
