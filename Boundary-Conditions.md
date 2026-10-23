### Input File
The Monte Carlo boundary condition flags are specified in the `<mesh>` block of the input file, one per face:
```
    <mesh>
    ix1_mc_bc     = absorb        # inner-X1 boundary flag
    ox1_mc_bc     = escape        # outer-X1 boundary flag
    ix2_mc_bc     = polar         # inner-X2 boundary flag
    ox2_mc_bc     = polar         # outer-X2 boundary flag
    ix3_mc_bc     = periodic      # inner-X3 boundary flag
    ox3_mc_bc     = periodic      # outer-X3 boundary flag
```
The following flags are available:
* `reflecting` : reflect the photon sample
* `periodic` : periodic boundary condition
* `polar` : geometric boundary at the pole, for the x2 direction in 3D spherical-polar and similar coordinates
* `escape` : the photon sample leaves the domain and is counted as escaped: it goes into the photon lists and spectra
* `absorb` : the photon sample is absorbed at the boundary and counted as absorbed: it does not appear in the outputs
* `destroy` : the photon sample is terminated and counted as destroyed
* `user` : user-defined boundary condition, enrolled with `MonteCarlo::EnrollUserMCBoundaryFunction`

For cylindrical- and spherical-like coordinates one often has the azimuthal angle run from 0 to 2π with periodic boundaries, and spherical-like coordinates often have the polar angle run from 0 to π with polar boundaries.

#### Escape or absorb at an inner boundary
On a spherical mesh around a black hole, light crossing the inner radial boundary falls in and is not observable. With `ix1_mc_bc = escape` those photons are written to the lists with the rest, distinguishable by their exit radius, and a screen on that radius separates them afterwards (see [[Photon List Analysis]]); with `absorb` they never enter the outputs, and the escaper counts in the report are the observable light alone. On a tidal-disruption snapshot the inner photons were half the escaping luminosity and all of it above 0.3 keV, so the choice matters.

#### Polar boundary conditions
A cell whose face lies on the polar axis has zero area there, so photon samples should never cross it; in rare instances they do, through rounding or a defect in the problem set-up. The `polar` boundary sets the sample's status to `DESTROYED`, which terminates it, and prints a warning to alert the user. Under the general pusher the axis is also where a known integration defect lives (see [[Coordinate Systems]]).
