### Images
An image is a map of the escaping light as a distant observer sees it. Images are made after the run from photon lists (there is no in-run image output): each photon is placed in the image plane of an observer looking back along the photon's direction, at its impact parameter, the part of its position perpendicular to its direction, in the units of the list's positions. Observers are binned by the cosine of the inclination of the direction and photons by energy, so an image file holds a stack of images, one per inclination bin and energy bin, each with the surface brightness (erg/s per unit area per steradian of direction, and per Hz when there is more than one energy bin) and, for a polarized run, the Stokes planes Q, U and possibly V, stored summed like the intensity. The axes are the sky's, north up and east left: y toward the +z pole of the domain, x toward decreasing azimuth.

The file is unformatted binary with an ASCII header giving the bin counts, the integration time and the unit of the positions, and ends in `.img`. Images are read and written as dictionaries by `athena_mc.py` (`read_image`, `write_image`), with the pixel values in `image['intensity']`.

#### Making images from lists
`make_image.py` bins list files into images:
```
python make_image.py 20. 20. problem.out1.proc*.list --nx 64 --ny 64 --combine --ninc 4 --imin 0. --imax 1.
```
This reads every list of the run, sums the ranks of each output interval into one 64 by 64 pixel image from -20 to 20 in both directions (list units), with four inclination bins over the upper hemisphere, and with `--combine` averages the intervals weighted by their durations into `problem.out1.img`; without `--combine` each interval becomes `problem.out1.<interval>.img`. Other options: `--xmin` and `--ymin` for a plane not centred on the origin, `--ninc`, `--imin`, `--imax` (default 16 bins over -1 to 1, so the two hemispheres are separate), `--nen`, `--emin`, `--emax` for logarithmic energy bins in keV (default one bin over everything), `--unit` to record a unit for the axis labels, `--screen NAME` to leave photons out (see [[Photon List Analysis]]), `--calclum`, `--nproc N`, and `--outfile`. The full list comes from `--help`. The lists are grouped as for spectra (see [[Spectrum Analysis and Plotting]]), and `combine_spectra.py` has no image counterpart: images of several runs are combined with `athena_mc.add_images()`.

#### Plotting
`plot_image.py` draws one plane of an image:
```
python plot_image.py problem.out1.img --iinc 3 --logc
python plot_image.py problem.out1.img --iinc 3 --ie 1 --type polfrac --vmax 0.2 -p --step 4 -a
```
`--iinc` and `--ie` pick the inclination and energy bin (both default to 0; cos(inclination) increases with `--iinc`). `--type` chooses the quantity: `intensity` (default), a Stokes plane `q`, `u` or `v`, `polfrac` or `polangle` in degrees; the Stokes planes and the fraction are divided by the intensity pixel by pixel unless `--unnormalized`, which shows the polarized intensity instead. `--xmin`, `--xmax`, `--ymin`, `--ymax` zoom in; `-c` names the colormap (`twilight` suits the cyclic angle), `--vmin`, `--vmax`, `--vnorm` and `--logc` set the color scale (intensity defaults to five decades below its maximum; `polfrac` and `polangle` default to a minimum of 0, so `--logc` needs `--vmin` with them); `-p` draws the polarization direction as a bar in every `--step`'th pixel, with `-a` averaging the Stokes planes over each block of pixels rather than sampling one; `--outfile` names the figure. The polarization angle is referenced as on [[Frames and Polarization Conventions]].

#### Notebook
`analyze_images.ipynb` in `vis/python/montecarlo/` makes and plots images in one place, built as the spectrum notebook is: `make_params` and `plot_params` mirror the two scripts' options and the scripts' own functions do the work. `LISTS`, `MAKE`, `PLOT`, `SAVE` and `SCREEN` are as in the spectrum notebook; the plotting cell makes one figure per image file, inclination bin (`IINC`) and energy bin (`IE`), with `type` choosing the quantity, and names each saved figure after the image with the bins and type appended. The general description of both notebooks is on [[Photon List Analysis]].

#### Errors
Images carry no per-pixel errors. The estimate is the scatter between the per-interval images of a `nout > 1` run, made without `--combine`; where a pixel's value rests on a few heavy samples, as under `weights = emission` on a mesh whose bright cells dominate, that scatter is the only honest measure.
