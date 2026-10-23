### Developer Notes
The Athena++ Programmer Guide and Style Guide apply to the module; `CPPLINT.cfg` in the repository enforces Google C++ style with `cpplint`. This page gives the map of the module and points to the records kept in the repository.

#### The module
The Monte Carlo module lives in `src/monte_carlo/` and is compiled in with the `-mc` configure flag, which sets `MONTE_CARLO_ENABLED`.

| class | file | role |
|---|---|---|
| `MonteCarlo` | `montecarlo.cpp/.hpp` | the top-level object owned by `Mesh`: global configuration, boundary conditions, user function pointers, the transport driver `RunMonteCarlo` |
| `MonteCarloBlock` | `montecarloblock.cpp` | per-`MeshBlock` state: the fluid arrays in cgs, the photons, the moments, the pusher |
| `Photon` | `photon.cpp/.hpp` | all photon data as parallel arrays (struct of arrays), one object per block |
| `PhotonPusher` | `photonpusher.cpp/.hpp` | the abstract base of `CartesianPusher`, `SphericalPolarPusher` and `GeneralPusher` |
| `MCCoord` | `mccoord.cpp/.hpp` | the metric, inverse metric and connection coefficients of each coordinate system |
| `MCBoundaryValues`, `mcexchange.cpp` | `mcbvals.cpp/.hpp` | photon communication between blocks and ranks |
| `MCOutput` | `mcoutput.cpp/.hpp` | photon lists, spectra and the moment outputs |
| `MCRandom` | `montecarlo.hpp` | the per-block random-number generator |
| `OpacityTable` | `opacity_table.cpp/.hpp` | the multigroup table and the two-band split |
| `MRWTables` | `mrw.cpp/.hpp`, `kgreens.cpp` | the random-walk acceleration and the Kompaneets Green's function |

Physics: `emission.cpp` (free-free, blackbody, table), `scattering.cpp` (isotropic, Thomson, Compton, resonance, dust), `opacity.cpp`, `tetrad.cpp` (tetrads and vector algebra in a metric, acting on bare four-vectors), `photon_frames.cpp` (projecting a photon into a named frame and transforming moments between frames), `polarization.cpp` (Stokes and coherency-tensor conversions and the meridian basis).

Photon data: each property is a column of the `Photon` arrays, addressed through static index members; the position is covariant coordinates, the wavevector `(k0p, k1p, k2p, k3p)`, and under the general pusher the coherency tensor is stored Hermitian-packed as sixteen real columns accessed through `LoadTensor`, `StoreTensor` and `Tensor`. Status flags are `EVOLVING`, `ESCAPED`, `ABSORBED`, `DESTROYED` and `BUFFERED`. The radiation moments are fifteen per cell, indexed by the `MCIER`, `MCIFRx` and `MCIPRxy` enums.

#### The rule about headers
The Makefile tracks no header dependencies (an upstream choice, kept): after editing any header, `make clean` before `make`, or half the objects carry the old layout and the binary misbehaves in ways that look impossible. See [[Compiling]].
