# v2.0.0 (beta)
**due date**: 2021-03-11

**description**:
With this release the increasing difficulties to set up a valid conda environment should be addressed.
It is expected that this release has issues and hoped that they can be identified and addressed soon.

**changed environment**:
* geopandas version up to 0.8 compatible
* conda-forge is first choice channel now, because there were several issues with the default channel

**major changes**:
* `climada.entity.exposures.Exposures` restructured, unshackled from `GeoDataFrame` inheritance, uses composition instead.\
  The `GeoDataFrame` data is now a property of the `Exposures` object: `exposure.gdf`.
* The default crs, `climada.util.constants.DEF_CRS` is now `'EPSG:4326'`. It used to be `{'init': 'EPSG:4326'}`.\
  The changed default format is now correctly interpreted by the `CRS.from_user_input` method of both packages, _rasterio_ and _pyproj_.
* The crs format `{'init': '[source]:[id]'}` is not generally accepted anymore. In certain cases the crs have to be redefined to be compatible with _climada 2.x_.

# v2.1.0
**due date**: 2021-04-01

**description**:
Contains recently developed modules and module updates.

**changed environment**:
* \-

**new features**
* uncertainty
* landslide
* storm_eruope: include forecast functionality
* isimip_crop: bug fix and code clean up
* ?

**minor changes**
* ?