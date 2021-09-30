# v3.0.0
**due date**: 2021-10-01

**description**:
This is the first release where the CLIMADA sources have been devided into climada_python (core) and climada_petals (extensions).

**changed environment**:
* ?

**new features**:
* ?

**updated features**:
* uncertainty_quantification: a complete rewriting of the module and its API. Now it can do uncertainty and sensitivity analysis for impact and cost benefit. All the data is stored in a data class with pandas dataframes attributes. Several plotting methods have been added. Saving and loading from hdf5 files has been added.
* impacts_funcs: added two easily modifiable generic impact functions (a step and a sigmoid function) which can be used for a broad range of hazards and resolutions.
* ?

**minor changes**:
* litpop: fix of faulty shape handling for admin1 shapes with a hole (e.g. Brandenburg)
* litpop: remove parameter `reproject_first` (and functionality for `reproject_first=False` in `_get_litpop_single_polygon`)
* litpop: minor improvements in readability and code efficiency, incl. better documentation
