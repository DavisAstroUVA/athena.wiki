### Opacity
There are two types of opacity in the code, corresponding to absorption and scattering. Both are set in the input file via the `absorption` and `scattering` parameters of the `<montecarlo>` block (see [[The Input File]]). Further information about how these opacities are used can be found in [[Radiation Transfer]] and [[Transport]].

#### Opacity functions
Opacities are implemented via opacity functions for each specific process, set to the function pointers `AbsorptionOpacity` and `ScatteringOpacity` at initialization. These functions have access to the temperatures, densities and number densities defined in the `MonteCarloBlock` as well as all photon sample properties. The variables returned by these functions are the absorption extinction coefficient <var>&alpha;</var> and the scattering extinction coefficient <var>&sigma;</var>. These have units of cm<sup>-1</sup> and are the inverse of the mean free path due to absorption and scattering, respectively: the opacities <var>&kappa;</var> multiplied by the gas density <var>&rho;</var>. They are evaluated in the comoving frame of the cell when `boosts = true`.

#### Number densities
The electron and ion densities of a cell, `species(0)` and `species(1)`, are set once per transport from the density by `MonteCarloBlock::DefaultNumberDensity`: a fully ionized mixture of hydrogen and helium with `<problem> heabund` helium nuclei per hydrogen nucleus (default `0.09`), which also sets the gas constant used to invert pressure and density into temperature. With a tabulated opacity and `<opacitytable> table_ne = true` the electron density comes instead from the table's free electrons per atom, so that scattering follows the ionization state (see [[Table Opacities]]). A problem generator can enroll its own number-density function with `EnrollUserGetNumberDensity`; the function can call `DefaultNumberDensity` and then modify the species it wants to, which is how `mc_readhdf_gr` zeroes the matter in cells above a temperature cut and inside the horizon. For resonance scattering the default assumes neutral hydrogen.

#### Electron scattering opacity
Electron scattering opacity is computed from the Thomson cross-section: in the Thomson limit <var>&sigma;</var> = <var>&sigma;</var><sub>T</sub> n<sub>e</sub>.

In the Compton limit, the frequency dependence of the Klein-Nishina cross-section and the thermal motion of the electrons are accounted for. The implementation follows Dolence et al. (2009) and generates a lookup table in electron temperature and photon energy at the start of the calculation. For short calculations building the table can be the dominant cost, so there is an option to read it from the file `comptontable.out` by setting `comptonio = 0` in the `<montecarlo>` block. The default `comptonio = 1` generates the table without reading or writing it, and `comptonio = 2` generates it and writes `comptontable.out` for future use.

#### Resonance line opacity
Resonance line opacity is determined by the oscillator strength of the transition, the number density of scatterers and the Voigt cross-section for a given damping constant. Currently the oscillator strength and damping constant correspond to Lyman <var>&alpha;</var>, and the number density of hydrogen is computed from the density assuming neutral atomic hydrogen.

#### Dust opacity
`scattering = dust` and `absorption = dust` give a grey dust opacity per gram with an albedo, for the dust test problems; the parameters are set in the problem generator.

#### Free-free absorption opacity
Free-free absorption opacity is computed from the formulas in Rybicki & Lightman (1979), section 5.3, with the electron and ion densities of the cell and a Gaunt factor of 1. The part of the coefficient that does not depend on frequency is computed once per cell per transport (`ComputeFreeFreePrefactor`), which matters under the general pusher where the opacity is evaluated at every step.

#### Tabulated opacity
`absorption = table` reads the absorption from a multigroup opacity table (Planck group means on a grid of temperature and density), optionally split into a high and a low band per group that reproduce both the Planck and the Rosseland mean; see [[Table Opacities]].

#### User absorption opacity
If `absorption = user` in the `<montecarlo>` block, the code expects the user to provide a function for the absorption opacity, enrolled in `MonteCarlo::InitUserMonteCarloData` by calling `MonteCarlo::EnrollUserOpacityFunction`. For example, with the following function declared in the problem generator:
```
Real MyAbsorptionOpacity(MonteCarloBlock *pmcb, Photon *pphot, int ip);
```
one calls
```
EnrollUserOpacityFunction(MyAbsorptionOpacity,true);
```
The `true` in the second argument sets the absorption opacity rather than the scattering opacity. The function takes pointers to the `MonteCarloBlock` and the `Photon` arrays and the index of the photon, and returns a `Real`. The snapshot readers `mc_readhdf` and `mc_readhdf_gr` no longer accept `user` opacities: their tables are the module's (`table`).
