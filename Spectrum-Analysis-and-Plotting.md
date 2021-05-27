### Spectra
A brief description of the `Spectrum` output is provided in [[Outputs]].  At it its core, a `Spectrum` output is just a normalized, weighted histogram of photon samples that have been designated as escaping the domain.  It is always binned in terms of photon energy or some equivalent variable (frequency or wavelength), but can also (optionally) be binned in polar and azimuthal angle.

The outfile has the form of unformatted binary storing the primary data arrays and an ascii header providing metadata, such as the number of bins in energy and angle as well as other ancillary information needed to properly read and interpret the unformatted arrays.

#### Reading, Writing and Creating `Spectrum` Outputs
If one or more `Spectrum` outputs are specified in the athinput file, outputf files will automatically be written in the stardard format described above.  

#### Plotting `Spectrum` Outputs