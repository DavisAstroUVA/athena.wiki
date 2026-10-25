### Photon Lists
A brief description of the `PhotonList` output is provided in [[Outputs]]. It is a list of the properties of every photon sample that escaped: the weight, the position and time at exit, the energy, the direction, the Stokes parameters if the run was polarized, and any user variables the generator stored (`nuser`). The Python tools live in `vis/python/montecarlo/`. Put that directory and `vis/python` on `PYTHONPATH`, which lets your own scripts and notebooks `import athena_mc`, and run the tools from any directory by module name: `python -m make_spectrum ...`, `python -m plot_spectrum ...`. `PYTHONPATH` governs imports only, so `python make_spectrum.py` without the `-m` works only from inside that directory.

A list file ends in `.list`. A run writes one file per rank and per output interval, named `<problem_id>.out<n>.proc<rank>.<interval>.list`; a serial run with `nout = 10` and `output2` a list writes
```
problem.out2.proc0.00000.list
...
problem.out2.proc0.00009.list
```
and a run on two ranks twenty files. Each file holds the escapers of its rank in its interval, and its header records the interval's duration and total sample count, so that the tools normalize to photons per unit time.

#### Reading lists
`athena_mc` is the library, a package whose submodules are `lists` (photon lists), `binning`, `spectra`, `images` and `plotting`; `import athena_mc as athenamc` gives every public name, and only `plotting` imports matplotlib. `read_list_generator(filename)` streams a list in chunks, so that a 30 GB set of lists is read at constant memory: its first yield is the header, the following yields are chunks of rows, and `Photons.from_chunk(header, chunk)` wraps a chunk as an object with named arrays (`weight`, `energy`, `x1`, `x2`, `x3`, `x0`, `k1`, `k2`, `k3`, the Stokes parameters, `user`). The header also records the coordinate system and the basis the wavevector is stored in, which the tools use to bin angles correctly (see [[Frames and Polarization Conventions]]).

#### Spectra, images and bands from lists
The tools take any number of list files, group them by run and output interval, sum the ranks of an interval, and treat each interval as one estimate. An interval with no photons, such as the list a dynamic run writes at its start, is skipped with a warning.

* `make_spectrum.py NX XMIN XMAX LIST... [--xunit kev] [--yerror] [--combine]` bins the photons into a spectrum per interval (`<base>.<interval>.spec`), or with `--combine` averages the intervals weighted by their durations into `<base>.spec`; `--nmu`, `--nphi` and `--anglebin` bin in angle. See [[Spectrum Analysis and Plotting]].
* `make_image.py` bins the photons by their impact parameter for a distant observer, in bins of inclination and energy, into an image file (`.img`); `plot_image.py` plots it. See [[Image Analysis and Plotting]].
* `band_luminosity.py RUNDIR [RUNDIR2] --base problem.out1 --bands 0.1 0.3 1 3 10` prints the luminosity of each band for every interval, the mean and the standard error from the scatter between intervals, and with a second run the ratio of the two with that error. Its total column includes every photon, which catches a few samples with absurd energies that no band sees.
* `scattering_histogram.py` shows the distribution of the per-photon scattering count, read from the user variable the generator copied it into (`--nscat-col`), which in a resonant-line run is where the cost goes.
* `family_stats.py` groups the escapers of a weight-window run by their birth photon and prints the photon-level and family-level effective counts.

#### The notebooks
`analyze_spectra.ipynb` and `analyze_images.ipynb` in `vis/python/montecarlo/` make and plot spectra or images in one place, with the same code as the scripts: each notebook holds parameter dictionaries that mirror the options of `make_spectrum.py` and `plot_spectrum.py` (or `make_image.py` and `plot_image.py`), assembles the command line from them with `mc_cli.argv_from()` and calls the scripts' own `parse_args()`, `main()` and `make_figure()`. So the scripts' `--help` documents every entry, the notebooks add no second interface, and a result made in a notebook is the one the script would make.

To use one: copy it next to the run (or open it where it is), set `ATHENA_VIS` in the first cell to `vis/python/montecarlo` if the copy lives elsewhere, and set `LISTS` to the list files, by default `glob('xrb.out1.proc*.list')`. Then edit the `make_params` dictionary (`None` or `False` leaves an option out) and the `plot_params` dictionary, and run the cells. Three flags at the top say what runs: `MAKE` bins the lists and writes the spectra or images to disk, `PLOT` plots them, `SAVE` saves each figure. With `MAKE` off and `PLOT` on, the files already on disk (`PLOT_FILES`) are plotted, so the plotting cells can be re-run as often as needed without reading the lists again. A screen is a function defined in the notebook and assigned to `SCREEN`, taking a `Photons` chunk and returning True for the photons to leave out, exactly as a `--screen` function does. The spectrum notebook plots several spectra on one set of axes, with `imu` and `iphi` choosing angle bins (`'sum'` integrates, `'ave'` averages over azimuth) and `labels` naming the curves; the image notebook makes one figure per image file, inclination bin (`IINC`) and energy bin (`IE`), with `type` choosing intensity, a Stokes plane, the polarization fraction or angle.

**Screening.** Every tool that bins lists accepts `--screen NAME`, where `NAME` is a function in a file `screen.py` in the working directory (or on `PYTHONPATH`). The function receives a `Photons` chunk and returns `True` for the photons to leave out. A typical screen keeps only the photons that left through the outer boundary of a spherical mesh:
```python
def inner(phots):
    return phots.x1 < 10.      # exit radius below 10: fell in through the inner boundary
```
used as `make_spectrum.py ... --screen inner`.

**Several processes.** `make_spectrum.py`, `make_image.py` and `band_luminosity.py` take `--nproc N` and read the files of each interval in N processes, each summing its share. The files are independent until the sum, so the result is the serial one to round-off, and the saving is bounded by the number of files per interval, by the disk, and by the cores free on the machine. With `--nproc` the per-chunk progress lines are not printed.

#### Joining lists
`joinlists.py` joins the per-rank files into one list per run, or with `--multiout` one per interval, streaming the data and correcting the header totals. The spectrum and image tools read sets of files directly, so joining is only needed when a single file is wanted for its own sake.

#### Errors
The per-bin errors a spectrum carries (`--yerror`) are sample estimates from the weights and are honest where the effective sample count of a bin is large. Where the weights are heavy-tailed, as under `weights = emission` on a mesh whose bright cells dominate, or where the copies of a weight-window run are correlated, the estimate is biased low; `--family-cols T E` makes it family-level for window runs, and the scatter between intervals of a `nout > 1` run is the estimate that needs no assumption. `make_spectrum.py --nbatch N` stores random batches of photons in the spectrum, from which the plotting scripts take jackknife errors of every derived quantity (see [[Spectrum Analysis and Plotting]]).
