# Rivanna and Afton

Rivanna and Afton are UVA's HPC clusters. Jobs are submitted through the Slurm scheduler. You must be on the UVA network or connected via VPN to log in.

## Logging in

```bash
ssh -X swd8g@login.hpc.virginia.edu
```

Replace `swd8g` with your username. The `-X` flag is optional but enables X11 forwarding if you need to open GUI windows remotely.

## Getting the code onto Rivanna

If you have a copy of the code on Pella, the easiest approach is to copy it over. From your home directory on Rivanna:

```bash
rsync -av swd8g@pella-gb1.astro.virginia.edu:/home/swd8g/athena .
```

Alternatively, use `scp -r` for small transfers:

```bash
scp -r swd8g@pella-gb1.astro.virginia.edu:/home/swd8g/athena .
```

> **rsync vs scp:** For large transfers, prefer `rsync -av` — if the transfer is interrupted it will resume where it left off rather than starting over.

You can also clone from GitHub directly on Rivanna; see [[Pella]] for those instructions.

## Compiling

Rivanna uses environment modules to manage libraries. Load the required modules **in order** before configuring:

```bash
module purge
module load gcc
module load openmpi
module load hdf5
module load python
```

Note: Some problem configurations or problem generators might make use of the Gnu Standard Library, in which case you would also include:
```bash
module load gsl
```

`module purge` removes any pre-loaded modules that could interfere. `module load python` is needed only to run the `configure.py` script.

From inside the `athena` directory, configure the code:

```bash
python configure.py --prob=mc_readhdf --coord=spherical_polar -mc -mpi -hdf5
```

This is the same as on Pella except the `--hdf5_path` flag is not needed — the module system handles this automatically.

Then compile:

```bash
make clean
make all -j
```

If successful, the binary will be at `bin/athena`.

## Running jobs

Always run jobs from your **scratch directory**, not your home directory. For example: `/scratch/swd8g/tde/test_01`.

A typical run directory contains:

```
athinput.mctde
comptontable.out
out_opacity_table_nfreq64.txt
tde_prim_l2.hdf5
slurm.athena
```

Your runs may require a different set of files depending on the physics being used.

### Slurm script

Example slurm scripts can be found at `/PellaShared/swd8g/monte_carlo`. A typical script looks like:

```bash
#!/bin/bash
#SBATCH --ntasks-per-node=96
#SBATCH --partition=standard
#SBATCH --time=24:00:00
#SBATCH -J user_boosts
#SBATCH -A swdavis

module load gcc
module load openmpi
module load hdf5
module load gsl

mpirun /home/swd8g/athena-swdavis/bin/athena -i athinput.mctde
```

Key settings:
- `--ntasks-per-node=96` — uses all cores on a standard Rivanna node
- `--partition=standard` — for single-node jobs; use `parallel` for multi-node
- `-J` — a human-readable name for the job
- `-A` — the allocation to charge (use Shane's allocation `swdavis` or your own if you have one)

Note that `mpirun` is used here instead of the smore standard `srun` (this is the cluster requirement for code compiled with OpenMPI). It does not take `-np` because Slurm determines the process count from the `#SBATCH` directives automatically.

### Submitting and monitoring

Submit the job:

```bash
sbatch slurm.athena
```

Check its status:

```bash
squeue -u swd8g
```

Status will be `PD` (pending) while waiting for nodes and `R` once running. Once running, output appears in `slurm-JOBID.out` — check this file to confirm the job started correctly. To cancel a job:

```bash
scancel 2848426
```

## Copying results back to Pella

Analysis is generally easier on Pella. Copy output to your `/PellaShared` directory rather than your home directory (output files can be large). From the parent of the directory you want to copy:

```bash
cd /scratch/swd8g/tde
rsync -av test_01 swd8g@pella-gb1.astro.virginia.edu:/PellaShared/swd8g/mc_tde
```

This creates `/PellaShared/swd8g/mc_tde/test_01` if it doesn't exist and copies all contents into it.

> **Trailing slash gotcha:** `rsync -av test_01/` (with a trailing slash) copies the *contents* of `test_01` directly into the destination folder, rather than creating a subdirectory. Omit the trailing slash unless that is the behavior you want.
