### Discrete Diffusion

Discrete diffusion Monte Carlo (DDMC) accelerates transport through optically thick cells. A photon inside a cell that is many mean free paths thick becomes a *walker*: it has no direction and no position within the cell, waits in the cell for a time set by the cell's leakage rates, and then moves to a neighbouring thick cell or re-emerges as an ordinary photon at the cell's face. One such dwell costs about as much as one scattering and stands for of order τ²/3 of them, τ the cell's optical depth, so the saving is large where cells are thick and nothing where they are not. Transport photons are converted into walkers when they scatter inside a thick cell or reach its face, with the probabilities of the diffusion-limit boundary condition, so the method is exact in the limit of thick cells and first order in the cell size at the interface. It follows Densmore et al. (2007) and, for the resonance line, Smith et al. (2018).

It runs with `scattering = thomson`, `isotropic` or `compton` (grey leakage, the Compton energy exchange over a dwell from the Kompaneets Green's function) and, as the frequency lattice described below, with Lyman alpha scattering (`scattering = resonance` or the hot Jupiter's `user`). Absorption of any kind acts over each dwell. The medium may be at rest or moving (`boosts = true`), in flat space, on the Cartesian and spherical polar pushers; the general pusher and curved spacetime are not yet supported, and an input file that sets `general_pusher = true` with `enable = true` is refused. It does not combine with the random walk of [[Random Walk Acceleration]], which it replaces.

#### Turning it on

Everything is in the `<ddmc>` block. A grey Compton run:
```
<ddmc>
enable       = true
tau          = 3
report       = true
kgreens_file = kgreens_table_ff.bin
```
A Lyman alpha run:
```
<ddmc>
enable     = true
tau        = 3
line       = lya
line_temp  = 8000.
report     = true
```
Nothing else in the input file changes. The photon lists, the moment and source-term outputs and the restart files are the same as without the lattice.

#### Keys

| key | default | what it does and what changing it changes |
|---|---|---|
| `enable` | `false` | turn the lattice on |
| `tau` | 3 | a cell is a diffusion cell when its optical depth across its smallest width is at least this. Lower it and more cells join the lattice, up to the floor of 2 below which the conversion probability at a face is no longer a probability and the input file is refused; raise it and the lattice retreats to the thickest cells, with less saving and a slightly cleaner interface. 3 is the tested default and there has been no accuracy gain above it |
| `emergence` | `asymptotic` | the direction a walker takes when it re-emerges through a spatial face: the emergent distribution of the diffusion limit, or `isotropic`, the choice of the original papers. The default is right for emission seen from outside a thick region; the two differ only in the first-layer emergent intensity |
| `report` | `false` | print the lattice's counters after each transport and a histogram of the analog scatterings that remain, by the optical depth of the cell they happen in (see The report). With `enable = false` it still builds the lattice's mask and prints what it would hold, which is how to find out what a run would gain before turning it on, and the only way under the general pusher |
| `kgreens_file` | none | the Kompaneets quantile table, required with `scattering = compton`; the same file as the random walk's, read from this block or from `<randomwalk>` |
| `line` | `none` | `lya` for the frequency lattice of the Lyman alpha line, with the module's line constants and `species(0)` as the neutral hydrogen density; needs `enable` or `report` |
| `line_temp` | none | required with `line = lya`: the temperature whose Doppler width is the unit of the frequency grid. Choose a temperature typical of the region the lattice will hold; cells hotter or cooler see the same grid through their own Doppler width, and the core-visit table built at start-up (or read from `visit_file`) covers temperatures from a sixth of it to 25 times it (beyond that range the end values are used) |
| `core_width` | 3.3 | the half-width of the central bin, in units of `line_temp`'s Doppler width; the edge of the Doppler core at the damping parameters of Lyman alpha. A narrower core buys little (see The frequency lattice) |
| `core_min` | 2 | the narrowest core node a cell may hold, in the cell's own Doppler widths. A cell thin at the core bin's edge but thick at the line centre holds the part of the core at which it is thick (see The frequency lattice); below this width a kinetic core visit is too short (about 260 scatterings at 2, 40 at 1.5) for the dwell to be worth its bookkeeping, and the cell stays a transport cell. Raise it to keep the lattice out of marginal cells |
| `visit_file` | none | where the core-visit table is kept. The table (the length of a kinetic core visit and the frequency it leaves at, over the core width and the temperature) takes several minutes to build at start-up; with this key it is written after the first build and read back by every later run with the same `line_temp`, `core_width` and `core_min`, so an input file that is run repeatedly pays it once. A file whose header does not match is rebuilt and overwritten |
| `dx` | 1 | the width of the wing bins. Wider bins are cheaper (fewer frequency hops) and the escaping spectrum of a static medium does not depend on them, but the time a photon spends near the line centre does: a run whose transit time matters (a coupled photoionization, a time-dependent problem) should keep `dx` of order 1 |
| `xmax` | 40 | the grid spans at least |x| ≤ `xmax`; set it beyond the frequencies at which photons escape, about 2.5 (aτ₀)^(1/3) for a static medium of line-centre depth τ₀, plus the velocity range of a moving one |

#### What to expect

Which cells join the lattice is decided from the fluid at every transport: a cell's optical depth across its smallest width against `tau`, so a cell thick in two directions and thin in the third stays a transport cell, as do the cells a problem generator excludes through `accel_mask` (the same mask the random walk uses). Under Compton a cell hotter than θ = kT/m_ec² of 0.03 is a transport cell, since the Kompaneets description fails there. The saving of a run is the fraction of its analog scatterings that fall in diffusion cells, which the histogram of `report = true` shows directly; a run with `enable = false` and `report = true` prints the same histogram and the cell count, so the gain can be measured before it is used.

A walker loses what a photon inside a thick cell cannot carry out anyway: its direction, its polarization (it emerges unpolarized) and its position within the cell. In the outputs this shows as follows. The photon lists are unchanged in form; a walker's scattering count `nscp` counts the scatterings its dwells stood for, saturating at the column's limit. In the moments a diffusion cell's energy density comes from the time walkers spend in it, its pressure is isotropic (the diffusion closure, so the off-diagonal pressure is zero there), and its flux and radiation force come from the energy walkers carry through its faces, which is the discrete flux of the diffusion equation, and a photon converting at the start of a flight adds its move to the cell's centre to the flux, so that the flux is conservative. Measured on the Lyman alpha slab against an analog run, the force in diffusion cells is right to the analog run's precision with correct error arrays, and its per-cell errors are smaller than the analog ones; the estimator is noisier only where absorption dominates scattering. The source terms carry the energy exchange and the absorption of each dwell as they carry a photon's.

Faces to a mesh boundary of any kind (periodic ones included) and faces to a block at another refinement level are boundary faces of the lattice: a walker emerges through them as a photon and the boundary function acts on it as usual, and a photon converts again on the far side if the cell there is thick. A run with many periodic crossings or many level jumps inside its thick region pays a reconversion at each. Block faces at the same level are ordinary hops.

#### The frequency lattice

With `line = lya` the lattice has a second axis. The frequencies are one grid of comoving frequencies for the whole mesh, x = (ν − ν₀)/Δν_D in the Doppler width of `line_temp`: a core bin of half-width `core_width` and wing bins of width `dx` out to `xmax`. A node is a cell and a bin together, and a cell's nodes are the band of bins about the line centre over which the cell is thick: a wing bin is a node when the cell's optical depth at the bin's mean extinction reaches `tau`. The core bin is a node of a cell over the part of the core at which the cell is thick: the whole bin where the cell is thick at |x| = `core_width`, and otherwise the band |x| < x_c at whose edge the cell's optical depth is `tau`, provided that band is at least `core_min` of the cell's own Doppler widths wide. Each cell has its own core edge. A walker on a node diffuses in space with its bin's extinction and in frequency between neighbouring bins; it leaves the lattice in frequency when it leaks into a bin that is not a node of its cell, re-emerging as a photon at that bin's edge with an isotropic direction, and it leaves in space through a face to a cell that is not a node at its frequency. A transport photon joins the lattice in frequency by scattering: when the kernel carries it into a node of its cell it is converted, with a probability set by the bin width that keeps the two sides of the edge in balance. A photon in a core node is held for the number of scatterings a kinetic visit to a core of that width lasts and leaves at the frequency such a visit ends at, both tabulated at start-up over the core width and the temperature (the table of `visit_file`); the setup line prints the visit length of the full core at `line_temp`.

What this means for a run:

* The lattice pays where cells are thick at the frequencies photons escape at. The band of nodes narrows as cells shrink (its edge scales as the square root of the cell's line-centre depth) while the escape frequencies do not move, so on a fine mesh the escape happens in thin bins by analog transport and the cost returns. The condition is on `tau` and the cell size, not on `dx`; refine the bin width at a cell size that keeps the band wide.
* The core is the most valuable node. A cell holds as much of it as it is thick at: at a line-centre depth of `tau` × 10⁴ to 10⁵ across the cell the whole bin (the Voigt profile at |x| = 3.3 is about 10⁻⁴ to 10⁻⁵ of its centre at Lyman alpha's damping parameters), at a depth of `tau` × 100 the band |x| < 2.1, at `tau` × 10 nothing (the band would be narrower than `core_min`). One dwell replaces a kinetic visit of about e^(x_c²) scatterings, 260 at an edge of 2, 3000 at 2.5, 60 000 at 3.3, so a cell a few hundred mean free paths deep at line centre already saves a factor of a hundred on the photons that reach its core. The gain is in the cells that hold photons for the longest.
* The report's histogram is the guide: it bins the analog scatterings that remain by the optical depth of their cell at the photon's own frequency, so it shows whether the work left is in cells the lattice could hold under a different `tau` or `core_width`, or in cells that are thin at those frequencies and beyond the method.
* The escaping spectrum of a static medium is insensitive to `dx`; the time spent near line centre is not, and a wide `dx` next to the core overstates it. Keep `dx` of order 1 where the transit time matters.
* In a moving medium the walker's comoving frequency takes the adiabatic shift of the expansion in the wing bins and not in the core bin, where every scattering draws the frequency afresh; a shift across a bin edge is a crossing. The red/blue asymmetry of an expansion comes out of this, to the lattice's discretization at a flow of about one Doppler width across the region and better at stronger flows.
* A comparison between a lattice run and an analog run of the same input file needs comparable samples; with emission weights that span many decades, as the hot Jupiter's recombination photons do, the effective sample is far below the photon count and two seeds differ as much as the two methods. `mc_hotjupiter` has `lyr_eqwt = true` for this, and refuses its `core_skip` with the lattice, since the lattice does that job.

#### A moving medium

With `boosts = true` the lattice works in the comoving frame of each cell. A walker is carried along with its cell's fluid during a dwell, at the velocity interpolated across the cell, and crosses the face the drift reaches when it reaches it: into another diffusion cell as a walker, through any other face as a photon leaving isotropically outward. Over a dwell its energy loses the work done on an expanding fluid, exp(−c t ∇·β/3), and it keeps its comoving energy at a hop. The conversion of a photon at the face of a diffusion cell is decided in that cell's frame. The treatment is first order in the velocity change across a cell: accurate to a few percent in the escaping energy for β up to 0.1 and in the escape times for β up to 0.3, with an expansion at β = 0.3 coming out noticeably cold.

#### Dynamic runs, restarts and load balancing

Walkers are photons with one more integer column, registered only when `enable` is set, so they are carried by the block exchange, the restart record and the load balancer's payload like any photon; the lattice itself (which cells are diffusion cells, their rates and bin extinctions) is rebuilt from the fluid at every transport and after every redistribution or restart, so nothing has to be carried. In a dynamic run a walker whose dwell would outlast the cycle's time budget stops in its cell and resumes next cycle, as a photon does.

#### Problem generators

A generator excludes cells through `accel_mask`, filled over the ghost cells so that neighbouring blocks agree (`mc_sphere_isoth` excludes the cells its escape surface cuts). A photon emitted inside a diffusion cell flies its first flight before it can convert, so emission from the top layer of a thick region keeps the position it was born at. A generator's `UserWorkInMove` hook is called after every dwell as after every flight, with the walker at its cell's centre (or where the drift has carried it) and no direction, so a hook that reads or changes a photon's direction or frequency must leave walkers alone; `mc_hotjupiter` refuses `core_skip` with the lattice for this reason.

#### The report

With `report = true` each transport prints one line: the number of diffusion cells (and how many touch a refinement jump), with `line = lya` the number of nodes and bins, then the number of cells whose core node ends inside the core bin and their mean edge in units of `line_temp`'s Doppler width; the dwells and the scatterings they stood for; the hops, the advective crossings and those through block faces; the conversions at faces and at the start of a flight, the photons returned at faces, the walkers emerged (through level jumps, by advection, in frequency), released (a walker whose cell stopped being a diffusion cell), stopped by the budget, and conversion probabilities clamped at 1. The ratio of scatterings stood for to the analog scatterings of the same run is the saving. The histogram that follows bins the remaining analog scatterings by the optical half-width of their cell at the photon's frequency, in powers of two; its upper bins are the work the lattice could still take at a lower `tau` or, under the line, a wider band, and its lower bins the work that is beyond it.

#### Validation

The checks of the lattice are on the [[Tests]] page: the interface-free cube against its exact solution, the Thomson and Compton spheres and the disk atmosphere against their analog runs and gates, the Lyman alpha slab and sphere against the analytic spectra and the analog kernel, in Cartesian and spherical polar coordinates, static and moving, and the hot Jupiter against its analog run. The method, its implementation and the test results are described in a forthcoming paper, with the pitfalls they found.
