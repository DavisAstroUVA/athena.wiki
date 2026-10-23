### Configuration Script
The configuration script (`configure.py` in the code root directory) is written in Python 3. It selects the source code and generates a `Makefile` and `src/defs.hpp` according to the options given. Use of the Monte Carlo module requires configuring with the `-mc` option. To see the list of available options, within the code root directory use:

    python configure.py -h

Every problem generator's input file records the configure line it needs in its `<comment>` block, for example `configure = --prob=mc_readhdf --coord=spherical_polar -mc -mpi -hdf5`.

### Options

The following option flags are the ones a Monte Carlo build uses. `--option [...]` means a parameter is required; the possible choices are shown in the help message.

* `-h, --help` : show the help message
* `-mc` : enable Monte Carlo calculations
* `--prob [problem_generator]` : select a problem generator (from `src/pgen/`, matching the file name; the Monte Carlo ones are named `mc_*`)
* `--coord [coordinates]` : select a coordinate system: `cartesian`, `cylindrical`, `spherical_polar`, `minkowski`, `schwarzschild`, `kerr-schild`, or `gr_user` for a user-defined metric (see [[Coordinate Systems]])
* `-g` : enable general relativity (see [[General Relativity]])
* `-b` : enable magnetic fields (needed only when the fluid state carries them)
* `-mpi` : enable MPI parallelization (see [[Using MPI]])
* `-omp` : enable OpenMP in the hydrodynamics; the Monte Carlo transport is not threaded
* `-hdf5` : enable HDF5 output and the reading of athdf snapshots (requires the HDF5 library)
* `--hdf5_path [path]` : path to the HDF5 library, needed where the compiler does not find it; a parallel HDF5 requires `-mpi`
* `-gsl` : draw random numbers with the GNU Scientific Library instead of the C++ standard library (see [[Pseudo Random Numbers]])
* `-debug` : enable debug flags (`-g -O0`), overriding other compiler options
* `-float` : enable single precision (default is double precision)
* `--cxx [compiler]` : select a C++ compiler and predefined compiler flags (works with or without `-mpi`)
* `--ccmd [compiler command]` : set a compiler command overriding `--cxx` (when `-mpi` is not used)
* `--cflag="[compiler flags]"` : add flags to the compiler call (appended, so they can override previous flags)
* `--include [path]` : use `-Ipath` when compiling object files
* `--lib_path [path]` : use `-Lpath` when linking the executable
* `--lib [library]` : use `-llibrary` when linking the executable

The `argparse` module allows each long option and parameter to be specified as `--option=parameter` or `--option parameter`.

Reconfiguring changes the `Makefile` and `src/defs.hpp`, so a `make clean` must follow before `make` (see [[Compiling]]).
