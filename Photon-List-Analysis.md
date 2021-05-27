### Photon Lists
A brief description of the `PhotonList` output is provided in [[Outputs]]. As the name implies, it is simply a list of photon sample properties. Usually, only photon samples that have escaped are included in the `PhotonList` output.  This is usually due to propogation to a physical boundary but can also be a result some other termination condition.

A `PhotonList` output file will end in `.list`.  In serial calculations, a single `.list` file will be created per list output requested per checkpoint.  For example, if no checkpointing is requested and `output2/file_type = list` the code will produce a single file upon completion:
```
problem.out2.00000.list
```
If checkpoing is requested, multiple files will be produced.  For example, if the same run is performed with `nphot = 10000` and `cadence = 1000`, ten output files will be generated
```
problem.out2.00000.list
problem.out2.00001.list
...
problem.out2.00008.list
problem.out2.00009.list
```
For MPI parallelized jobs each worker will output its own `PhotonList` file (see [[Using MPI]]).  So a run with 3 total processed will output two files for each checkpoint.  In the previous example, this would yield 20 total files:
```
problem.out2.proc1.00000.list
problem.out2.proc2.00000.list
problem.out2.proc1.00001.list
problem.out2.proc2.00001.list
...
problem.out2.proc1.00008.list
problem.out2.proc1.00008.list
problem.out2.proc1.00009.list
problem.out2.proc1.00009.list
```
Note that manger process is always process 0 so no file with `proc0` is written in this case

#### Joining Photon Lists
Whenever multiple files are produced they only contain the incremental contribution from that process since the last checkpoint.  It is often simpler to join the lists into a single file.  This can be performed with the `joinlists.py` file currently contained in the `vis/python/montecarlo` directory. For example, to join the above sets of files, one could call
```
> python joinlists.py problem.out1 3 0 9 --rm
```
This will generate a file `problem.out1.list` containing the full list. The `3` corresponds to the number processes used in the MPI execution, while `0` and `9` are the starting and ending checkpoint values. The `--rm` is an optional flat that removes the old files after the new file has been written.  Alternatively, if `--rm` is not included in the call, a file `problem.out1.list.files` is written containing the names of all files used to generate the list.  Once the joined list has been validated, this file can be used to delete the original files via
```
> rm $(cat basename.list.files)
```
Other optional arguments are described by running with the `--help` option.

#### Using Photon Lists
Tools for reading, writing, and manipulating `PhotonList` outputs are contained in the `athena_mc_list.py` file in the `vis/python/montecarlo` directory.  For example, this module is called by `joinlists.py` to do reading and writing of the lists.  List are read and written via dictionaries. This file also defines a `photon` class that contains clearly labelled arrays and metadata for the photon lists.  An instance of the class is created by calling `photons(phlist)`, where `phlist` is a list returned by reading a `PhotonList` output file.

One example is the generation of a `Spectrum` output from a `PhotonList` output that is described in [[Spectrum Analysis and Plotting]].  However, `PhotonLists` can also be used to generate a variety of outputs, particularly when user variables are included.  This can include images and escape time distributions.