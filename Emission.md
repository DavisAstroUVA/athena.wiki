### Photon Initialization

Photons samples are initialized in `MonteCarloBlock::InitializePhoton` function in the problem generator.  The user is responsible for making sure that all relevant variables are initialized for each photon sample.  This usually means the position in physical space (and possibly time), the integers indentifying the initialization cell on the Mesh, statistical weight, energy, and direction.  Photon samples also keep a copy of the absorption and scattering extinction coefficients to be used by the Photon Mover.  If `polarization = true`, stokes vectors are also initialized. Finally, any user variables and the `status` flag (see [[Radiation Transfer]]) should be initialized as well.

The `src/monte_carlo/emission.cpp` file provides functions for assisting with emission.  These include support for drawing photon sample energies from a blackbody and free-free emssivity distributions, as well as functions for distributing photons uniformly within simulation cells in Cartesian and spherical-polar geometries. There are also function for initializing the `emission` array, which computes the number of photons per unit time emitted by each cell within the `MonteCarloBlock`.  Currently only a free-free emission initialization function is provided, but the user has option to enroll their own function in the problem generator.

#### No Emission
The default assumption is `emission = none`. This does not mean that photons will not be emitted but rather that emission will be prescribed within the `MonteCarloBlock::InitializePhoton` function in the problem generator without reference to an `emission` array, since it will not be created.

#### Free-Free Emission
When `emission = freefree` is selected in the `<montecarlo>` block, an `AthenaArray` named `emission` is allocated with the same geometry as the simulation `MeshBlock`.  The values for each cell correspond to the total number of photon samples per unit time generated within the cell.

#### User Emission Array
If the user would prefer another source of distributed emission, they can set `emission = user` in the `<montecarlo>` block.  This will ensure `AthenaArray emission` is allocated.  A function for initializing this array must then be provided in the problem generator and enrolled by calling the `MonteCarlo::EnrollUserEmissionInitialization` function in `MonteCarlo::InitUserMonteCarloData`.

### Using the `emission` array
The `emission` array should return a value that can be used as a statistical weight for the initializing photon samples within that cell.  For the `GetEmissionFreeFree` the `emission` array is set to the number of photons emitted within the cell per unit time multiplied by `kT` -- approximately the angle integrated emissivity multiplied by the cell volume. Note that this scheme must be used in conjunction with the `PhotonEmitFreeFree` function, which modifies the `weight` to convert it to a count.

The function `MonteCarloBlock::SetEmissionCellWeight` sets the initial weight and zone position based on the user's choice for the 'equal_weight' parameter.  In the default (`false`) photon samples are given different initial weights but the cells are chosen randomly with equal probability.  In the case that `equal_weight` is set to `true`, the weights are set to be nearly equal, but the initial cells are chosen with a probability based on their emissivity.

#### Using `PhotonEmitFreeFree`
If `emission == freefree` is selected, the `emission` array only provides the overall emission rate for initial cell.  In order to complete the initialization the `energy` and `weight` of the `Photon` one must call `PhotonEmitFreeFree`.  This function takes pointers to the `MonteCarloBlock` and `Photon` class as arguments, along with `Real` variables corresponding to the minimum and maximum energies from which to draw samples. These variables must be the natural logarithm of energies computed in units of ergs. An example would be:
```
  PhotonEmitFreeFree(this,pphot,logemin,logemax,ip);
```
`this` is a pointer to the `MonteCarloBlock` in which the `Photon` pointed to by `pphot` is being initialized. The variables `logemin` and `logemax` can be set explicitly in the problem generator, but it is convenient to read them in from the problem block in the input file. This could be accomplished by adding an anonymous namespace to the problem generator:
```
namespace {
  // Global variables
  Real logemin, logemax;
}
```
and then reading the variables in `InitUserMonteCarloData`:
```
  Real everg = 1.6021772e-12;
  logemin = log(everg*pin->GetReal("problem", "emin"));
  logemax = log(everg*pin->GetReal("problem", "emax"));
```
where it is assumed the energies will be provided in units of eV in the `<problem>` block. See `src/pgen/mctest.cpp` for an example.

One could, in principle, sample free-free emissivity (by number) distribution over this fixed energy range, but we instead sample the photon energies uniformly in the log and then set the statistical weight to a smaller value to account for the relatively fewer photons emitted at higher energies.  The logic for this choice is that for many applications, one is principally interested in generating spectra with good signal to noise over a range energies and increasing the number of samples drawn at higher energies improves statistics in the spectra at higher energies.  The potential downside is that variables that are computed as integrals over the radiation field (e.g. the radiation energy density within cells) may have higher variance due to the disparate weights. Testing with an earlier version of the code demonstrated that the current implementation generally provides better results for `Spectrum` outputs while providing adequate estimates of cell averaged radiation variables.