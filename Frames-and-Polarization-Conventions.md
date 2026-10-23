### Frames and Polarization Conventions
Almost every question about a polarized or frame-dependent result turns out to be a question about which frame or plane a quantity was measured in. This page states the conventions; the derivations are in the [frames and moments](pdf/frames_and_moments.pdf) and [polarization conventions](pdf/polarization_conventions.pdf) write-ups.

#### The three frames
| frame | orthonormal | definition |
|---|---|---|
| lab (`MCFRAME_LAB`, `mclab`) | yes | the normal (Eulerian) observer in GR, <var>n<sup>&mu;</sup></var> = -<var>&alpha; g<sup>&mu;t</sup></var>; the Eulerian frame in flat spacetime |
| comoving (`MCFRAME_COMOVING`, `mccom`) | yes | the rest frame of the fluid four-velocity of the cell |
| coordinate (`MCFRAME_COORD`, `mccoord`) | no | the raw coordinate basis |

Photons are stored with covariant coordinate components of position and wavevector. Opacities, emission and scattering are evaluated in the comoving frame, reached by a Lorentz boost in flat spacetime (`boosts = true`) or by a tetrad built at the photon's position in a curved metric; the tetrad's spatial legs are the coordinate directions orthonormalized in index order, so in spherical polar they are (<var>e<sub>r</sub></var>, <var>e<sub>&theta;</sub></var>, <var>e<sub>&phi;</sub></var>) and in Cartesian (<var>x</var>, <var>y</var>, <var>z</var>). The radiation moments (energy density, flux, pressure tensor) can be accumulated in any of the three frames and transformed between them; the coordinate basis is kept because its components couple to the conserved variables and the radiation four-force of a coupled run, and they are dimensionally inhomogeneous by construction. Outputs report photons in the lab frame; the path length handed to the moments is the proper length in that frame. In a curved metric the moment tensors are still formed with the metric at the cell centre, the one place where that approximation remains (see [[General Relativity]]).

#### The polarization reference
Stokes parameters are referenced to the meridian plane spanned by the photon direction <var>k</var> and a reference axis <var>z<sub>ref</sub></var>: with <var>l</var> the unit vector in that plane perpendicular to <var>k</var> (the projection of <var>z<sub>ref</sub></var>) and <var>r</var> = <var>k</var> × <var>l</var> normal to it, Q > 0 means polarization along <var>l</var>, in the plane, and Q < 0 along <var>r</var>, perpendicular to it. For the outputs <var>z<sub>ref</sub></var> is the global z axis of the domain, the polar axis of a spherical mesh and the rotation axis of a disk. The scattering routines use the same construction with the comoving frame's own third leg. A photon travelling exactly along the axis has no meridian; a deterministic limit is used there so that the round trip at a scattering closes.

A polarization angle from `plot_polarization.py`, <var>&chi;</var> = ½ arctan(U/Q), is therefore 0 for polarization parallel to the projected z axis and ±90 degrees for polarization perpendicular to it, parallel to the equatorial plane; +90 and -90 are the same state, U fluctuating about zero at Q < 0. For an electron-scattering atmosphere seen edge-on that is Chandrasekhar's sign: polarization along the limb, perpendicular to the meridian.

Under the general pusher the polarization is carried as the coherency tensor, parallel-transported along each step; under the cell-by-cell pushers in flat spacetime the Stokes parameters are constant between scatterings, since the meridian plane of a straight ray does not change, and only the wavevector components are rotated at a scattering in spherical coordinates.

#### Angle binning
Two independent choices control the angle <var>&mu;</var> a spectrum is binned on, and they have opposite defaults:

| | option | default |
|---|---|---|
| internal `spec` output | `<output[n]> polar_axis` | `false`: bins on <var>k</var>·<var>e<sub>r</sub></var>, the surface normal |
| `make_spectrum.py` | `--anglebin` | `cartesian`: bins on \|<var>k<sub>z</sub></var>\|, the global axis |

For a disk the meaningful angle is against the global z axis: <var>&mu;</var> = 1 looks down the rotation axis and <var>&mu;</var> → 0 grazes it edge-on. That is `polar_axis = true` for the internal output and the default for `make_spectrum.py`; the two must agree with the polarization reference above, or the <var>&mu;</var> dependence of Q is meaningless. `make_spectrum.py` bins on the absolute value of <var>k<sub>z</sub></var>, so the two hemispheres are folded together, which is harmless when one surface radiates and co-adds them when both do; and it accumulates the stored Q and U verbatim, inheriting whatever referencing the run used. The photon list's header records the basis its wavevector components are stored in, so the tools bin the right angle in every coordinate system.
