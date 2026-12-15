### General Relativistic Monte Carlo Transport

General relativity is enabled for Monte Carlo with the `-g` option at configuration (see [[Configuring]]), as it is for MHD. Most of the MHD general-relativity machinery is not used by the module; what `-g` provides is the metric. The coordinate systems are Minkowski, spherical Kerr-Schild, Boyer-Lindquist (through `--coord kerr-schild` with `boyerlindquist = true` in `<montecarlo>`, since Athena++ has no Boyer-Lindquist hydrodynamics), and `gr_user`, a user-defined metric on which the module supplies Cartesian Kerr-Schild with `mc_coord = kerr_schild_cartesian`. For Kerr-Schild and Boyer-Lindquist the black hole mass and spin are given in the `<coord>` block; Schwarzschild is the `a = 0` case. The production GR generator, `mc_readhdf_gr`, reads a GRMHD snapshot in Cartesian Kerr-Schild, which has no polar axis (see [[Problem Generators]]).

#### Transport
All GR transport is done by the general pusher (see [[Transport]]), which integrates the geodesic equation with the metric, inverse metric and connection coefficients of the `MCCoord` class, caps each step at the distance to the nearest cell face, and parallel-transports the polarization tensor along the path. Cells inside the horizon and above a temperature cut take no part in the opacities (`mc_readhdf_gr` zeroes their matter); photons that cross the horizon are removed.

#### Frames
Opacities, emission and scattering are evaluated in the comoving frame of the gas, reached from the coordinate basis by a tetrad built at the photon's position; the lab frame of the outputs is that of the normal (Eulerian) observer, which stays well defined inside the ergosphere. The radiation moments can be accumulated in any of the three frames (`mclab`, `mccom`, `mccoord` in [[Outputs]]), and the polarization is referenced to the meridian plane of the photon's direction and the global z axis in the normal observer's frame. The mathematics is in [[Frames and Polarization Conventions]].

#### Known limits
* The step size: the escaping fraction of a run depends weakly on `stepsize` (a first-order trend of about 2.5% between `0.1` and the zero-step limit on a hard X-ray binary), so use `0.05` where a percent matters.
* The polar axis of a spherical Kerr-Schild grid: a photon that reaches the axis is destroyed with a warning (a stub boundary), and the integrator can run away near <var>&theta;</var> = 0. Both fixes are specified in `doc/monte_carlo/polar_axis_notes.md` in the repository and deferred; Cartesian Kerr-Schild has no axis and is unaffected.
* The radiation moment tensors in a curved metric are still formed with the metric at the cell center rather than at the photon, the one place where that approximation remains; `doc/monte_carlo/gr_moments_status.md` records its size and why it was deferred.
* Faraday rotation and conversion are not implemented; the plan is in `doc/monte_carlo/faraday_rotation_plan.md`.
