### Makefile
The configuration script creates a `Makefile` in the top-level directory, and you build the code with standard make tools. Before building, clean up the object files of previous compilations:
```
    make clean
```
Then simply
```
    make
```
Depending on the compiler and the level of optimization, compilation may take a while. Parallel make speeds it up:
```
    make -j8
```
This creates the executable `bin/athena`.

### After editing a header, always `make clean`
The Makefile tracks no header dependencies: this is the upstream Athena++ convention and it is kept here. A plain `make` after editing any `.hpp` file rebuilds only the `.cpp` files that changed, and the result is one of

* a **link error** naming an undefined symbol or a vtable, if the change altered a class's virtual functions, which is annoying but obvious; or
* a **silently mismatched binary**, if the change altered a type's size or layout. Half the objects then use the old layout and half the new, so reads of a member return another member's bytes. This presents as impossible behaviour, a flag that is true where it is set and false where it is read through the same pointer, and is easy to spend a long time misdiagnosing as a logic error.

Anything that changes a layout counts, including a one-word edit such as giving an enum a different underlying type. If a build behaves inexplicably, check `ls -l obj/ src/**/*.hpp` for object files older than a header before debugging further.

### HDF5
Builds with `-hdf5` need the HDF5 library; where the system library is the parallel one (as on machines whose `hdf5.h` lives under an `openmpi` directory), configure with `-mpi` as well and point `--hdf5_path` at it, for example `--hdf5_path=/usr/lib/x86_64-linux-gnu/hdf5/openmpi`. A build with `-mpi` runs on one rank without a launcher.
