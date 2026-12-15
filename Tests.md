### Tests
Two families of tests exist. The standard Athena++ regression suite checks the hydrodynamics the fork inherits; the Monte Carlo tests in `tst/montecarlo/` configure, compile and run the code on problems with analytic or independently computed solutions (Feautrier atmospheres, blackbodies, the Kompaneets Green's function, Rosseland diffusion) and compare. Each Monte Carlo test is a Python script that takes the path to a built binary (`--path`) and a working directory (`--workdir`); the configure line it needs is in its docstring and below. Put `vis/python/montecarlo` on `PYTHONPATH` for the ones that read lists.

**Regression tests** (standard Athena++ test suite):
```bash
cd tst/regression
python run_tests.py                        # run all tests
python run_tests.py scripts/tests/hydro    # run a specific test directory
```

**Convergence against a Feautrier Thomson atmosphere**, with photon number:
```bash
cd tst/montecarlo/thomson_polarized_spectrum
python convergence.py <iseed> <nmin> <nstep> <step> [--mcranks N] [--path /path/to/athena]
```

**Boosts** (the comoving transformations in a moving medium):
```bash
cd tst/montecarlo/boosts
python convergence.py <iseed> <nmin> <nstep> <step> [--vel 0.1] [--scat] [--path /path/to/athena]
```

**Parallel transport of the polarization tensor**, refining on step size (`--prob=mc_snake --coord=gr_user -g -mc`):
```bash
cd tst/montecarlo/snake_polarization
python convergence_dd.py <iseed> <nstep> [--beta 0.3] [--polcirc 0.0] [--path /path/to/athena]
```

**Single-photon polarized transport**, PASS/FAIL (`--prob=mc_poltest --coord=gr_user -g -mc`):
```bash
cd tst/montecarlo/poltest
python poltest.py [--workdir DIR] [--path /path/to/athena]
```

**Polarized Thomson atmosphere in snake coordinates** against Feautrier; `--beta 0` is the control (`--prob=mc_snake_atm --coord=gr_user -g -mc`):
```bash
cd tst/montecarlo/snake_thomson_spectrum
python convergence_dd.py <iseed> <nmin> <nstep> <step> [--beta 0.3] [--mcranks N]
```

**Single-photon polarization in spherical polar**, PASS/FAIL: transport order, the comoving round trip at a scattering, output referencing, the photon list's wavevector basis, and transversality of the tensor (`--prob=mc_sphpol --coord=spherical_polar -mc`):
```bash
cd tst/montecarlo/spherical_polarization
python sphpol.py [--workdir DIR] [--path /path/to/athena]
```

**Compton scattering in a uniform sphere** against the Kompaneets Green's function: escapers in bins of the Compton parameter, escape paths against the diffusion first-passage distributions, and the spectrum against their convolution; `--absorption freefree` adds the free-free survival, `--accel` turns the random-walk acceleration on (`--prob=mc_sphere_isoth -mc`):
```bash
cd tst/montecarlo/sphere_compton
python sphere_compton.py --run --workdir DIR [--tau 15 --x0 1 --theta 2e-3] [--template ../../../inputs/mc/athinput.sphere_compton_grid --nx 8] [--accel --kgreens TABLE.bin] [--ddmc] [--beta 0.1 --profile uniform|homologous --compare-to ANALOGDIR]
```
With `--beta` the medium moves, uniformly along z or as a homologous expansion with β at the surface (`--profile homologous`), and the run is compared against the analog run of the same input file in `--compare-to`.
Beside it, `kgreens_port_check.py` holds the C++ Green's-function sampler to the Python one at round-off, and `test_kompaneets_greens.py` and `check_table.py` test the solver and a table.

**Discrete diffusion**: the lattice against its own exact first-passage solution on a cube that fills the mesh (PASS/FAIL) and against the analog run, and with `--beta` the same cube in a moving medium against the analog run alone, which separates the lattice's interior from its interface; the sphere and atmosphere drivers take `--ddmc [--ddmc-tau T --emergence asymptotic|isotropic]` and are compared against their analog runs (`--prob=mc_sphere_isoth -mc -mpi`):
```bash
cd tst/montecarlo/sphere_compton
python ddmc_cube.py --path /path/to/athena --workdir DIR [--nx 16 --tau 40 --mb 8 --mcranks 4] [--beta 0.1 --profile uniform|homologous]
python ddmc_blocks.py --path /path/to/athena --workdir DIR [--mcranks 1 4 16 --checks blocks repack refinement]
```

**The frequency lattice** (`<ddmc> line = lya`) on the uniform Lyman alpha slab and sphere of `mc_lya_lattice`: the slab against Neufeld (1990) and the sphere against Dijkstra et al. (2006) at aτ₀ of 10⁵ to 10⁷, the lattice against the analog kernel on the slab at τ₀ = 10⁶ with the node band's edge moved through the spectrum, and a resolution scan along Smith et al. (2018)'s matching line, PASS/FAIL on the median of the escaping |x| and the Kolmogorov distance (`--prob=mc_lya_lattice -mc -mpi`; `rsphere` is the sphere in spherical polar coordinates, a second build with `--coord=spherical_polar`, with a shell source at the inner edge behind a reflecting boundary and escape at the outer one, and `--geometry-moving rsphere` runs the moving check there; `coreedge` is the slab at line-center depths of 10⁴ and 10⁵ (`--tau-core`) at 10⁴ K, where no cell is thick at the core bin's edge and every diffusion cell's core node ends inside the Doppler core, the lattice at 8 and 32 cells (`--nz-core`) against one analog run, with `--temp-core` and `--nphot-core`; the visit table is shared by the runs of a work directory as `visit_<temp>_<core>.txt`; `force` is the radiation force and the flux of that slab, from the `mclab` and `mcsrc` outputs (the binary built with `-hdf5`), the lattice at 100 000 photons against an analog run at 10 000, on a mesh shifted by half a cell so that the source sits at a cell center, gated on the flatness of the lattice's flux within each half of the slab, the force integrated over each half within `--gate-analog` sigma of the analog one, and the rms of the per-cell pulls below `--gate-pull`; `coreforce` is the same moments in the hot Jupiter's regime, where the core node alone carries the transport: a slab at a line-center depth of 1.2 × 10⁴ (`--tau-coreforce`) with 32 cells (`--nz-coreforce`), a cell depth of 375 at which each cell's core node ends at 2.2 Doppler widths as in the production run, the core bin of half-width 3.3 (`--core-coreforce`) and wing bins of 1 Doppler width (`--dx-coreforce`) so that no wing bin is a node; the lattice at 10⁶ photons against the analog at 2 × 10⁵ (`--nphot-coreforce-lattice`, `--nphot-coreforce`), each as `--nrun-coreforce` (4) independent runs of different seeds whose scatter is the energy density's error. It applies the flux and per-cell gates of `force` and two more: the regime (every cell a diffusion cell with a partial core and no wing node), and momentum conservation, the lattice force integrated between the centers of the cell next to the source and the cell next to the edge of each half against (E_a − E_b)/3 of the analog energy density within `--gate-analog` sigma, a target measured far better than the analog force itself; the force integrated over each half against the analog's, the lattice force per cell against −(1/3) dE/dz of the analog and the ratio of the energy densities are reported, not gated. `--plot` draws the energy density, the flux and the force of both runs beside each run's own −(1/3) dE/dz):
```bash
cd tst/montecarlo/lya_lattice
python lya_lattice.py --path /path/to/athena --workdir DIR [--checks slab sphere rsphere analog scan moving coreedge force coreforce] [--path-spherical /path/to/spherical/athena --ntheta 8 --geometry-moving sphere|rsphere] [--vel-moving 1 3 10 --nx-moving 16 32 --profile-moving homologous|uniform] [--reuse] [--atau 1e5 1e6 1e7 --nz 32 --nx 32 --nphot 4000 --mcranks 8 --plot] [--tau-force 1e4 --nphot-force 10000 --nphot-force-lattice 100000] [--tau-coreforce 1.2e4 --nz-coreforce 32 --core-coreforce 3.3 --dx-coreforce 1 --nphot-coreforce 200000 --nphot-coreforce-lattice 1000000 --nrun-coreforce 4]
python freq_interface_toy.py [--dx 10 5 2.5]
python freq_drift_toy.py [--u 0 1 10] [--variants]
python core_edge_toy.py [--xc 1.5 2 2.5 3 3.3] [--nvisit 2000]
python chain_toy.py [--xc 1.5 2 2.5] [--nvisit 20000]
```
`freq_interface_toy.py` is the one-dimensional diffusion that chose the entry rule of the frequency interface (the conversion probability and the placement of an emerging photon) by its mean absorption time against the exact value; rerun it before changing either rule. `freq_drift_toy.py` is the same lattice with a drift in frequency against the kinetic walk with the real wing kernel (its mean shift −1/x included), the check of the moving line's rules; `--variants` tries the alternatives that were rejected. `core_edge_toy.py` and `chain_toy.py` are the frequency-only checks of a core edge inside the Doppler core: the length of a kinetic core visit and the frequency it leaves at, and the hybrid walk against the kinetic one; `lya_kernel.py` beside them is the scattering kernel they share.
The second driver runs the lattice over blocks and ranks with photon conservation, the repack knob byte-identical on one rank, and a static refinement block against the analog run.

**Stratified disk atmosphere in spherical polar** against Feautrier, with either pusher: the end-to-end gate (`--prob=mc_isoth --coord=spherical_polar -mc -mpi`):
```bash
cd tst/montecarlo/disk_atmosphere
python disk_atmosphere.py [--general-pusher] [--nphot N] [--nstep 3] [--mcranks N] [--ddmc] [--path /path/to/athena]
```

**Coupling of the source terms to the fluid** (`--prob=mc_isoth --coord=cartesian -mc -hdf5`): a uniform gray absorbing slab under a blackbody face, `dynamic = true` and `coupled = true`, one cycle. The flux at optical depth τ is 2σT⁴E₃(τ), the absorbed power χ·2σT⁴E₂(τ) and the absorbed photons 2χΦE₂(τ) with Φ the face's photon flux, so the `mcsrc` force, heating and absorption count are checked layer by layer against exact cell averages, and the velocity and total energy gained in the cycle against dt times the `mcsrc` rates, to roundoff. The slabs differ in density unit (`rho_cgs`), which the coupling must not see (its momentum once carried a factor of the code-unit density, reported here as a ratio of rho_code), and in absorption method: `weight` deposits at the interaction through the default source-term update, `tau` along the step through the track-length estimator. The gray opacity is `mc_isoth`'s `<problem> kappa_abs`:
```bash
cd tst/montecarlo/coupling
python coupling.py --path /path/to/athena --workdir DIR [--nphot 400000] [--tau 0.1 3 3 --rho-code 0.01 10 1 --abs-method weight weight tau]
```

**Table opacities** (`--prob=mc_readhdf -mc -mpi -hdf5` with the small snapshot in `~/mc_test/read_hdf5`, `--prob=mc_readhdf_gr --coord=gr_user -g -mc -mpi -hdf5` with the synthetic Kerr-Schild torus of `make_ks_snapshot.py`, or `--prob=mc_isoth_opac -mc -mpi -hdf5` for the box and atmosphere tests); see [[Table Opacities]] for what each checks:
```bash
cd tst/montecarlo/opacity_table
python port_equivalence.py --reference OLD/bin/athena --path /path/to/athena --workdir DIR
python storage_equivalence.py --path /path/to/athena --workdir DIR --pgen readhdf|readhdf_gr|isoth_opac
python repack_equivalence.py --path /path/to/athena --workdir DIR --table-dir DIR --table TABLE.txt
python ff_table.py --path /path/to/athena --workdir . [--emax-ext 100]      # run from inside the work directory
python ff_atmosphere.py --path /path/to/athena --workdir DIR
python ne_table.py --path /path/to/athena --workdir DIR --table TABLE.txt   # with TABLE_nfree.txt beside it
python twoband_box.py --path /path/to/athena --workdir DIR --table TABLE.txt
python rosseland_slab.py --path /path/to/athena --workdir DIR [--table TABLE.txt]
```

**Grid reconstruction from a snapshot** (`tst/montecarlo/mcgrid/`): uniform, statically and adaptively refined snapshots rebuild their own mesh with `grid_from_file`.

The tests write into their working directory and some, such as `ff_table.py`, read the table they wrote by a relative path, so run those from inside the working directory. A test's PASS/FAIL line is its last line of output.
