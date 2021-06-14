### Spectra
A brief description of the `Spectrum` output is provided in [[Outputs]].  At it its core, a `Spectrum` output is just a normalized, weighted histogram of photon samples that have been designated as escaping the domain.  It is always binned in terms of photon energy or some equivalent variable (frequency or wavelength), but can also (optionally) be binned in polar and azimuthal angle.

The outfile has the form of unformatted binary storing the primary data arrays and an ascii header providing metadata, such as the number of bins in energy and angle as well as other ancillary information needed to properly read and interpret the unformatted arrays.

#### Reading, Writing and Creating `Spectrum` Outputs
If one or more `Spectrum` outputs are specified in the athinput file, outputf files will automatically be written in the stardard format described above.  Support for reading, writing, and manipulating these `Spectrum` outputs is provided by the `athena_mc_spec.py` file in the `vis/python/montecarlo` directory.`Spectrum` outputs are read as dictionaries.  These dictionaries, in turn, can be written as standard `Spectrum` output files.

A `Spectrum` can be created from a `PhotonList` by first reading the list into a dictionary format and creating a `photons` class instance. This instance can then be passed to the `make_spectrum` function provided in the `athena_mc_spec.py` and written to file.  A script named `makespectrum.py` is provided in `vis/python/montecarlo` for this purpose.  And example invocation is:
```
> python makespectrum.py problem.out1.list 100 0.1 40. --nmu 8 --nphi 1 --xunit='kev'
```
This would read in the `PhotonList` contained in `problem.out1.list` and generate a spectrum with `100` energy bins extending from `0.1` to `40` keV.  There would be `8` bins in <var>&mu;</var>, which is the cosine of the polar angle <var>&theta;</var> and only a single bin in the azimuthal direction <var>&phi;</var>.  Several default options would be assumed, including:
* <var>&mu;</var> would extend from 0 to 1
* <var>&phi;</var> would extend from 0 to 2<var>&pi;</var>
* the x-axis units are assumed to be in eV if we had not selected `kev`
* the photon energies are binned logarithmically
* the default output file would be named `problem.out1.spec`
A full list of options for modifying these defaults can be obtained by running with the `--help` option.

#### Plotting `Spectrum` Outputs
Once a `Spectrum` has been read, it can be plotted using the `plot_spectrum` and (if polarized) `plot_polarization` functions also contained in `athena_mc_spec.py`.  The script `plot_spectrum.py` is provided in `vis/python/montecarlo` for plotting an input `Spectrum` file.  For example:
```
> plot_spectrum.py problem.out1.spec --imu='sum'
```
This would plot spectrum generated above, integrating over polar angle to get the angle integrated flux from the `Spectrum`.  A large number of options are provided for controling the plot axes, including the units to be plotted and error bars.  The full list can be obtained by calling with the `--help` option.
