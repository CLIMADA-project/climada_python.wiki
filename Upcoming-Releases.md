# v2.2.0
**due date**: 2021-07-01

**description**:
Contains recently developed modules and module updates.

**changed environment**:
* pycountry (<del>iso3166</del>)

**new features**:
* Universal country ISO code conversion function `country_to_iso` in `climada.util.coordinates`.
* Select TC tracks from IBTrACS by genesis basin (`TCTracks.read_ibtracs_netcdf`).
* Initiate `CropProduction` exposures directly from netcdf files with yield and cultivated area data (`CropProduction.set_from_area_and_yield_nc4`, `CropProduction.set_from_spam_ray_mirca` (convenience wrapper)).
* reproject 2D np.ndarray to be aligned to a reference grid (`util.coordinates.align_raster_data`).
* ?

**updated features**:
* yearsets module: update of variable names; a sampling vector (2D array) replaced the sampling dictionary; the same event cannot occur more than once in the same year; the user can specify lam (the number of years around which the Poisson distribution is centered); simplification of the function compute_imp_per_year (former compute_annual_impacts); simplification of wrapper functions (split into two wrapper functions depending on whether a sampling_vect needs to be generated or is provided)

**minor changes**:
* Plots improved
* Using `pycountry` package instead of `iso3166` for country code lookup
* Improved performance for `Impact.select` and `TropCyclone.set_from_tracks`.
* Fix TC rainfield computation for tracks that don't have 1-hour time steps.
* ?