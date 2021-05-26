The executable binary file `bin/athena` is created after compilation. In order to start a simulation, you need to specify an input file (see also [[The Input File]]) corresponding to the problem generator specified in configuration.

    > athena -i athinput.example

By default, all the output files are created in the current working directory. The code will output simulation progress and some diagnosis messages to stdout.

For parallel simulations, see [[Using MPI]].

### Command-Line Options
A variety of command-line options have been implemented in Athena. The list of the options as well as the code configuration is given by the `-h` switch.

    > athena -h

* `-h` : show the help message
* `-i <file>` : specify an input file (default = athinput)
* `-r <file>` : restart from a restarting file
* `-d <directory>` : specify a run dir (default = current dir)
* `-n` : test an input file and quit
* `-c` : show configuration and quit
* `-m <nproc>` : output mesh structure and quit (see standard Athena++ documentation)
* `-t hh:mm:ss` : set wall time limit for final output

Note that not all of this functionality is currently supported with Monte Carlo.  For example, for the currently implemented post-processing mode, there is limited utility in restarts so it is not currently implemented.


