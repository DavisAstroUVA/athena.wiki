The executable `bin/athena` is created after compilation. To start a run, specify an input file (see [[The Input File]]) corresponding to the problem generator the code was configured with:

    athena -i athinput.example

By default all output files are created in the current working directory. The code writes its progress and a report after each transport interval to stdout: the samples emitted, escaped, absorbed and destroyed, the scatterings per sample, the effective sample count of the escapers, the timing (samples per wall second, CPU seconds per sample) and the peak memory per rank. Redirect it to a file; the analysis of a run starts from that report.

For parallel runs, see [[Using MPI]]. A static run on a large snapshot can take hours; `nout > 1` writes the outputs after each interval, so an interrupted run keeps what it has done, and the intervals are the error estimate (see [[Outputs]]).

### Command-line options
The list of options as well as the code configuration is given by the `-h` switch:

    athena -h

* `-h` : show the help message
* `-i <file>` : specify an input file (default = athinput)
* `-r <file>` : restart from a restart file (dynamic runs; see [[Dynamic Runs]])
* `-d <directory>` : specify a run directory (default = current directory)
* `-n` : parse the input file and quit
* `-c` : show configuration and quit
* `-m <nproc>` : output the mesh structure and quit (see the standard Athena++ documentation)
* `-t hh:mm:ss` : set a wall time limit, after which a dynamic run writes a final output and stops

Any input parameter can be overridden on the command line as `block/parameter=value`, for example

    athena -i athinput.mctde montecarlo/nphot=1000000 opacitytable/two_band=false

The parameter must exist in the input file for the override to apply.

Static runs are not restarted: each is complete in itself, and a longer run is more intervals or more samples. Dynamic runs restart from their restart files, with the random-number state of every block carried along.
