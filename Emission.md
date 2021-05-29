### Photon Initialization

Photons samples are initialized in `MonteCarloBlock::InitializePhoton` function in the problem generator.  The user is responsible for making sure that all relevant variables are initialized for each photon sample.  This usually means the position in physical space (and possibly time), the integers indentifying the initialization cell on the Mesh, statistical weight, energy, and direction.  Photon samples also keep a copy of the absorption and scattering extinction coefficients to be used by the Photon Mover.  If `polarization = true`, stokes vectors are also initialized. Finally, any user variables and the `status` flag (see [[Radiation Transfer]]) should be initialized as well.

The `emission.cpp` file provides functions for assisting with emission.  These include support for drawing photon sample energies from a blackbody and free-free emssivity distributions, as well as functions for distributing photons uniformly within simulation cells in Cartesian and Spherical Polar geometries. There are also function for initializing the `emission` array, which computes the number of photons per unit time emitted by each cell within the `MonteCarloBlock`.  Currently only a free-free emission initialization function is provided, but the user has option to enroll their own function in the problem generator.

#### No Emission
The default assumption is `emission = `none`. This does not mean that photons will not be emitted but rather that emission will be prescribed within the `MonteCarloBlock::InitializePhoton` function in the problem generator without reference to an `emission` `AthenaArray`, since it will not be created.

#### Free-Free Emission
When `emission = freefree` is selected in the `<montecarlo>` block, and `AthenaArray` named `emission` is generated with the same geometry as the simulation Mesh.  The values for each cell correspond to the total number of photon samples per unit time generated within the cell.

#### User Emission Array
If the user would prefer another source of distributed emission, they can set `emission = user` in the `<montecarlo>` block.  This will ensure `AthenaArray emission` is created.  A function for initializing this array must then be provided in the problem generator and enrolled by calling the `MonteCarlo::EnrollUserEmissionInitialization` function in the `MonteCarlo::InitUserMonteCarloData` function.

### Using the `emission` array
The `emission` array should return a statistical weight for the photon sample based on the zone in which it is initialized.  For the standard free-free emission implementation, this statstical weight is the number of photons emitted within the cell per unit time. It is, effectively, the emissivity divided by photon energy multiplied by the cell volume.

For most applications we find it simplest to randomly select the initial simulation cell and then give then set the photon statistical weight based on this array.  This could be accomplished by adding the following lines of code to `MonteCarloBlock::InitializePhoton`:
```
  Real nx1 = static_cast<Real>(ie-is+1);
  Real nx2 = static_cast<Real>(je-js+1);
  Real nx3 = static_cast<Real>(ke-ks+1);

  pphot->i1 = static_cast<int>(pran->uniform()*nx1)+is;
  pphot->i2 = static_cast<int>(pran->uniform()*nx2)+js;
  pphot->i3 = static_cast<int>(pran->uniform()*nx3)+ks;

  pphot->eweight = emission(pphot->i3,pphot->i2,pphot->i1);
```
The `pran->uniform` function returns a pseudorandom number between 0 and 1.