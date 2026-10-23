### Select a Coordinate System
The following coordinate systems are compatible with Monte Carlo transfer:
* Cartesian (default; <var>x</var>, <var>y</var>, <var>z</var>)
* Cylindrical coordinates (<var>r</var>, <var>&#981;</var>, <var>z</var>)
* Spherical-polar coordinates (<var>r</var>, <var>&theta;</var>, <var>&#981;</var>)
* General-relativistic coordinates (configure with `-g`, see [[General Relativity]]):
  * Minkowski
  * Boyer-Lindquist (through Kerr-Schild with `boyerlindquist = true`)
  * Kerr-Schild, spherical
  * `gr_user`, a user-defined metric; the module supplies Cartesian Kerr-Schild (`mc_coord = kerr_schild_cartesian`) and sheared flat coordinates for tests (`mc_coord = snake`) on it

To select a coordinate system, configure the code with the `--coord [coord]` option. For example:
```
python configure.py --prob mc_sph_tran -mc --coord spherical_polar
```
The names of coordinate systems correspond to the file names in `src/coordinates`, and are listed in the help message (use the `-h` option). With `gr_user` the Monte Carlo coordinate system is chosen by `mc_coord` in the `<montecarlo>` block.

### Notes about the Monte Carlo implementation
There are two ways photons are moved (see [[Transport]]). In Cartesian and spherical-polar coordinates, photons move along straight lines until they have covered their optical depth or reach a cell face, one cell at a time. The general pusher integrates the geodesic equation step by step and is used for every other coordinate system: cylindrical coordinates, every GR metric, and the user-defined coordinate systems. It can also be used in Cartesian or spherical-polar coordinates by setting `general_pusher = true` in the `<montecarlo>` block, which is how the general pusher is tested against the cell-by-cell pushers in flat spacetime; in that case set `varystep = true` with a fractional `stepsize`, since the fixed affine step is far too small for a large cell.

The polar boundary of a spherical grid is where the general pusher has known defects, recorded in the repository (`doc/monte_carlo/polar_axis_notes.md`): a photon that reaches the axis is destroyed with a warning, and the integrator can run away near <var>&theta;</var> = 0. The cell-by-cell spherical-polar pusher does not share them.

### Adding new coordinate systems
Monte Carlo coordinates are implemented in the `MCCoord` class and require the metric, the inverse metric and the connection coefficients. A new coordinate system is added there as Cartesian Kerr-Schild and snake coordinates are, and selected with `mc_coord`.
