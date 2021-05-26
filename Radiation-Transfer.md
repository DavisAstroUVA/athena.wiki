### Radiation Transfer

The primary goal of the Monte Carlo module is to compute radiation transfer through simulation domains.  This is achieved by representing the radiation field through a discreet number of photon samples.  These photon packets or superphotons are intended to be statistical samples of the radiation field.  They move through the grid stochastically using pseudorandom numbers.

#### Transport

Transport of photon samples through the grid are handled by the PhotonMover class.  One set of photon movers transports photon samples through grids corresponding to specific coordinate systems. The CartesianMover and SphericalPolarMover are the two examples that operate in flat spacetime with Cartesian and spherical polar coordinates, respectively. A second GeneralMover integrates photons through any coordinate system for which the metric and connection coefficients are provide in the MCCoord class. 

Each transport step proceeds by drawing a distance to the next matter interaction.  Photon samples are then moved to the next interaction point, possibly moving through many cells in the process.  At the end of this move scattering and absorption possibilities are evaluated.  If the photon sample survives, a new interaction length is drawn and this processes repeats until the photon sample is absorbed, destroyed or escapes the simulation domain. See [[Transport]] for further description of the process.

#### Statistical Weights

Each photon sample can be thought of as representing an effective number of photons or (more commonly in the current configuration) photons per unit time in steady state calculations. Not all samples are initialized with the same effective number of photons and the Athena++ Monte Carlo module utilizes weights to achieve this.  Statistical weights are set in InitializePhotons.  Different weighting systems can be applied for different applications and emission mechanisms.  Weight reduction can also be used to model absorption processes as described below.  Implementation of the photon emission is described further in [[Emission]].

#### Matter Interactions

If the photon sample remains in the domain at the end of a photon move step, it will either be scattered or absorbed (or both).  If `scattering = none` in the `<montecarlo>` block then the photon sample will be absorbed.  (If `absorption` is also set to `none` the photon sample will always escape the domain.)  If the photon sample is absorbed, then the statistical weight will be set to zero, the user-provided FinalizePhoton function is called to do any remaining work, and the next photon sample is initialized.

If a scattering function is specified and `absorption = none` then the scattering function is called, an the photon sample properties (e.g. direction, energy, polarization) are updated accordingly, but the statistical weight of the photon will remain unchanged. If both scattering and absorption processes are specified then subsequent behavior depends on how `abs_weight` is set in the input file.  If `abs_weight = true` (the default) the photon sample weight will be multiplied by the ratio <var>&alpha;</var>/(<var>&alpha;</var>+<var>&sigma;</var>), where <var>&alpha;</var> is the absorption extinction coefficient <var>&sigma;</var> is the scattering extinction coefficient. If the statistical weight falls below a total minimum weight, then the photon sample is absorbed and its integration terminated.  If `abs_weight = false`, then as pseudorandom number <var>&xi;</var> will be generated and compared with the same ratio. If <var>&xi;</var>  < <var>&alpha;</var>/(<var>&alpha;</var>+<var>&sigma;</var>), the photon sample will be absorbed and its integration terminated.

Implementation of scattering is described further in [[Scattering]] and implementation scattering and absorption opacity is described in [[Opacity]].

#### Reference Frames

When `boosts = true` in `<montecarlo>` the velocity of the simulation cells are taken into consideration.  In this case photon samples are moved in the Eulerian (lab) or coordinate frame.  The position and layout of simulation cells are specified in these stationary frames. Matter interactions, however, are modeled in the comoving frame.  Transformation to the comoving frame is accomplished through either Lorentz boosts or frame transformations to comoving tetrads. Relativistic Doppler shift and aberration are accounted for in these transformations. After matter interaction is completed, the opacities are recomputed (if necessary). The photon sample and these opacities are transformed back to the Eulerian (or coordinate) frame.  This generally means that photon moving in parallel with the flow will have a smaller opacity and a correspondingly longer mean free path between interaction events.

Lorentz boosts are also applied to the opacities when photon samples move between simulation cells.  Other properties are **not** boosted in this case as the Eulerian/coordinate frame values are not affected by moving between cells of differing velocity.
