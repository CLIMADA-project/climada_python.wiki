# v1.5.0
**due date**: 2020-09-15

**new features**:
* module _river_flood_
* class _climada.entity.impact_funcs.trop_cyclone.IFSTropCyclone_: regional calibrated impact function set for TC wind (based on Eberenz et al., submitted; c.f. [climada_papers](https://github.com/CLIMADA-project/climada_papers/tree/master/202005_tropical_cyclone_calibration))
* modules _crop_potential_ (hazard) and _cropyield_isimip_ (exposure): assess climate change impacts on agriculture based on crop yield simulations from [ISIMIP2b](https://www.isimip.org/protocol/#isimip2b) and crop statistics from [FAOSTAT](http://www.fao.org/faostat/en/#home).
* module _low_flow_ (hazard): assess climate change impacts on river discharge (low flow) based on hydrological simulations from [ISIMIP2b](https://www.isimip.org/protocol/#isimip2b).
* module _climada.engine.impact_data_: Functions to read reported impact data from [EM-DAT](www.emdat.be) and load into a CLIMADA Impact instance.

