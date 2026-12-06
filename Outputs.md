### `<output[n]>` Block in Input File
Data output in Athena++ is controlled by the `<output[n]>` blocks in the input file, where `[n]` is an integer. There is no limit on the total number of outputs. The standard Athena++ outputs write mesh-based variables; the Monte Carlo module adds its radiation moments to those, and has three output types of its own for photon samples. Here is an example of a mesh-based output:
```
    <output1>
    file_type   = hdf5      # hdf5 output
    variable    = mclab     # variables to be output
    dt          = 0.01      # time interval between outputs (required even if not used)
```

#### Description of standard output block parameters
* `file_type` (mandatory) : output format (see below)
* `variable` (depends; mandatory except for `rst` and `hst`) : output variable (see below)
* `dt` (mandatory) : time interval between outputs; not used for static Monte Carlo runs, where every output interval writes
* `file_number` (optional) : the number of the next file written, which a restart file records so that a restarted run continues the numbering

#### Output variables
The Monte Carlo outputs that use this interface are the radiation moments defined as cell averages, in one of three frames (see [[Frames and Polarization Conventions]]):

* `mclab` : energy density, flux vector and pressure tensor in the Eulerian (lab) frame: `Ermc`, `Frmc`, `Prmc`, each of which can also be requested alone
* `mccom` : the same in the comoving frame of the gas: `Ermc0`, `Frmc0`, `Prmc0`
* `mccoord` : the same in the coordinate basis: `Ermc_coord`, `Frmc_coord`, `Prmc_coord`
* `mcscat` : the scattering mean intensity per frequency bin, `Jnu0`, `Jnu1`, ... with their statistical errors `Jnu0_err`, ...; the bins are set in the output's own block by `ne`, `emin` and `emax` (eV), as a spectrum output sets its bins

In a run coupled to the gas (`coupled = true`) the source terms can be written:

* `mcsrc` : all of the following
* `Cooling` : net radiative cooling of each cell
* `AbsWeight` : photons absorbed per unit volume and time
* `RadforceF` : radiation force from the path-length estimator, with its error `RadforceF_err`
* `RadforceS` : radiation force from the momentum change per scattering

Finally, a problem generator can define its own radiation moments and the functions that accumulate them:

* `uom` : dump of all user radiation moments

A run with `nout > 1` writes the moments after each interval; `average_moments.py` combines them into one lower-noise estimate with the errors combined, or with the scatter between intervals as the error (see [[Visualizing Moments]]).

#### Output formats
The following formats are supported, of which VTK and HDF5 have been vetted with Monte Carlo outputs:

* History File (`file_type = hst`)*^
* Formatted Table (`tab`)^
* VTK (`vtk`)
* HDF5 (`hdf5`)*
* Restart (`rst`)*, for dynamic runs; see [[Dynamic Runs]]

\* = parallel output

\^ = Plain text with ASCII encoding

Further description of these output formats can be found in the Athena++ documentation.

### Monte Carlo specific outputs
In addition to the mesh-based outputs, the module supports photon-sample outputs, implemented in the `MCOutput` class and requested with `file_type` set to:

* `phlist` : photon list, the properties of every escaping photon sample
* `spec` : spectrum, photon samples binned in energy and angle
* `traj` : trajectory list, properties tabulated along photon integrations (***currently non-functional***: the recording in the transport loop is switched off)

Each uses the `<output[n]>` block structure with its own parameters. Multiple outputs of each type can be specified, for example two spectra of the photons leaving through different boundaries.

A static run integrates `nphot` samples per interval and `nout` intervals, with every output written after each interval. For a long run this is the checkpointing: `<output1>` with `file_type = spec`, `<job>/problem_id = MCtest` and `nout = 10` produce
```
   MCtest.out1.00000.spec
   ...
   MCtest.out1.00009.spec
```
Spectrum outputs are cumulative, so each file contains all photons run up to that point and only the last need be kept. Photon lists are **not cumulative**: each file holds the escapers of its interval, and the analysis tools read the set together (see [[Photon List Analysis]]). The intervals are also the error estimate: the scatter between them is the error that holds whatever the weights did.

#### `PhotonList`
Tabulates the properties of every sample leaving the domain: the weight, the position and time at exit, the energy, the direction, the Stokes parameters if polarized, and optionally user variables. Parameters:
* `nuser` (optional) : number of Monte Carlo user variables to write; must not exceed the number the problem generator set (default = `0`)
* `max_resident` (optional) : escaped photons buffered before a list is written to disk (default = `2000000`)

A photon list is the versatile output: spectra at any binning, images, band luminosities and histograms are made from it after the run, and photons can be screened by any criterion, for instance by the boundary they left through. On a mesh whose inner radial boundary is an escape boundary the photons that fall into the hole are in the list with the rest, and a screen on the exit radius separates them; or the boundary can be set to `absorb`, which keeps them out. In parallel runs each rank writes its own list (see [[Using MPI]]). Lists are unformatted binary files with ASCII headers ending in `.list`, read by `athena_mc`.

#### `Spectrum`
Tabulates the specific intensity (or counts) of escaping photon samples as a function of energy, polar angle and azimuthal angle, binned during the run. Parameters:

* `ne` (**mandatory**) : number of photon energy bins
* `emin` (**mandatory**) : minimum photon energy (eV)
* `emax` (**mandatory**) : maximum photon energy (eV)
* `ncth` (optional) : number of polar angle bins (default = `8`)
* `cthmin` (optional) : minimum cos(theta), theta the polar angle (default = `0`)
* `cthmax` (optional) : maximum cos(theta) (default = `1`)
* `nphi` (optional) : number of azimuthal angle bins (default = `8`)
* `phimin` (optional) : minimum azimuthal angle (default = `0`)
* `phimax` (optional) : maximum azimuthal angle (default = `2π`)
* `polarized` (optional) : whether to tabulate the Stokes parameters (default: follows `polarized` in `<montecarlo>`)
* `xlog` (optional) : `true` energy binned logarithmically, `false` linearly (default = `true`)
* `face` (optional) : the boundary whose normal the direction angles are measured against: `inner_x1`, `outer_x1`, `inner_x2`, `outer_x2`, `inner_x3`, `outer_x3`; by default none, and the angles are measured against the polar axis
* `x1min`, `x1max`, `x2min`, `x2max`, `x3min`, `x3max` (optional) : only tabulate samples escaping within this range of positions
* `polar_axis` (optional) : `true` measures the direction angles against the polar (z) axis, `false` against the normal of `face`. The default is `true` without a `face` and `false` with one; `false` without a face is refused. Always `true` in Cartesian coordinates, which have no other axis. For a disk the polar axis is the meaningful choice, and `make_spectrum.py` bins against it by default, so the two then compare directly (see [[Frames and Polarization Conventions]])

The internal spectrum is available in curved metrics as well, where the direction is taken in the normal observer's frame. `Spectrum` outputs are unformatted binary files with ASCII headers ending in `.spec`, one file per output; Python tools for them are described in [[Spectrum Analysis and Plotting]].

#### `PhotonTrajectoryList`

***Note: trajectory lists are currently non-functional.***

A `PhotonTrajectoryList` tabulates the position of a photon at every integration step, for testing and diagnostics. Its parameters are `steplimit` (default `10000`), the maximum steps per sample, and `nuser` as for lists. The files end in `.traj`.
