### Lyman <var>&alpha;</var> Transfer in Isothermal Sphere
Here we present Lyman <var>&alpha;</var> transfer through a uniform isothermal sphere as example of how to run the code and plot the output.  

#### Obtaining the distribution
If you have not already obtained a copy of the code, one can start by cloning it
```
> git clone https://github.com/swdavis/athena.git
```
This will create a directory named `Athena` which contains the distribution.  All paths listed below start in this directory. You will also need to checkout the `monte_carlo` branch.
```
> cd athena
> git checkout monte_carlo
```
This distribution should have everything needed to perform the steps that follow.

#### Configuring and Compiling
An input file can be found in the Athena++ distribution at `inputs/mc/athinput.sphere_lya`. At the top we find the configuration instructions:
```
<comment>
problem   =  Lyman alpha escape from uniform isothermal sphere
reference =
configure = --prob=mc_sphere_lya -mc
```
Note that these are the minimum requirements, but it is often useful to compile with `-mpi` to speed up calculations if use of MPI is an option.  If HDF5 outputs are being requested, one also uses `-hdf5`.  One may also need to provide `--hdf5_path` followed by the path to the HDF5 library. But, for this problem we are not requesting HDF5 outputs so we configure and then compile with
```
> python configure.py --prob=mc_sphere_lya -mc -mpi
> make clean
> make all
```
This produces the `bin/athena` file.  In order for this two work, we need to make sure the MPI libraries are in out current path, so one may need to call `module load mpi` or some equivalent depending on your system. Note that we do note set `--coord=spherical_polar` when configuring. In principle, the problem could be designed for spherical polar coordinates but we have instead chosen to configure the test problem do the run in Cartesian coordinates and terminate integration when the photon has crossed a radius. This means that we will have to provide a user defined function check the total displacement from the origin every time the photon sample has moved.  The advantage of this choice is that integration in Cartesian is faster and we do not need to worry about initializing the photon samples just off the origin to avoid dealing with the coordinate singularity at the origin.

#### Understanding and Modifying the Input File
Now we copy the input file to our running directory, but we may want to make some changes to the run.  Lets look at the relevant blocks.

First the `<job>` block:
```
<job>
problem_id = sphlya   # problem ID: basename of output filenames
```
This tells us that output file produced from the run will begin with the string `sphlya`.

Next the `<output>` block(s):
```
<output1>
file_type = phlist
```
The only output requested is a `PhotonList`.  We could request a spectrum, but (currently) the `Spectrum` output is designed primarily with continuum spectra in mind.  In principle, we could request linear binning and choose our energy range to bracket the rest energy of the Lyman <var>&alpha;</var> but given the current capabilities, it is easier to generate a list and use a specialized Python script to generate a spectrum.

The `PhotonList` is also useful for producing other plots.  For this test, we are also interested in the escape time distribution of Lyman <var>&alpha;</var> photons from the sphere, which can be constructed from the time variable in the `PhotonList`

Next the `<mesh>' block:
```
<mesh>
nx1        = 1         # Number of zones in X1-direction
x1min      = -5.0e11   # minimum value of X1
x1max      = 5.0e11    # maximum value of X1
ix1_mc_bc  = destroy   # inner-X1 boundary flag
ox1_mc_bc  = destroy   # outer-X1 boundary flag
nx2        = 1         # Number of zones in X2-direction
x2min      = -5.0e11   # minimum value of X2
x2max      = 5.0e11    # maximum value of X2
ix2_mc_bc  = destroy   # inner-X2 boundary flag
ox2_mc_bc  = destroy   # outer-X2 boundary flag
nx3        = 1         # Number of zones in X3-direction
x3min      = -5.0e11   # minimum value of X3
x3max      = 5.0e11    # maximum value of X3
ix3_mc_bc  = destroy   # inner-X3 boundary flag
ox3_mc_bc  = destroy   # outer-X3 boundary flag
```
Many of these choices are somewhat arbitrary.  The key is that the boundaries must be chosen so that the faces of the cell containing the origin encapsulates a sphere with the radius designated in the `<problem>` block.  Since we set `radius = 1e11` the default values are fine. We choose `destroy` as the boundaries so that if we do not choose the radius appropriately, there will be a large number of destroyed photons to warn us something has gone wrong.

Next the `<hydro>` block:
```
<hydro>
gamma = 1.666666666666667 # gamma = C_p/C_v
```
This is primarily required for hydro runs but this requirement is retained for Monte Carlo because `gamma` is assumed to be initialized in the default scheme for computing the gas temperature.  Any non-zero value should suffice.

Next the `<montecarlo>` block:
```
<montecarlo>
nphot     = 1000        # number of photon samples
iseed     = 121501      # pseudorandom number seed
scattering = resonance  # scattering method
polarized = false       # polarization flag
```
This is a relatively low amount of photons, in part because the default optical depth is a large number and each photon sample is computationally expensive.  To obtain a tractable calculation, we will lower this optical depth and increase this number, setting `nphot = 10000`.  Note that since we have not set `cadence`, there will be no checkpointing and output files will only be written when the entire calculation completes.  `iseed` can be set to any integer. If one wants to produce independent realizations of the problem `iseed` must be changed between successive runs. Setting `scattering = resonance` ensure that Lyman <var>&alpha;</var> scattering will be performed as that is the default (currently only) choice for resonance scattering.  The choice `polarized = false` is not necessary because this is the default, but not doing any harm, either.  All other variables are set to defaults (see [[The Input File]]).

Finally, the `<problem>` block:
```
<problem>
temp     = 1.e4    # isothermal temperature
tau      = 1.e6    # line center optical depth
radius   = 1.e11   # radius of sphere
x0 = 0.            # initial energy in Doppler units
```
These are the parameters controlling the run. `x0 = 0.` means the photon sample will be initialized with an energy (frequency) corresponding to line center, `temp = 1.e4` will set the temperature to 10<sup>4</sup>K, `radius = 1.e11` sets the radius of the sphere to 10<sup>11</sup>cm, and `tau = 1.e6` sets the line center optical depth to 10<sup>6</sup>.  Since we have upped the number of photons, it is probably pertinent to reduce `tau` so that we have a quick run.  Let's try `tau = 1.e4`.

#### Running the Code
Now we can run the code with our modified problem generator. In this case we run with MPI using 11 processes (1 director and 10 workers):
```
> mpirun -np 11 athena -i athinput.sphere_lya
```
This (of course) assumes that the `athena` binary has been copied to the current directory or is in the path.  This should take about a minute or less to run.  When finished, it will print some diagnostic output to the screen, including the wall clock time of the calculation and (currently) information about the number of escaping and absorbed photons, and the total number of scatterings.

In this case ten `PhotonList` output files should produced -- one for each worker process:
```
sphlya.out1.proc10.00000.list
sphlya.out1.proc1.00000.list
sphlya.out1.proc2.00000.list
sphlya.out1.proc3.00000.list
sphlya.out1.proc4.00000.list
sphlya.out1.proc5.00000.list
sphlya.out1.proc6.00000.list
sphlya.out1.proc7.00000.list
sphlya.out1.proc8.00000.list
sphlya.out1.proc9.00000.list
```

#### Using the Output
We first join the individual `PhotonList` output files into a single file:
```
> python joinlists.py sphlya.out1 11 0 0 -rm
```
`joinlists.py` can be found in the `vis/python/montecarlo` directory.  This deletes the original files and produces a single file named `sphlya.out3.list`. Now we want to use this list to make a `Spectrum`.  There are standard Python scripts for doing this in `vis/python/montecarlo` but these are (currently) calibrated towards continuum spectra.  To make a spectrum that will have units of Doppler widths on the horizontal axis, we use special purpose scripts found in `vis/python/montecarlo/problem_specific/sphere_lya`:
```
> python make_lyaspec.py sphlya.out1.list 64 1.e4 10.
```
This generates a `Spectrum` file named `sphlya.out1.spec`.  The first three parameters are the input photon list file name, the number of spectral bins, and the temperature of the sphere, respectively.  The last parameter specifics that the bins should extend from `-10` to `10` Doppler widths. Finally, we plot the spectrum using
```
> python plot_lya.py sphlya.out1.spec
```
This produces an output file named `sphlya.out1.pdf` by default.  The default is linear in intensity but other option can be specified and can be seen by examine the script or running with the `--help` option.

We can also use the `PhotonList` to make a plot of the escape time distribution.  This requires running
```
> python make_escape_time.py sphlya.out1.list 64 0. 300.
```
This bins the photons according to their escape time, with bins extending from 0 to 300 seconds. It produces an output file named `sphlya.out1.tdist` which is just a three column ascii file.  This can be plotted with
``` 
> python plot_time.py sphlya.out1.tdist 
```
with the default input parameters plotting horizontal time axis in units of seconds.

#### Understanding the Problem Generator
Now take a look at the problem generator.  All problem generators can be found in `src/pgen/` and this problem is specified the `mc_sphere_lya.cpp` file.  The top of the file includes a brief description of the problem generator and the include statements for a number of system header files and several Athena++ specific header files.  Note that any statement beginning with a `#` is a pre-processor directive that is evaluated at compilation.  Hence the check `#if !MONTE_CARLO_STATIC` is evaluated at compilation (at the very end since problem generators are compiled last).

This problem generator uses an anonymous `namespace`. The variables in anonymous namespace act global variables within the translation unit, which means all functions defined in the `mc_sphere_lya.cpp` file.  The alternative would be to add `static` and declare the variables outside of any function, but for various reason anonymous namespaces are generally preferred.  In practical terms, this means the variables like `rad0` can be initialized in one function within the file, and then used by another function.  Two function declarations also appear in the `namespace`.  Theses functions will be used to determine when to stop integrating photon samples and will be enrolled and defined below.

The function `MeshBlock::ProblemGenerator` is a standard Athena++ function that is used to initialize physical variables that are integrated or needed for integration of (magneto)hydrodynamics, etc.  For Monte Carlo applications, it is primarily used to initialize the hydro variables that are needed for computing opacities, emissivity, and other properties that are needed for radiation transfer.  The key thing to understand is that the conserved variables (density, momentum density, and total energy density) are what need to be initialized here.

The next function is `MonteCarlo::InitUserMonteCarloData`, which is present solely to enroll the user defined function for terminating the integration by calling `EnrollUserWorkInMove` which takes the name of the function as an argument.  The default is to enroll `Spherical Escape` which will terminate the integration when the photon sample has crossed the surfaces of a sphere with radius equal to that supplied in the input file `<problem>` block.  If a `time` is specified, then it will override the default behavior and stop integration when a specific time is reached for each photon sample, regardless of whether it has reached the required radius.

The next function is `MonteCarloBlock::MonteCarloProblemGenerator`.  This differs slightly from the `MeshBlock::ProblemGenerator` in that it is only used to initialized user defined variables that will be used repeatedly in the `MonteCarloBlock::InitializePhoton` function.  Anything required for initialization of photons or user functions that only needs to be evaluated once should be evaluated here. For example, most of the variables defined in the `namespace` are initialized here.

The next function `MonteCarloBlock::InitializePhoton` is called every time a new photon sample is created.  Hence, it should only include the minimum computations required for initializing the variables contained in the `Photon` class.

Finally, there is another `namespace` statement which contains the definitions of the `SphericalEscape` and `TimedEscape` functions that were declared in the `namespace` near the top of the file.  Any function headers provided in the `namespace` at the top of the problem generator should be provided here.