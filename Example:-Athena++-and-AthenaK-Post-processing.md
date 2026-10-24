### Athena++/AthenaK Post-processing
The most common use of the Monte Carlo module is to post-process a snapshot of a radiation (M)HD simulation: the fluid state is read from the snapshot and held fixed, photons are emitted, scattered and absorbed on it, and the escaping light is collected as photon lists from which spectra, images and polarization are made after the run. This page walks through two cases:

* a tidal disruption event (TDE) simulated with **Athena++** in spherical polar coordinates, post-processed with `mc_readhdf` using a multigroup **opacity table** with the two-band treatment, including how the table is made;
* an X-ray binary (XRB) accretion flow simulated with **AthenaK** in Cartesian Kerr-Schild coordinates, post-processed with `mc_readhdf_gr` using **free-free** emission and absorption.

Both use Compton scattering and the static, single-snapshot mode (`dynamic = false`). The commands assume the build and the run happen in a directory holding the input file and the files it names; see [[Running the Code]] and [[Using MPI]] for running in parallel, and [[Pella]] or [[Rivanna and Afton]] for the clusters.

#### Snapshots
Both generators read an athdf file named by `<montecarlo>/grid_from_file` and rebuild the mesh from it, including static or adaptive refinement, so the input file needs no `<mesh>` size or `<meshblock>` block, only the Monte Carlo boundary flags. The variables are found by name in the file, so a snapshot written by Athena++ (`rho`, `press`, `vel1`, ...) and one converted from AthenaK (`dens`, `eint`, `velx`, ...) are read the same way, with the magnetic field (`Bcc1` or `bcc1`) used when present. The file must be a full dump: a slice or a sum holds only some of the blocks and is refused. The code must be configured with `-hdf5` and with a coordinate system of the same topology as the snapshot; a mismatch is reported at start-up with the `--coord` to use.

**Athena++** writes athdf directly; any `<output>` block with `file_type = hdf5` and `variable = prim` gives a usable snapshot.

**AthenaK** writes its own binary format, which is converted with `bin_convert.py` from AthenaK's `vis/python` directory. The XRB snapshot below came from an AthenaK output block of this form:
```
<output2>
file_type   = bin
id          = full
variable    = rad_mhd_w_bcc
dt          = 100.0
ghost_zones = 0
```
and was converted with
```python
import bin_convert
filedata = bin_convert.read_binary("edd_survey.full.00600.bin")
bin_convert.write_athdf("edd_survey.full.00600.athdf", filedata)
```
The converted file keeps AthenaK's input file as an attribute, which is where to look up the run's spin and units. AthenaK labels a Kerr-Schild Cartesian run `cartesian`; the Monte Carlo build reads it with `--coord=gr_user`, and the spin comes only from `<coord> a` of the Monte Carlo input file, which must match the AthenaK run.

#### Units
The snapshot is in code units and the Monte Carlo works in cgs, so `<problem>` gives four conversion factors: `rho_cgs` (density), `vel_cgs` (velocity), `l_cgs` (length) and `tgas_cgs`, the temperature of a gas with pressure equal to density times the velocity unit squared, `tgas_cgs` = <var>&mu;</var> m<sub>p</sub> `vel_cgs`<sup>2</sup> / k. For a GR run in units of the gravitational radius, `vel_cgs` is the speed of light and `l_cgs` = GM/c<sup>2</sup>; the XRB below (10 M<sub>&#9737;</sub>, <var>&mu;</var> = 0.5, density unit 10<sup>-4</sup> g/cm<sup>3</sup>, from the AthenaK `<units>` block) gives `l_cgs` = 1.4766e6 and `tgas_cgs` = 5.4441e12. For the TDE the factors are those of the Athena++ run's own unit system (<var>&mu;</var> = 0.6). `tfloor_cgs` and `tceiling_cgs` clip the temperature, and `tnorm = true` with `emin`, `emax` sets the free-free sampling range in units of kT.

#### Case 1: a TDE snapshot with table opacities (Athena++, `mc_readhdf`)
The files are the snapshot `tde.out1.00991.athdf`, written by an Athena++ radiation-hydrodynamics run in spherical polar coordinates (64 x 32 x 64 root grid, five levels of refinement), and the opacity table `tops_rossabs.txt` with its free-electron file `tops_rossabs_nfree.txt`.

**Making the opacity table.** The table comes from the LANL TOPS service (aphysics2.lanl.gov), which returns multigroup Rosseland and Planck opacities for a mixture on a grid of temperature and density. The table used here was a request for solar abundances (30 elements, X = 0.70) at 100 densities spaced logarithmically from 10<sup>-17</sup> to 10<sup>-6</sup> g/cm<sup>3</sup>, on TOPS's own temperature grid from 0.0005 to 10 keV, with 32 photon groups spaced logarithmically from 1 eV to 10 keV. Save the whole results page as a text file; here it is `TOPS_n32_TDEephot_0.0001kev_100kev.txt` (the name records an earlier request, not these groups). `tops_regrid.py`, in `vis/python/montecarlo/problem_specific/opacity_table/`, reads that page and writes the table the code reads, on a grid uniform in log T and log <var>&rho;</var>, extrapolating below TOPS's density edge and above its highest temperature. `info` shows what the TOPS file holds:
```
python tops_regrid.py info TOPS_n32_TDEephot_0.0001kev_100kev.txt
python tops_regrid.py regrid TOPS_n32_TDEephot_0.0001kev_100kev.txt -o tops_rossabs.txt \
    --rho-range 1e-18 1e-6 --n-rho 121 --T-range 5.8e3 1e9 --n-T 120 --rossabs --digits 5
```
This takes a few seconds and writes `tops_rossabs.txt` and, beside it, `tops_rossabs_nfree.txt`. `--rossabs` adds the block of Rosseland absorption opacities that the two-band treatment needs. The file formats, the extrapolation and every table key are on [[Table Opacities]].

**Configuring and compiling.**
```
python configure.py --prob=mc_readhdf --coord=spherical_polar -mc -mpi -hdf5
make clean
make -j8
```
Add `--hdf5_path` if the compiler does not find HDF5 by itself (see [[Configuring]]).

**The input file.**
```
<comment>
problem   = TDE snapshot (Athena++, spherical polar) with table opacities and the two-band split
configure = python configure.py --prob=mc_readhdf --coord=spherical_polar -mc -mpi -hdf5

<job>
problem_id = mctde

<output1>
file_type = phlist
nuser     = 3

<mesh>
ix1_mc_bc = absorb          # photons that fall through the inner boundary are not counted
ox1_mc_bc = escape
ix2_mc_bc = polar
ox2_mc_bc = polar
ix3_mc_bc = periodic
ox3_mc_bc = periodic
nuser     = 3

<hydro>
gamma           = 1.6666666666666667
iso_sound_speed = 1.0

<montecarlo>
grid_from_file = tde.out1.00991.athdf
nphot      = 10000000
nout       = 4
iseed      = 2220915
scattering = compton
emission   = table
absorption = table
abs_method = prob
polarized  = linear
boosts     = true
dynamic    = false

<sampling>
weights = emission

<opacitytable>
opacity_file   = tops_rossabs.txt
nfree_file     = tops_rossabs_nfree.txt
table_ne       = true
table_groups   = mean
table_gray     = freefree
two_band       = true
two_band_w     = 0.01
two_band_thick = 10

<problem>
tnorm      = true
emin       = 0.01
emax       = 30.
rho_cgs    = 1.e-8
tgas_cgs   = 1.633148e+06
vel_cgs    = 1.498962e+07
l_cgs      = 8.860555e+11
tfloor_cgs = 8.e3
```
The choices that matter:
* `emission = table` and `absorption = table` take emission and absorption from the table; `mc_readhdf` has no opacities of its own and refuses `user`. `table_ne = true` takes the electron density, and so the electron scattering, from the table's free electrons, consistently with its absorption.
* `two_band = true` splits each group into a band of strong lines and a band of the gaps between them, which recovers the escape of light through the gaps that a single mean opacity per group misses; `two_band_thick = 10` thermalizes the line band where a cell is more than ten optical depths thick in it. With two bands, `abs_method = prob` is the efficient absorption treatment (27 times cheaper than `weight` on this snapshot). The method is described on [[Table Opacities]].
* The inner radial boundary is a hole: photons crossing it would never reach an observer, and in this snapshot they are half the escaping luminosity and nearly everything above 0.3 keV. `ix1_mc_bc = absorb` drops them; `escape` with a screen on the exit radius in the analysis (see [[Photon List Analysis]]) is the alternative.
* `polarized = linear` carries the Stokes parameters Q and U.
* `nout = 4` writes the lists after each of four intervals, whose scatter is the error estimate (see [[Spectrum Analysis and Plotting]]).

**Running.**
```
mpirun -n 48 bin/athena -i athinput.mctde
```
Setup (reading the snapshot and building the per-cell tables) takes under half a minute. Transport runs at roughly 140 samples per second per rank, so 10<sup>7</sup> samples on 48 ranks take about 25 minutes, and the production runs used 10<sup>9</sup>. The run needs about 2.4 GB per rank on 4 ranks, less per rank on more. Each rank writes one list per interval, `mctde.out1.proc<rank>.<interval>.list`.

**Spectra and polarization.** With the tools set up as on [[Photon List Analysis]]:
```
python -m make_spectrum 60 1 1e4 mctde.out1.proc*.list --xunit ev --nmu 4 --yerror --combine --nproc 8
python -m plot_polarization mctde.out1.spec --xunit ev
```
The first command sums the ranks of each interval, bins 60 logarithmic energies from 1 eV to 10 keV in four bins of the polar angle, and averages the intervals into `mctde.out1.spec`; the second plots the luminosity, polarization fraction and angle (see [[Spectrum Analysis and Plotting]] and [[Frames and Polarization Conventions]]). Drop `--combine` to keep one spectrum per interval for the error estimate.

#### Case 2: an XRB snapshot with free-free opacities (AthenaK, `mc_readhdf_gr`)
The file is `edd_survey.full.00600.athdf`, converted as above from an AthenaK GRRMHD run of a 10 M<sub>&#9737;</sub> black hole with spin 0.3 in Cartesian Kerr-Schild coordinates (128<sup>3</sup> root grid from -1024 to 1024 gravitational radii, eight levels of static refinement, 7 GB).

**Configuring and compiling.**
```
python configure.py --prob=mc_readhdf_gr -g --coord=gr_user -mc -mpi -hdf5
make clean
make -j8
```

**The input file.**
```
<comment>
problem   = X-ray binary snapshot (AthenaK, Cartesian Kerr-Schild) with free-free emission and absorption
configure = python configure.py --prob=mc_readhdf_gr -g --coord=gr_user -mc -mpi -hdf5

<job>
problem_id = xrb

<output1>
file_type = phlist
nuser     = 3

<mesh>
ix1_mc_bc = escape
ox1_mc_bc = escape
ix2_mc_bc = escape
ox2_mc_bc = escape
ix3_mc_bc = escape
ox3_mc_bc = escape
nuser     = 3

<hydro>
gamma           = 1.6666666666666667
iso_sound_speed = 1.0

<coord>
m = 1.
a = 0.3                     # must match <coord> a of the AthenaK run

<montecarlo>
grid_from_file = edd_survey.full.00600.athdf
mc_coord       = kerr_schild_cartesian
general_pusher = true
stepsize       = 0.1
varystep       = true
nphot      = 10000000
nout       = 4
iseed      = 3234278
scattering = compton
emission   = freefree
absorption = freefree
abs_method = weight
polarized  = none
boosts     = true
dynamic    = false

<sampling>
weights   = emission
minweight = 1.e-10

<problem>
tnorm        = true
emin         = 0.01
emax         = 30.
rho_cgs      = 1.e-4
tgas_cgs     = 5.444097725001523e12
vel_cgs      = 2.99792458e10
l_cgs        = 1.4766250380501247e6
tfloor_cgs   = 1.e4
tceiling_cgs = 5.e9
```
The choices that matter:
* `mc_coord = kerr_schild_cartesian` with `<coord> m` and `a` gives the metric, and `general_pusher = true` integrates the geodesics (see [[General Relativity]] and [[Transport]]); with `varystep = true`, `stepsize` is the step as a fraction of the cell size, and 0.1 is the usual value.
* `emission = freefree` and `absorption = freefree` need no table. The generator also refuses `user`; `emission = table` with an `<opacitytable>` block works here exactly as in the first case.
* Photons are destroyed when they cross the horizon, so the inner region needs no boundary flag of its own; every face of the box is an escape boundary.
* The generator leaves out cells below the density `dcut` (code units) and above the temperature `tcut` (K), both in `<problem>` and off by default, which is the way to exclude a jet funnel or the floor material.

**Running.**
```
mpirun -n 48 bin/athena -i athinput.xrb
```
Setup takes a few minutes, most of it building the eight-level mesh. Transport runs at roughly 180 samples per second per rank. The snapshot is large: the run needed 9.3 GB per rank on 4 ranks (37 GB in total), so give it enough ranks, or nodes, that its share of the blocks fits each rank's memory.

**Spectra.**
```
python -m make_spectrum 80 0.01 100 xrb.out1.proc*.list --xunit kev --nmu 8 --yerror --combine --nproc 8
python -m plot_spectrum xrb.out1.spec --xunit kev --ploterr
```
`--nmu 8` bins the escaping light in the cosine of the angle between its direction and the z axis, which is the black hole's spin axis, with the two hemispheres folded together; `plot_spectrum.py --imu` picks an inclination (see [[Spectrum Analysis and Plotting]]). Images are made from the same lists with `make_image.py` (see [[Image Analysis and Plotting]]).
