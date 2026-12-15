### Scattering
The Monte Carlo module supports several scattering processes: electron scattering in the Thomson and Compton limits, resonance line scattering, isotropic scattering, and dust scattering. Scattering is specified in the `<montecarlo>` block (see [[The Input File]]). The options are:
* `none` : photons will not be scattered
* `isotropic` : coherent isotropic scattering
* `thomson` : electron scattering in the coherent, non-relativistic Thomson limit
* `compton` : electron scattering in the incoherent, Compton limit
* `resonance` : resonance line scattering
* `dust` : dust scattering with a gray opacity and albedo
* `user` : user scattering function will be provided in the problem generator

The electron scattering options `thomson` and `compton` have polarized and unpolarized versions, selected by `polarized` in the `<montecarlo>` block. Each scattering process has a corresponding opacity function that is set with it (see [[Opacity]]). Isotropic scattering uses the Thomson opacity, since it is included for code comparison and testing. The scattering functions are in `src/monte_carlo/scattering.cpp` and the opacity functions in `src/monte_carlo/opacity.cpp`.

Scattering is evaluated in the comoving frame of the gas when `boosts = true`, so the energy of a coherently scattered photon changes in the lab frame by the Doppler shift between the incoming and outgoing directions.

#### Thomson scattering
In the non-relativistic limit, electron scattering is coherent: the photon energy does not change in the comoving frame. In the unpolarized case the scattering angle <var>&Theta;</var> is drawn with probability proportional to 1+cos<sup>2</sup><var>&Theta;</var>. When `polarized = linear` the probability depends on <var>&Theta;</var> and on the Stokes parameters of the incoming photon, as described in Chandrasekhar (1960); the Stokes parameters are referenced to the meridian plane of the photon direction and the global axis, see [[Frames and Polarization Conventions]].

#### Compton scattering
In the Compton limit the photon energy changes by the transfer to the scattering electron. The electrons have a Maxwell-Boltzmann distribution of velocities and the Lorentz transformation to and from the electron rest frame is accounted for, in addition to any boost to and from the comoving frame. The methods follow Pozdnyakov, Sobol & Sunyaev (1983); the polarized case follows Davis et al. (2009), with the typos of that appendix corrected. The Klein-Nishina cross-section with thermal electrons is tabulated at start-up or read from `comptontable.out` (see [[Opacity]]). Where many Compton scatterings happen within one optically thick cell, the random-walk acceleration can replace them by one step with the energy change drawn from the Kompaneets Green's function (see [[Random Walk Acceleration]]).

#### Resonant line scattering
Resonant line scattering currently assumes the Lyman <var>&alpha;</var> transition of hydrogen, although it could be modified for other lines. As with Compton scattering it is incoherent: a scattering atom is drawn from the Maxwell-Boltzmann distribution weighted by the line profile, a new direction is drawn from the dipole phase function, and the photon energy is updated. The atom's velocity along the photon comes from the ratio-of-uniforms scheme of Seon & Kim (2020) by default or, with `upar_sampler = zheng` in `<montecarlo>`, from the rejection scheme of Zheng & Miralda-Escudé (2002) that earlier runs used; both are exact, and the first costs one to four draws per scattering at every frequency where the second costs 1.5/|x| draws in the wing and tens of thousands at the edge of the Doppler core, so a deep line runs faster under it (14 percent on a slab at 10 K, more at 10⁴ K). The two give statistically identical results from different random sequences, so a run is bitwise reproducible only under the sampler it was made with. Polarized scattering is not supported for resonance lines. A run with resonant scattering spends most of its time on the few photons that scatter the most; `scattering_histogram.py` (see [[Photon List Analysis]]) shows the distribution of scattering counts, and `checkscat` warns about outliers.

#### Dust scattering
`scattering = dust` scatters with a gray dust opacity and a Henyey-Greenstein-type phase function; the dust test problem (`mc_dust`) sets the parameters.

#### User defined scattering
If `scattering = user`, the code expects two functions from the problem generator: one to perform the scattering and one for the scattering opacity, enrolled in `MonteCarlo::InitUserMonteCarloData` by `MonteCarlo::EnrollUserScatteringFunction` and `MonteCarlo::EnrollUserOpacityFunction`. The scattering function is called on a range of photons, from index `ips` to `ipe`, of the block's photon arrays; the opacity function on one photon:
```
void MyScatteringFunction(MonteCarloBlock *pmcb, Photon *pphot, int ips, int ipe);
Real MyScatteringOpacity(MonteCarloBlock *pmcb, Photon *pphot, int ip);
```
In `MonteCarlo::InitUserMonteCarloData` one calls
```
EnrollUserScatteringFunction(MyScatteringFunction);
EnrollUserOpacityFunction(MyScatteringOpacity,false);
```
The `false` in the second argument of `EnrollUserOpacityFunction` sets the scattering opacity rather than the absorption opacity.

#### What a scattering updates
After every scattering the photon's opacities are re-evaluated for its new direction and energy, its scattering count is incremented, and, with the two-band table opacities, its band is redrawn (see [[Table Opacities]]). The scattering mean intensity per frequency bin is accumulated in the cells for the `mcscat` output (see [[Outputs]]).
