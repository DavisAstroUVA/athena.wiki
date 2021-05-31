### Lyman <var>&alpha;</var> Transfer in Isothermal Sphere
Here we present Lyman <var>&alpha;</var> transfer through a uniform sphere as example of how to run the code and plot the output.  An input file can be found in the Athena++ distribution at `inputs/mc/athinput.sphere_lya`. 

#### Configuring and Compiling
At the top we find the configuration instructions:
```
<comment>
problem   =  Lyman alpha escape from uniform isothermal sphere
reference =
configure = --prob=mc_sphere_lya -mc
```
Note that these are the minimum requirements, but it is often useful to compile with `-mpi` to speed up calculations if use of MPI is an option.  If HDF5 outputs are being requested, one also uses `-hdf5`.  One may also need to provide `--hdf5_path` followed by the path to the HDF5 library. But, for this problem we are not requesting HDF5 outputs so we configure and then compile with
```
> python configure.py --prob=mc_sphere_lya -mc -mpi
> make clean
> make all
```
This produces the `bin/athena` file.  In order for this two work, we need to make sure the MPI libraries are in out current path, so one may need to call `module load mpi` or some equivalent depending on your system.  

#### Understanding and Modifying the Input File
Now we copy the input file to our running directory, but we may want to make some changes to the run.  Lets look at the relevant blocks.

First the `<job>` block:
```
<job>
problem_id = sphlya   # problem ID: basename of output filenames
```
This tells us that output file produced from the run will begin with the string `sphlya`.

Next the `<output>` block(s):
```
<output1>
file_type = phlist
relativistic = true
nuser     = 1
```
The only output requested is a `PhotonList`.  We could request a spectrum, but (currently) the `Spectrum` output is designed primarily with continuum spectra in mind.  In principle, we could request linear binning and choose our energy range to bracket the rest energy of the Lyman <var>&alpha;</var> but given the current capabilities, it is easier to generate a list and use a specialized Python script to generate a spectrum.

The `PhotonList` is also useful for producing other plots.  For this test, we are also interested in the escape time distribution of Lyman <var>&alpha;</var> photons from the sphere, so we will specify a user variable for that purpose.  User variables must be specified and initialized in the problem generator, as discussed below.  For the moment, we just know that we want a user variable corresponding to the photon time of escape so we request one user variable for our `PhotonList` output.
