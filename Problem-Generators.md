### Problem Generator File
When configuring the code, a problem generator must be specified using the `--prob` option. A list of available problem generators is given in the help message of the configuration script (use the `-h` option).

Problem generators stored in `src/pgen` contain problem-specific functions and variables. These include:
* Initial conditions
* User-defined boundary conditions
* User-defined Mesh data field
* User-defined MeshBlock data field
* User-defined MonteCarlo data field
* User-defined MonteCarloBlock data field
* User-defined Photon initialization
* etc...

It is probably helpful to read the standard Athena++ Programmer Guide in order to understand the data structures in Athena++ well enough to write a new problem generator. The existing files in the `/src/prob` directory can be used as starting templates. In this section, we briefly explain the parts of the problem generators relevant for Monte Carlo runs.

The following interfaces (and any other functions needed) can be defined in a problem generator file pertaining to Monte Carlo transfer:
* `void MeshBlock::ProblemGenerator(ParameterInput *pin)`
* `void MonteCarlo::InitUserMonteCarloData(ParameterInput *pin)`
* `void MonteCarloBlock::InitUserMonteCarloBlockData(ParameterInput *pin)`
* `void MonteCarloBlock::MonteCarloProblemGenerator(ParameterInput *pin)`
* `void MonteCarloBlock::InitializePhoton(Photon *pphot)`
* `void MonteCarloBlock::FinalizePhoton(Photon *pphot)`

These functions are optional (although in practice a `MeshBlock::ProblemGenerator` method and `MonteCarloBlock::InitializePhoton` must be always defined). When these functions are not defined, default ones that do nothing are used. The functions include:

#### `MeshBlock::ProblemGenerator`
This function sets the initial conditions for the problem. For Monte Carlo runs, this primarily is used to set the gas density, velocity, and pressure (via momentum and total energy conserved quanities) so that these Mesh variables can be used to populate the corresponding arrays in the MonteCarloBlock which are the density and temperature (and velocities if boosts are enabled).

For details, see the Programmer Guide and sample files in the `src/pgen` directory.

#### `MonteCarlo::InitUserMonteCarloData`
This function is called at the beginning of a simulation for allocating and initializing global variables shared with all the MonteCarloBlocks, and for enrolling user-defined functions. The following functions can be enrolled here:
* Monte Carlo Boundary conditions (see [[Boundary Conditions]])
* Functions for initializing distributed photon emission arrays
* Functions for computing gas temperature from (possibly dimensionless) hydro variables
* Functions for prescribing any work done during photon transport
* User defined opacity and scattering functions

#### `MonteCarloBlock::InitUserMonteCarloBlockData`
This is similar to `MonteCarlo::InitUserMonteCarloData`, and is called at the beginning of a simulation for allocating and initializing local variables belonging uniquely to each MonteCarloBlock. This function is not for initializing the simulation setup, which should be done in `MeshBlock::ProblemGenerator` and `MonteCarloBlock::MonteCarloProblemGenerator`.  Currently, this function is rarely used.

#### MonteCarloBlock::MonteCarloProblemGenerator
This function is called after each `MonteCarloBlock` is initialized.  It is used for initializing problem specific variables that would be used to initialize photon samples but does not need to be called each time a new sample is initialized.

#### `MonteCarloBlock::InitializePhoton`
This called every time a new photon sample is created.  All relevant photon variables (position, direction, energy, polarization, user, etc.) should initialized by this routine.

#### `MonteCarloBlock::FinalizePhoton`
This (optional) function is called at the end of every photon integration. This is usually called to make slight modifications to any photons leaving the domain.  For example, transforming to an observer tetrad before updating outputs.

### Reading Parameters from the Input File
Users can read parameters from the input file in `MonteCarlo::InitUserMonteCarlData(ParameterInput *pin)` and `MeshBlock::ProblemGenerator(ParameterInput *pin)`. For this purpose, the following functions are provided:
* `int ParameterInput::GetInteger(std::string block, std::string name)`
* `Real ParameterInput::GetReal(std::string block, std::string name)`
* `std::string GetString(std::string block, std::string name)`
* `bool ParameterInput::GetBoolean(std::string block, std::string name)`
* `int ParameterInput::GetOrAddInteger(std::string block, std::string name, int value)`
* `Real ParameterInput::GetOrAddReal(std::string block, std::string name, Real value)`
* `std::string ParameterInput::GetOrAddString(std::string block, std::string name, std::string value)`
* `bool ParameterInput::GetOrAddBoolean(std::string block,std::string name, bool def_value)`

The first four functions return a parameter with `name` in `<block>`. These functions fail when that parameter is not defined in the input file. The latter four functions are similar but with a default value. For example, in order to read a plasma beta parameter named "beta" in the `<problem>` block,
```c++
Real beta = pin->GetReal("problem", "beta");
```
And if you want to set a default value if no value is specified in the input file,
```c++
Real beta = pin->GetReal("problem", "beta", 1000.0);
```
For details, again, see the Programmer Guide and sample files in the `src/pgen` directory.
