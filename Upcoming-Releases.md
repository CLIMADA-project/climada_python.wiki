# v1.5.0
**due date**: 2020-09-15

**changed environment**

Many external dependencies had to be updated or added, among others:
- _numpy_: 1.16 > 1.19
- _pandas_: 0.24 > 1.0
- _gdal_: 2.3 > 3.0
- _matplotlib-base_:3.2.2 matching _matplotlib_:3.2.2 
- _rasterio_: 1.1.5
- _geopandas_: 0.6.1
- _xarray_: 0.12.1 > 0.13.0
- _netcdf4_: 1.4.2

**new features**:
* module _river_flood_
* modules _relative_cropyield_ and _crop_potential_, classes `RelativeCropyield` (Hazard) and `CropProduction` (Exposure): assess climate impacts on agricultural crop yields (rice, maize, wheat, soy) based on global gridded crop model runs from the Inter-Sectoral Impact Model Intercomparison Project ([ISIMIP](https://www.isimip.org/)), e.g. [ISIMIP2b](https://www.isimip.org/protocol/#isimip2b), combined with crop statistics from [FAOSTAT](http://www.fao.org/faostat/en/#home).
* module _low_flow_, class `LowFlow` (hazard): assess climate change impacts on surface water discharge (river low flow) based on hydrological model runs from [ISIMIP](https://www.isimip.org/).
* module _climada.engine.impact_data_: Functions to read reported impact data from The International Disaster Database [EM-DAT](www.emdat.be) and load into a CLIMADA Impact instance.
* class _climada.entity.impact_funcs.trop_cyclone.IFSTropCyclone_: regionally calibrated impact function set for TC wind (based on [Eberenz et al.](https://doi.org/10.5194/nhess-2020-229), in review; c.f. [climada_papers](https://github.com/CLIMADA-project/climada_papers/tree/master/202005_tropical_cyclone_calibration))
* class _climada.hazard.tc_tracks.TCTracks_: new fields `bounds` and `extent`, new method `subset`
* class _climada.hazard.centroids.Centroids_: new method `from_geodataframe()`, new optional parameter `extent` in `select()`

**minor changes**:
* module _trop_cyclone_ :use statistical estimate as a fallback only if radius information is missing from the reported data
* module _util.constants_ :add NATEARTH_CENTROIDS_150AS and NATEARTH_CENTROIDS_360AS datasets
* module _util.coordinates_ : method _get_country_code_ has mapping of disputed areas to values above 900
* _util.coordinates_ : new method _get_isimip_gridpoints_
