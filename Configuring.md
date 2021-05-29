### Configuration Script
The configuration script (configure.py in the code root directory) is written in Python. Python 2.7 or above is required to run it (older versions may work if the argparse module is included, but they not officially supported). The configuration script selects the source code and generates a Makefile according to specified options. Use of the Monte Carlo module requires configuring with the `-mc` option. In order to see the list of available options, within the code root directory use:

    > python configure.py -h

### Options

The following option flags are available for use with Monte Carlo. --option [...] means a parameter is required, and the possible choices for each option are shown in the help message.

* `-h, --help` : show the help message
* `-mc` : enable Monte Carlo calculations
* `--prob [problem_generator]` : select a problem generator (from `src/pgen/` matching filename)
* `--coord [coordinates]` : select a coordinate system (from `src/coordinates/` matching filename)
* `-g` : enable general relativity
* `-debug` : enable debug flags; override other compiler options
* `-float` : enable single precision (default is double precision)
* `-mpi` : enable MPI parallelization
* `-hdf5` : enable HDF5 Output (requires the HDF5 library)
* `--hdf5_path [path]` : path to HDF5 libraries
* `--cxx [compiler]` : select a C++ compiler and predefined compiler flags (works with or without `-mpi`)
* `--ccmd [compiler command]` : set a compiler command overriding `--cxx` (when `-mpi` is not used)
* `--cflag="[compiler flags]"` : add additional flags to be given to compiler (appended, allowing for previous flags to be overridden) 
* `--include [path]` : use `-Ipath` when compiling object files
* `--lib_path [path]` : use `-Lpath` when linking binary executable
* `--lib [library]` : use `-llibrary` when linking binary executable

Note, the `argparse` module allows each long option and parameter to be specified via `--option=parameter` or `--option parameter`.