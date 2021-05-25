### Makefile
The configuration script creates a `Makefile` in the top-level directory, and you can build the code using standard make tools. Before building the code, it is strongly recommended that any stale or temporary files created by previous compilations be cleaned up.
```
    > make clean
```
Then simply,
```
    > make
```
Depending on the compiler and level of optimization, the compilation may take a while. You can speed it up using parallel make
```
    > make -j
```
This process creates the executable `bin/athena`.
