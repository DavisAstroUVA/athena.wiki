### Opacity
There are two types of opacity is present in the code, corresponding to absorption and scattering. Both are set in the input file via the `absorption` and `scattering` parameters in the `<montecarlo>` block (see [[The Input File]]).  Further information about how these opacities are used can be found in [[Radiation Transfer]] and [[Transport]].

#### Opacity functions
Opacties are implemented via opacity functions for each specific process .The relevant functions set to a function pointer `AbsorptionOpacity` and `ScatteringOpacity` at initialization. These functions have access to the temperatures and densities defined in the `MonteCarloBlock` as well as all photon sample properties. The variables returned by these functions are absorption extinction coefficient <var>&alpha;</var> and scattering exctintion coefficient <var>&sigma;</var>.  These variables have units of cm<sup>-1</sup> and are essentially the inverse of the mean-free-path due to absorption and scattering, respectively.  In other words, they are the opacities <var>&kappa;</var> multiplied by the gas density <var>&rho;</var>.

#### Electron Scattering Opacity
Electron scattering opacity is computed based on the Thomson cross-section <var>&sigma;</var><sub>T</sub>. In the Thomson limit this is <var>&sigma;</var>= <var>&sigma;</var><sub>T</sub>n<sub>e</sub>, where n<sub>e</sub> is the electron number density. Currently, n<sub>e</sub> is calculated from <var>&rho;</var> assuming completely ionized H and He, with 0.09 abundance of He to H by number.

In the Compton limit, we must account for the frequency dependence using the Klein-Nishina cross-section.  Our implementation follows Dolence et al. (2006) and generates a lookup table at the start of the Monte Carlo calculation.  For short calculations computation of this look up table can be time consuming so there is an option to read the table from a file `comptontable.out` by setting `comptonio = 0` in the `<montecarlo>` input block. The default `comptonio = 1` generates the table without reading or writing while setting `comptonio = 2` will generate the table and write the file `comptontable.out` for future use.

#### Resonance Line Opacity
Resonance line opacity is determined by setting the oscillator strength of the interaction, the number density of scatterers, and computing the Voigt cross-section for a particular choice of damping constant. Currently, the oscillator strength and damping constant correspond to the Lyman <var>&alpha;</var>. values. The number density of H n<sub>H</sub> is computed from the density assuming all gas is neutral atomic H.

#### Free-free absroption Opacity
Free-free absorption opacity is computed using the formulas presented in Rybicki & Lightman (1979), sec.5.3. Currently, the number densities  n<sub>e</sub>, n<sub>H</sub>, n<sub>He</sub> are calculated assuming completely ionized H and He, with 0.09 abundance of He to H by number and the gaunt factor is to 1.

#### User Absorption Opacity
If `absorption = user` in the `<montecarlo>` block, then the code will expect the user to provide a function for the absorption opacity.  This function is enrolled in `MonteCarlo::InitUserMonteCarloData` by calling `MonteCarlo::EnrollUserOpacityFunction`.  For example assume one has declared the following function in the problem generator:
```
Real MyAbsorptionOpacity(MonteCarloBlock *pmcb, Photon *pphot);
```
In `MonteCarlo::InitUserMonteCarloData` one calls
```
EnrollUserOpacityFunction(MyAbsorptionOpacity,true);
```
Note that `true` in the second argument of `EnrollUserOpacityFunction` sets the absorption opacity (rather than scattering opacity).  The function must take pointers to `MonteCarloBlock` and `Photon` as its arguments and must return `Real`.