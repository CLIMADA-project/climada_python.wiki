# v2.1.0
**due date**: 2021-04-01

**description**:
Contains recently developed modules and module updates.

**changed environment**:
* ?

**new features**
* Landslide
* Storm_europe: include forecast functionality
* isimip_crop: bug fix and code clean up: Restructuring of the method plot_comparing_maps in relative_cropyield hazard as a function (solves issue #112). Minor changes to fix bugs and update of parameters in crop_production.py: new conversion factors from tons to kcal KCAL_PER_TON based on Mueller et al. (2021, https://doi.org/10.1088/1748-9326/abd8fc)
* Wildfire
* Forecast: a new class to calculate and plot forecasted impacts, e.g. based on weather forecasts. Can inform preventive action or warning decisions.
* Uncertainty: module to conduct uncertainty and sensitivity analysis on CLIMADA impact and cost-benefit outputs.

**minor changes**
* New categorical plot utility function
* License harmonisation
* Error message to warn for change in the way items are accessed in Exposures() class.
* Developers Guide updated
* Main tutorials updated
* Add figsize argument to all plotting function
* Calibration of default tropical cyclones synthetic tracks generation
* Addition of Logger level context manager
