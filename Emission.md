### Photon Initialization

Photon samples are initialized in the `MonteCarloBlock::InitializePhoton` function of the problem generator. The user is responsible for making sure that all relevant variables are initialized for each photon sample: the position in physical space (and time), the integers identifying the initial cell, the statistical weight, the energy and the direction. If `polarized` is set, the Stokes parameters are initialized as well, and any user variables and the `status` flag (see [[Radiation Transfer]]).

The `src/monte_carlo/emission.cpp` file provides functions for assisting with emission: drawing photon energies from a blackbody, from the free-free emissivity or from a tabulated multigroup emission spectrum, distributing photons uniformly within simulation cells, and building the `emission` array, which holds the number of photons per unit time emitted by each cell of the `MonteCarloBlock`. The `emission` parameter of the `<montecarlo>` block selects how that array is built.

#### No Emission
The default assumption is `emission = none`. This does not mean that photons will not be emitted but rather that emission will be prescribed within `InitializePhoton` without reference to an `emission` array, since none is created.

#### Free-Free Emission
When `emission = freefree` is selected, an `AthenaArray` named `emission` is allocated with the same geometry as the `MeshBlock`. Each cell's value is the free-free photon emission rate of the cell, and `PhotonEmitFreeFree` draws the photon's energy and sets its weight. The energies are drawn uniformly in the logarithm between the bounds the generator passes, and the weight carries the emissivity at that energy, so that spectra have comparable statistics across the range at the cost of some variance in the moments (see below). The function takes the natural logarithms of the energy bounds in erg:
```
  PhotonEmitFreeFree(this,pphot,logemin,logemax,ip);
```
Most generators read the bounds from the `<problem>` block as `emin` and `emax` in eV, or, with `tnorm = true`, in units of `kT` of the cell, which keeps the window where the emission is at every temperature. The free-free opacity and emissivity use the number densities of the cell, see [[Opacity]].

#### Blackbody Emission
`emission = blackbody` emits a Planck spectrum at the cell temperature, with `PhotonEmitBlackbody` drawing the energy; it is used by the test generators that emit from a surface at a fixed temperature.

#### Table Emission
`emission = table` builds the emission array from a multigroup opacity table (Kirchhoff's law group by group) and `PhotonEmitTable` draws the photon's group and energy; see [[Table Opacities]].

#### Several Emission Types
`emission = multi` with `ntype` emission types lets a generator combine sources, each with its own emission array and sampling; the generator sets up each type. It is rarely used.

#### Emission Geometry
`emission_geometry = volume` (default) emits from cell volumes; `area` emits from a surface, with `emission_face` naming the boundary face (`inner_x1`, `outer_x1`, ...). `initialize_comoving = true` (default) draws the photon's direction and energy in the comoving frame of the cell and transforms them to the lab frame, which is what a thermal emitter in moving gas does.

#### User Emission Array
If the user would prefer another source of distributed emission, `emission = user` allocates the `emission` array and the generator provides a function to fill it, enrolled with `MonteCarlo::EnrollUserEmissionFunction` in `MonteCarlo::InitUserMonteCarloData`.

### Using the `emission` array
The `emission` array holds the photon emission rate of each cell. How samples are allocated to cells and what weight each carries is set by `weights` in the `<montecarlo>` block: `emission` (the default) draws cells uniformly and puts the cell's emission into the weight, `equal` draws cells in proportion to their emission with nearly equal weights, and `biased` draws by emission times an importance. Which is right depends on where the photons that matter come from; see [[Sampling and Weighting]]. The function `MonteCarloBlock::SetEmissionCellWeight` sets the initial weight and cell accordingly.

Sampling energies uniformly in the logarithm, as `PhotonEmitFreeFree` does, gives spectra good signal-to-noise over the whole range but spreads the weights, so quantities that integrate over the radiation field, such as the energy density in a cell, carry more variance than they would with analog sampling. The weighting schemes and the weight window are the tools for controlling that trade-off.
