### Spectra
A brief description of the `Spectrum` output is provided in [[Outputs]]. At its core, a spectrum is a normalized, weighted histogram of the photon samples that escaped the domain: always binned in photon energy (or an equivalent variable, frequency or wavelength), and optionally in polar and azimuthal angle. A spectrum is either written by the code during the run (`file_type = spec`) or made after the run from photon lists, which is the usual way since the binning can be changed afterwards.

The file is unformatted binary with an ASCII header giving the number of bins, the bin edges, the integration time, the coordinate system and the frame the angles refer to. Spectra are read and written as dictionaries by `athena_mc` in `vis/python/montecarlo/` (`read_spectrum`, `write_spectrum`), with the intensity in `spectrum['intensity']`, shaped (Stokes, phi bin, mu bin, energy bin), and the errors in `spectrum['errors']`.

#### Making spectra from lists
`make_spectrum.py` bins list files into spectra:
```
python -m make_spectrum 100 0.1 40. problem.out1.proc*.0000?.list --xunit kev --nmu 8 --nphi 1 --yerror --combine
```
This reads every list of the run, sums the ranks of each output interval into one spectrum with 100 logarithmic bins from 0.1 to 40 keV, 8 bins in <var>&mu;</var> (the cosine of the polar angle) and one in azimuth, with the per-bin statistical errors, and with `--combine` averages the intervals weighted by their durations into `problem.out1.spec`; without `--combine` each interval becomes `problem.out1.<interval>.spec`, for looking at the variation between intervals. Other options: `--xunit ev|kev|nu|lambda`, `--linearx`, `--mumin`, `--mumax`, `--phimin`, `--phimax`, `--anglebin cartesian|spherical|hybrid` (which axis the angle is measured against, see [[Frames and Polarization Conventions]]), `--screen NAME` to leave photons out (see [[Photon List Analysis]]), `--family-cols T E` for family-level errors in weight-window runs, `--nbatch N` to store random batches of photons for jackknife errors (needs `--yerror`, see below), `--calclum` to print each interval's luminosity, `--nproc N` to read the files of an interval in N processes (see [[Photon List Analysis]]), and `--outfile`. The full list comes from `--help`.

`combine_spectra.py` combines spectrum files that already exist: `-m statistical` sums shares of one interval (the ranks), `-m time` averages complete spectra weighted by integration time (intervals, or independent runs). It prints each input's luminosity as the check on which was meant. Spectra made with `--nbatch` carry their batches through both methods, and combine only with spectra that have the same number of batches.

#### Plotting
`plot_spectrum.py` draws one or more spectra on one set of axes:
```
python -m plot_spectrum problem.out1.spec --xunit kev --ploterr
python -m plot_spectrum run_a/problem.out1.spec run_b/problem.out1.spec --labels "run a" "run b" --xmin 0.01 --xmax 10
```
`--yunit nulnu|lnu|counts` picks the quantity, `--imu` and `--iphi` pick angle bins (`sum` integrates over the angle, `ave` averages over azimuth), `--rebinx N` merges bins, `--bbtemp` overlays a blackbody, and `--outfile` names the figure (the default is the first input's name with `.png`). The luminosity of each spectrum is printed.

`plot_polarization.py` draws a polarized spectrum in three panels: the intensity over the polarization fraction and angle (`--panels fracangle`, the default) or over Q/I and U/I (`--panels qu`). A polarization angle of 0 degrees is polarization parallel to the projected z axis of the domain, ±90 degrees perpendicular to it; see [[Frames and Polarization Conventions]]. `--ffile`, `--fnorm` and `--fcompute` overlay the Feautrier solution of a Thomson atmosphere for the atmosphere tests.

#### Notebook
`analyze_spectra.ipynb` in `vis/python/montecarlo/` makes and plots spectra in one place: its `make_params` and `plot_params` dictionaries mirror the options of `make_spectrum.py` and `plot_spectrum.py`, and it calls the scripts' own `parse_args(argv)`, `make_figure(args)` and `main(args)`, so `--help` on either script documents every entry and a spectrum made in the notebook is the one the script would make. `LISTS` names the list files; `MAKE`, `PLOT` and `SAVE` say whether to bin the lists, plot the spectra on disk and save the figure, so the plotting cells can be re-run without reading the lists again; `SCREEN` takes a function defined in the notebook; `imu`, `iphi` and `labels` choose the angle bins and name the curves. The general description of both notebooks is on [[Photon List Analysis]].

#### Which error to quote
The per-bin errors a spectrum carries (`--yerror`) are sample estimates from the weights, propagated to the derived quantities by formulas that assume independent errors on I, Q and U. They are honest for the intensity where the effective count in a bin is large, but the polarization fraction and angle are ratios of sums over the same photons, and the formula overstates the fraction's error by 1.5 to 2 and says nothing where the polarization is not detected. `--nbatch N` (16 is a reasonable choice) stores the sums of N random batches of photons, and the plotting scripts then take every error from a jackknife over the batches, which holds for ratios, fractions and angles alike and reports the bias of the fraction where P/&sigma; is small; it adds a few percent to the binning. Where a few heavy samples dominate a bin, or a weight window makes copies, the scatter between the intervals of a `nout > 1` run (the per-interval spectra, or `band_luminosity.py`) remains the estimate that needs no assumption.
