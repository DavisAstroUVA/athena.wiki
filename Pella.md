# Pella

Pella is a local departmental server. Jobs are run directly via MPI rather than through a scheduler.

## Downloading the code

If you have not already cloned the repository, you need SSH key access to the private GitHub repo. If you have not set this up, request a copy of the code directly from Shane. To clone:

```bash
git clone git@github.com:DavisAstroUVA/athena.git
```

The Monte Carlo module is on the default branch, `main`; development happens on short-lived branches that are merged into it, so there is no other branch to check out.

## Compiling

From inside the `athena` directory, run the configure script. For example, to run an MC analysis on an HDF5 input file, use the `mc_readhdf` problem generator:

```bash
python configure.py --prob=mc_readhdf --coord=spherical_polar -mc -mpi -hdf5 \
    --hdf5_path=/usr/lib/x86_64-linux-gnu/hdf5/openmpi
```

The flags are:
- `--prob` — selects the problem generator (looks for a matching file in `src/pgen/`)
- `-mc` — compile for Monte Carlo
- `-mpi` — compile with MPI support
- `-hdf5` — compile with HDF5 output support
- `--hdf5_path` — path to the HDF5 include and library files on Pella

Then compile:

```bash
make clean
make all -j
```

> **Note:** `make clean` is only needed if you have edited `.hpp` files. The `-j` flag uses parallel processes to speed up compilation.

If compilation succeeds, the binary will be at `bin/athena`.

## Running

Use `mpirun -np N` to launch with N MPI processes. As an example, assuming the binary is at `/home/swd8g/athena-swdavis/bin/athena` and the input file is `athinput.mctde` in the current directory:

```bash
mpirun -np 32 /home/swd8g/athena-swdavis/bin/athena -i athinput.mctde >& out &
```

Replace the path and process count as appropriate for your setup.

- `>& out` redirects stdout and stderr to a file named `out` for later review
- The trailing `&` runs the job in the background so the terminal remains usable

> **Courtesy:** Keep the process count at or below 32 to leave cores available for other users.

### Monitoring progress

Confirm the job is running with `top` — you should see N processes named `athena` under your username. To follow the log file in real time:

```bash
tail -f out
```

Press `Ctrl+C` to exit. You can also use `more out` or `less out` to read the file directly.

When the job finishes it will write the expected output files (e.g. `.list`, `.athdf`).
