### `<output[n]>` Block in Input File
Data output in Athena++ is controlled by the `<output[n]>` blocks in the input file, where `[n]` is an integer. There is no limit on the total number of outputs. There are standardized output that are used with Athena++ that are primarily aimed at outputing Mesh based variables. Here is an example:
```
    <output1>
    file_type   = hdf5      # hdf5 output
    variable    = mcmom     # variables to be output
    dt          = 0.01      # time interval between outputs (required even if not used)
```

#### Description of Standard Output Block Parameters
* `file_type` (mandatory) : output format (see below)
* `variable` (depends; mandatory, except for `.rst` and `.hst`): output variable (see below)
* `dt` (mandatory) : time interval between outputs, not used for Monte Carlo post-processing

#### Output Variables
In practice, the only Monte Carlo outputs that use this output interface are radiation moment quantities that are defined via cell averages.  The following options are available for the `variable` field of a single output block:

* `mclab` : all of the Monte Carlo moments defined below in eulerian frame
* `mccom` : all of the Monte Carlo moments defined below in comoving frame
* `Ermc` : radiation energy density
* `Frmc` : radiation flux vector
* `Prmc` : radiation pressure tensor

In addition, some variables may be output if the simulation is dynamically coupled. These are source terms corresponding to energy and momentum exchange.

* `mcsrc` : all of the Monte Carlo moments defined below in eulerian frame
* `Cooling` : net radiative cooling in cell
* `RadforceF` : radiation force computed by path legnth weightin
* `RadforceS` : radiation force computed by change in momentum per scattering

Finally, the user can specify their own user radiation moments and functions for accumulating them in the problem generator:

* `uom` : dump with all user radiation moments

#### Output Formats
The following output formats are supported, although currently only VTK and HDF5 have been vetted to work with Monte Carlo outputs:

* History File (`file_type = hst`)*^
* Formatted Table (`tab`)^
* VTK (`vtk`)
* HDF5 (`hdf5`)*

\* = parallel output

\^ = Plain text with ASCII encoding

Further description of these output formats can be found in the Athena++ documentations

### Monte Carlo specific outputs
In addition to the general, mesh based outputs defined above, Athena++ supports several photon sample based outputs, which are implemented in the `MCOutput` class.  Currently, the following outputs are supported and requested by setting `file_type = `:

* `list` : photon list -- list of properties from all escaping photon samples
* `spec` : spectrum -- created by binning photon samples in energy and angle
* `traj` : trajectory list -- list of properties tabulated along photon integrations (functionality currently disabled)

These use Athena++ block output structure described above but each have unique block parameters owing to the different types of information they encode.  As with standard Athena++ outputs, multiple outputs of each type can be specified.  For example, one could request two separate spectrum outputs to photons leaving the domain along different boundaries.

In post-processing mode photon samples are integrated until a requisite number (`nphot`) of photons have escaped, been absorbed, or otherwise destroyed.  For very large `nphot` this could mean that photons could run for many hours to days before completion.  Checkpointing of such runs can be accomplished by specifying the `nout` parameter in the `<montecarlo>` block (see [[The Input File]]).  For example `<output1>` has `file_type = spec` and `<job>/problem_id = MCtest`, specifying `nout = 10` will produce 10 output files named:
```
   MCTest.out1.00000.spec
   ...
   MCTest.out1.00009.spec
```
`Spectrum` outputs are cumulative so that each file contains all photons run up until that point.  So generally only the last file needs to be retained.  In contrast, photon lists are **not cumulative** and each output must be added using the `joinlists.py` analysis tool (see [[Photon List Analysis]]).

#### `PhotonList`
Tabulates photon properties for all samples leaving the domain.  By default, this includes the photon weight, position, energy, and direction.  Other variables can be included and are requested by setting the following block parameters:
* `nuser` (optional) : number of Monte Carlo user variables to output.  Must be less than or equal to the number of user variables set in problem generator or it will return an error.  (default = `0`)

A `PhotonList` output is useful for generating histograms of escaping photon properties. In particular, it can be used to generate spectra by binning photons based on energy and direction. A list can be more versatile than the spectrum output specified below in that one can change the energy and angle ranges, as well as bin numbers after the fact.  In contrast, such parameters are chosen at the start of the calculation for the `Spectrum` output. Furthermore, one can filter out photons based on different screening criteria.  For example, one may want to only plot the spectra of photons escaping from a specific subset of the domain surface (e.g. near the polar axis rather than the plane of a disk).

A number of Python methods are available for analyzing `PhotonList` output files.  See [[Photon List Analysis]] for further details.  Note that when running parallel jobs, each process currently writes its own photon list.  Therefore, photon lists need to be combined after the fact using `jointlists.py`.  The primary drawback of `PhotonList` outputs are their file size, but they are generally not large compared to 3D HDF5 and VTK outputs commonly generated by Athena++.  They are stored as unformatted binary files with ascii headers ending in `.list`.

#### `Spectrum`
Tabulates the counts or specific intensity from escaping photons samples as a function of energy, polar angle, and azimuthal angle.  `Spectrum` outputs are controlled by the following block parameters:

* `ne` (**mandatory**) : number of photon bins
* `emin` (**mandatory**) : minimum photon energy bin (in eV)
* `emax` (**mandatory**) : maximum photon energy bin (in eV)
* `ncth` (optional) : number of polar angles bins (default = `8`)
* `cthmin` (optional) : minimum cos(theta) where theta is polar angle (default = `0`)
* `cthmax` (optional) : maximum cos(theta) where theta is polar angle (default = `1`)
* `nphi` (optional) : number of polar angles bins (default = `8`)
* `phimin` (optional) : minimum azimuthal angle (default = `0`)
* `phimax` (optional) : maximum azimuthal angle (default = `2π`)
* `polarized` (optional) : `true` output stokes q and u, `false` do not output stokes parameters (default = `true` if `polarized = true` in `<montecarlo>` block)
* `xlog` (optional) : `true` photon energy is binned logarithmically, `false` photon energy is binned linearly (default = `true`)
* `face` (optional) : only tabulate photon samples escaping through specific boundary. This is useful when tabulating multiple spectra corresponding to different surfaces of the simulation domain. Choices:

    * `none` (default) : tabulated photons escaping from all valid boundaries
    * `inner_x1` : tabulate photon samples escaping from inner x1 boundary
    * `outer_x1` : tabulate photon samples escaping from outer x1 boundary
    * `inner_x2` : tabulate photon samples escaping from inner x2 boundary
    * `outer_x2` : tabulate photon samples escaping from outer x2 boundary
    * `inner_x3` : tabulate photon samples escaping from inner x3 boundary
    * `outer_x3` : tabulate photon samples escaping from outer x3 boundary

* `x1min` (optional) : minimum x1 position which is tabulated
* `x1max` (optional) : maximum x1 position which is tabulated
* `x2min` (optional) : minimum x2 position which is tabulated
* `x2max` (optional) : maximum x2 position which is tabulated
* `x3min` (optional) : minimum x3 position which is tabulated
* `x3max` (optional) : maximum x3 position which is tabulated
* `polar_axis` (optional) : `true` compute direction angles relative to polar axis, `false` compute direction angles relative to surface normal (default = `false`). Only used with non-Cartesian coordinate systems

`Spectrum` outputs are less versatile than `PhotonList` ouptputs as control parameters need to specified at the start of integration.  But, if one is confident that the optimal parameters are well understood, they still offer significant flexibility in choosing and binning samples while not requiring additional processing after the calculation has terminated. They also produce only a single file for each run (or checkpoint) which can be useful when running with a large number of MPI processes since each process writes its own `PhotonList` output file each checkpoint.

`Spectrum` outputs are unformatted binary files with ascii headers that end in `.spec`.  Python methods for manipulating and plotting spectra are described in [[Spectrum Analysis and Plotting]].

#### `PhotonTrajectoryList`

***Note: Trajectory Lists are currently non-functional.***

A `PhotonTrajectoryList` tabulates the position of photon for each integration step.  Since many steps can be taken, trajectory lists usually generate large files for large numbers of photons. Hence they are primarily used for testing or diagnostic purposes. Currently, they are controlled by the following block parameters:

* `steplimit` (optional) : maximum number of steps to tabulate per photon sample (default = `10000`)
* `nuser` (optional) : number of Monte Carlo user variables to output.  Must be less than or equal to the number of user variables set in problem generator or it will return an error.  (default = `0`)

`PhotonTrajectoryList` outputs are unformatted binary files with ascii headers that end in `.traj`. Python methods for manipulating and plotting trajectories are described in [[Trajectory Analysis and Plotting]]