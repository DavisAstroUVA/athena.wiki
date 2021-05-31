### Scattering
The Athena++ Monte Carlo module currently supports multiple types of scattering processes, including electron scattering in the Thomson and Compton limits, as well as resonance line scattering.  An implementation of dust scattering also exists but it not yet included in the development repository.  Scattering is specified in the `<montecarlo>` block (see [[The-Input-File]]). The options include:
* `none` : photons will not be scattered
* `isotropic` : coherent isotropic scattering
* `thomson` : electron scattering in coherent, non-relativistic Thomson limit
* `compton` : electron scattering in incoherent, Compton limit
* `resonance` : resonance line scattering
* `user` : user scattering function will be provided in problem generator

Electron scattering options `thomson` and `compton` include both polarized and unpolarized options which are automatically set by the choice of `polarized` in the `<montecarlo>` block.  In addition to setting the scattering function, each scattering process has a corresponding opacity function that is also automatically set (see [[Opacity]]).  

Note that isotropic scattering currently utilizes the same opacity function as Thomson scattering. This is because isotropic scattering is predominantly included for code comparison and testing purposes.  The functions implementing different types of scattering are found in the `src/monte_carlo/scattering.cpp` file while function implementing scattering opacity functions are found in `src/monte_carlo/opacity.cpp`.

#### Thomson Scattering
In the non-relativistic limit, electron scattering is non-relativistic and coherent, meaning that the photon sample energy does not change before and after scattering (although it may change in the Eulerian frame if `boosts = true` is selected).  In the unpolarized case, scattering angle <var>&Theta;</var> is drawn with a probabiltiy proportional to 1+cos<sup>2</sup><var>&Theta;</var>.

When `polarization = true` the probability of scattering depends on both <var>&Theta;</var> and initial stokes vector of the photon sample, as described in Chandrasekhar (1960). (See also Rybicki & Lightman, 1979.)

#### Compton Scattering
In the relativistic Compton scattering limit, the photon energy can change due to energy transfer to the scattering electron.  Furthermore, the electrons are assumed to have Maxwell-Boltzmann distribution of velocities and the Lorentz transformation to and from the electon rest frame must be accounted for (in addition to any boosts to and from the comoving frame).  The methods implemented in Athena++ closely follow the methods described in Pozdnyakov, Sobol, and Syunyaev (1983).

When `polarization = true`, we use the methods described in Davis et al. (2009) although note that there are several typos in the appendix.

#### Resonant Line scattering
An implementation of resonant line scattering is also provided.  Currently, the implementation assumes values corresponding to the Lyman <var>&alpha;</var> transition of Hydrogen, although this could be easily modified to model other lines if desired.  As with Compton scattering, resonance line scattering is incoherent.  Before scattering is performed, a scattering atom must be drawn from a Maxwell-Boltzmann distribution, using the method described in Zheng & Miralda-Escude (2002). Once athe atom velocity is determined, a new direction is drawn according to the dipole phase function (equivalent to upolairzed Thomson case above) and the photon sample energy is updated accordingly.

Polarized scattering is not yet supported for resonance lines.

#### User Defined Scattering
If `scattering = user` in the `<montecarlo>` block, then the code will expect the user to providee two functions: one to perform the scattering and a second to provide the scattering opacity.  These are enrolled in `MonteCarlo::InitUserMonteCarloData` by calling `MonteCarlo::EnrollUserScatteringFunction` and `MonteCarlo::EnrollUserOpacityFunction`.  For example assume one has declared two functions in the problem generator:
```
void MyScatteringFunction(MonteCarloBlock *pmcb, Photon *pphot);
Real MyScatteringOpacity(MonteCarloBlock *pmcb, Photon *pphot);
```
In `MonteCarlo::InitUserMonteCarloData` one calls
```
EnrollUserScatteringFunction(MyScatteringFunction);
EnrollUserOpacityFunction(MyScatteringOpacity,false);
```
Note that `false` in the second argument of `EnrollUserOpacityFunction` sets the scattering opacity (rather than absorption opacity).  Both functions must take pointers to `MonteCarloBlock` and `Photon` as their arguments.  The scattering function must return `void` and the opacity function must return `Real`.