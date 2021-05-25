[SWD: Remove extraneous when mergin]

Configuration Script

The configuration script (configure.py in the code root directory) is written in Python. Python 2.7 or above is required to run it (older versions may work if the argparse module is included, but they not officially supported). The configuration script selects the source code and generates a Makefile according to specified options. In order to see the list of available options, within the code root directory use:

> python configure.py -mc

Options

The following option flags are available for use with Monte Carlo. --option [...] means a parameter is required, and the possible choices for each option are shown in the help message.

-h, --help : show the help message
-mc : enable Monte Carlo calculations
-g : enable general relativity