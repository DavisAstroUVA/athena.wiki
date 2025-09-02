### Select a Coordinate System
Currently the following coordinate systems are compatible with Monte Carlo transfer:
* Cartesian (default; <var>x</var>, <var>y</var>, <var>z</var>)
* Cylindrical coordinates (<var>r</var>, <var>&#981;</var>, <var>z</var>)
* Spherical-polar coordinates (<var>r</var>, <var>&theta;</var>, <var>&#981;</var>)
* Various general-relativistic coordinates:
  * Minkowski
  * Boyer-Lindquist
  * Kerr-Schild

To select a coordinate system, configure the code with the `--coord [coord]` option. For example:
```
> python configure.py --prob mc_sph_tran -mc --coord spherical_polar
```
The names of coordinate systems are corresponding to the file names in `src/coordinates`, and are listed in the help message (use the `-h` option).

### Notes about MC implementations
Currently, there are two modes for which photon movement (pushing) is handled (see [[Transport]]).  For cartesian and spherical-polar, photons are moved along straight lines until they have travelled requisite mean free path or hit a cell face.  Alternatively, photons can be moved using the general transport scheme that covariantly integrates the geodesic equation.  This option must be used for integrations in cylindrical, Boyer-Lindquist, and Kerr-Schild geometries.  This option can also be used for integrations of cartesian or spherical polar but `general_pusher` must be set to `true` in the `<montecarlo>` input block.

### Adding New Coordinate systems
Although a user coordinates interface is not yet provided, new coordinates can be added.  Monte Carlo coordinates are implemented in the `MCCoordinate` class and require specification of functions for evaluating the metric, inverse metric, and connection coefficients. 