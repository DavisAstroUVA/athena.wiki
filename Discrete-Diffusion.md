### Discrete Diffusion

Discrete diffusion Monte Carlo (DDMC) replaces the scatterings of a photon inside an optically thick cell by a random walk on the mesh: a photon in such a cell becomes a *walker* that sits at the centre of its cell, waits an exponential time set by the cell's leakage rates, and hops through one of its faces into a neighbouring cell. Where the neighbour is another thick cell the walker hops to its centre; through any other face it emerges as an ordinary transport photon. A transport photon that reaches the face of a thick cell is either converted into a walker, with the probability of the asymptotic diffusion-limit boundary condition, or sent back the way it came; a photon that scatters inside a thick cell becomes a walker there, and one emitted inside a thick cell flies its first flight before it can. The method is that of Densmore et al. (2007) and Smith et al. (2018). It is exact in the diffusion limit and costs one dwell where the photon would have scattered about a third of the square of the cell's optical depth times.

In the present build the scattering is grey and elastic (`scattering = thomson` or `isotropic`), absorption acts over each dwell and enters the leakage rates through the total extinction, the medium is at rest or moving in flat space, and the Cartesian and spherical-polar pushers carry the lattice; Compton energy change, the general pusher and curved spacetime are later phases (see `doc/monte_carlo/compton_ddmc_plan.md`). It does not combine with the random walk of [[Random Walk Acceleration]], whose domain it contains.

#### Keys, in the `<ddmc>` block

* `enable` : turn the lattice on (default `false`)
* `tau` : a cell is a diffusion cell when its Thomson optical depth across its smallest width is at least this (default `3`; refused below `2`, where the conversion probability exceeds 1)
* `emergence` : the direction distribution of a walker emerging as a photon, `asymptotic` (the emergent distribution of the diffusion limit, the default) or `isotropic` (default `asymptotic`)
* `report` : print the lattice's counters after each transport and the histogram of the remaining analog scatterings by cell depth (default `false`)

A problem generator can keep cells off the lattice through the same `accel_mask` the random walk uses, filled over the ghost cells so neighbouring blocks agree; `mc_sphere_isoth` excludes the cells its escape surface cuts.

#### What a walker is and loses

A walker is a photon with no direction and no polarization; it emerges unpolarized with a fresh flight. Its energy is unchanged by a dwell (grey scattering) and its weight carries the absorption over the dwell, by the weight or the probability method of `abs_method`. Faces to a mesh boundary of any kind, periodic ones included, and faces to a block at another refinement level are boundary faces of the lattice: the walker emerges through them and the boundary function acts on the photon as usual. Hops across block faces at the same level are ordinary hops.

#### Moments

Diffusion cells accumulate the energy density by the time the walker spends in them, with the diffusion closure for the pressure (isotropic, so the off-diagonal pressure of a diffusion cell is zero), and the flux and the radiation force from the energy carried through the cell's faces, which is the discrete flux of the lattice. The force is the total extinction times the flux over c. The error of the flux in a thick cell is set by the number of hops, as the analog flux there is set by the residual of near-isotropic flights.

#### Report

With `report = true` each transport prints the number of diffusion cells, dwells and the scatterings they stood for, hops and hops through block faces, conversions at faces and at the start of a flight, returns at faces, emergences, releases (a walker whose cell stopped being a diffusion cell, which a dynamic run can do), budget stops, and conversion probabilities clamped at 1.

#### Accuracy and cost

Measured against the analog run of the same deck (the tests in `tst/montecarlo/sphere_compton` and `disk_atmosphere`): a cube that fills the mesh reproduces the lattice's exact solution to the statistics; a Thomson sphere agrees in the mean escape path to half a percent at 16 and 32 cells across for cell depths from 2 to 16 and to 2 to 3 percent at 8 cells across; absorption agrees under both methods; the moments agree per cell to 5 percent in the energy density and to a percent on average in the flux and force; the stratified disk atmosphere passes the Feautrier gate with the lattice as without it (grazing Q/I of -0.0395 +- 0.0090 against -0.0401 at 16 million photons) and its layer sums of the moments agree within the scatter between output intervals. A dwell costs about what a scattering costs, so the gain is the number of scatterings a dwell stands for: 100 at a cell depth of 10, 7 to 19 on spheres with cells 5 to 8 deep.
