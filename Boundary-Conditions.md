### Input File
The Monte Carlo boundary condition flags must be specified in the input file.
```
    <mesh>
    ix1_mc_bc     = absorb        # inner-X1 boundary flag
    ox1_mc_bc     = escape        # outer-X1 boundary flag
    ix2_mc_bc     = user          # inner-X2 boundary flag
    ox2_mc_bc     = user          # outer-X2 boundary flag
    ix3_mc_bc     = periodic      # inner-X3 boundary flag
    ox3_mc_bc     = periodic      # outer-X3 boundary flag
```
The following flags are available:
* `reflecting` : reflect photon sample 
* `periodic` : periodic boundary condition
* `polar` : geometric boundary condition at the pole, available only for the x2-direction in 3D spherical-polar and similar coordinates 
* `escape` : photon sample escapes domain
* `absorb` : photon sample is absorbed
* `user` : user-defined boundary condition

For cylindrical- and spherical-like coordinates one often has the azimuthal angle run from 0 to 2π with periodic boundaries. In addition, spherical-like coordinates often have the polar angle run from 0 to π with polar boundaries.

#### Polar Boundary Conditions
In principle Athena++ supports having a reflecting or absorbing boundary in polar angle, if boundary of the cells near the axis is the pole, then photon samples should never move through this axis due to its infinitessimal area.  Nevertheless, this can happen in rare instances due to rounding errors or (more likely) some other error in the problem set-up. A `polar` boundary sets the `status = DESTROYED`, which terminates evolution of the sample, but also prints a warning to stdout to alert the user of possible error.
