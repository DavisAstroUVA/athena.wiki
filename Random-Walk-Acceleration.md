### Random Walk Acceleration
When the scattering mean free path is short compared with the cell size, a photon's random walk through one cell takes many scatterings, and in a scattering-dominated medium that is where the cost of a run goes. The modified random walk replaces the walk through a cell by one step: the photon is moved to the point where the diffusion solution of the cell says it would be after a chosen time, or to the face through which it would have left, with its energy and weight updated for the scatterings the step stands for (Fleck & Canfield 1984; Min et al. 2009). The step never leaves the cell, so the saving is the scatterings a photon makes inside one cell, and a run gains where its cells are many mean free paths thick and nothing where they are not.

It works under the Cartesian, spherical polar and general pushers, in flat and curved spacetime, which is its reason to exist beside the lattice of [[Discrete Diffusion]]: the lattice reaches cells of a few mean free paths and hops across cells, but does not yet run under the general pusher. Use the random walk for a Kerr-Schild run or any run on the general pusher; elsewhere the lattice is the better choice. The two do not combine (an input file that enables both stops at start-up), and neither accelerates a resonance line with the random walk: `enable` with `scattering = resonance` is refused, and a line is accelerated by the frequency lattice (`<ddmc> line = lya`).

#### Turning it on
Everything is in the `<randomwalk>` block:
```
<randomwalk>
enable       = true
tau          = 20
face_tau     = 5
report       = true
kgreens_file = kgreens_table_ff.bin     # Compton only
```
Nothing else in the input file changes; the lists, moments and source terms are the same outputs as without it. Under the general pusher keep `varystep = true` (the step needs it on large cells) and see the note on `stepsize` below.

#### Keys
| key | default | what it does and what changing it changes |
|---|---|---|
| `enable` | false | turn the step on |
| `tau` | 20 | a photon steps when its cell's optical half-width is at least this (`domain = cell`), or when it is at least this far from every face (`domain = sphere`). Lower it and thinner cells step, with the diffusion solution of a box only a few mean free paths across becoming a poorer description of the walk; the verification used the default on cells 15 to 100 deep. Raise it and fewer cells qualify |
| `face_tau` | 5 | cell domain: a photon closer than this to a face scatters normally. This is where the diffusion description is weakest, since diffusion lets a photon reach a face sooner than a real photon a few mean free paths away can: with the threshold at 2 the escape paths of the Compton sphere came out 3 to 4 percent short (and under Compton the escaping energy with them, since the energy change grows with the path), at 5 they agree with the analog run, while the step replaced 61 and 45 percent of the scatterings. Lower it for more saving at that cost |
| `domain` | `cell` | the diffusion domain: the cell itself as a box with absorbing walls (a photon near a face steps out through it), or `sphere`, the largest sphere about the photon inside the cell, the construction of the references, which leaves a dead zone within `tau` of every face where photons scatter normally. Keep `cell` |
| `pmax` | 0 | cap the step's time budget where the box survival has fallen to this; 0 is no cap. A cap shortens the steps and costs more of them, for a photon that is less likely to have left; it is there for comparison and is not needed |
| `kgreens_file` | none | the Kompaneets quantile table, required with `scattering = compton`; also read by the lattice of [[Discrete Diffusion]], from either block |
| `report` | false | print the steps taken, the scatterings they stood for and the declines by reason after each transport, and a histogram of the analog scatterings by the optical half-width of their cell |

#### What to expect
A step is a fixed-time step: a comoving time budget is chosen first, from the time the photon has left in the cycle, the room the advection of a moving medium leaves, and `pmax`; the photon is then either placed on the face it reached before the budget ran out, with a new isotropic direction, or at a point inside the cell from the fixed-time solution. With coherent scattering the energy is unchanged and the weight carries the gray absorption over the path; with `scattering = compton` the final energy and the free-free survival come from the Kompaneets Green's function of the table. The path-length moment estimator receives the whole path at the mean energy.

The saving is set by how many of a run's scatterings fall in cells thick enough to step in, which the histogram of `report = true` shows directly (it bins the analog scatterings that remain by their cell's optical half-width at the photon's energy); it can be run without `enable` to measure an input file before accelerating it. On the hard X-ray binary mesh most scatterings fall in cells of one to sixteen mean free paths, too thin for a step, so there the random walk is a correctness result and not a saving; a step over a region of several cells is the extension that would change that and is not built. Each attempt under the general pusher costs a tetrad and two transforms, so on a mesh where most attempts are declined the accelerated run can be slower than the analog one.

A step is declined, and the photon scatters normally, where the method's assumptions fail: under Compton where the electron temperature exceeds 0.03 of the electron rest mass, where the photon's energy times that temperature exceeds 0.05 (outside the table), or where absorption is strong for the table; and in two-band table-opacity runs. A problem generator keeps the step out of cells that are not the uniform medium the box assumes with `MonteCarloBlock::accel_mask` (`mc_sphere_isoth` excludes the cells its escape surface cuts).

#### Validity
* **Static, flat space**: the step reproduces the analog run's escapers, spectra and escape paths within the sampling scale on the uniform Compton sphere, with either domain and either pusher.
* **A moving medium** (`boosts = true`, flat space): the walk is done in the comoving frame with the box shrunk on the downstream side by the advection the budget allows, and the lab moments are those of an isotropic comoving field; verified against the analog run at a flow of 0.1 c. Velocity gradients within a cell are not represented.
* **The general pusher**: the frame is the normal observer's tetrad at the photon, the cell's edges projected into it make the box, and curvature within the cell is neglected; the step stops at cell faces. The transport under the general pusher keeps a first-order dependence on `stepsize` with or without the step, about 2.5 percent in the escaping fraction between `stepsize = 0.1` and the zero-step limit on the X-ray binary; use 0.05 where a percent matters.
* **Compton**: the table covers electron temperatures up to 0.03 and photon energies up to 0.05 over the temperature; outside it the step declines rather than extrapolates. On the Compton sphere the accelerated spectra agree with the analog ones to the sampling scale and with the Kompaneets theory in the mean energy, with and without free-free absorption; on the X-ray binary the bands agree with the analog run within the scatter between output intervals.

#### The Kompaneets table
`kgreens_file` is a flat binary written by `kgreens_export.py` from the output of `kompaneets_greens.py` (both in `vis/python/montecarlo`; `python kompaneets_greens.py [--absorption --nproc 8] --out TABLE.npz`, then `kgreens_export.py` to the binary; the format is in `doc/monte_carlo/kompaneets/KGREENS_TABLE_FORMAT.md`). The table with `--absorption` carries the free-free survival as well and is the one to use with `absorption = freefree`; one table serves every run, since it is in the dimensionless variables of the Kompaneets equation.

#### The report
With `report = true` each transport prints the steps taken, the scatterings their paths stood for (their ratio to the analog scatterings of the run is the saving), and the declines by reason (no frame, which is a photon inside a horizon; too thin, once the comoving extinction and the advection room are known; outside the Kompaneets table; no time budget left; other), followed by the histogram. A photon within `face_tau` of a face is not an attempt and is not counted.

#### Further reading
The formulation, the Green's functions and the verification are in the [random-walk guide](pdf/mrw_guide.pdf) and, for the Compton Green's function, in `doc/monte_carlo/kompaneets/` in the repository; the checks are on the [[Tests]] page.
