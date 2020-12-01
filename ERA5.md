## Description
The standard dataset on weather variables, such as pertaining to soil, precipitation, temperature, and wind. The data is an assimilation between observations and modelling of climate.

## References
* [**Overview**](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-land?tab=overview)
* [**Documentation**](https://confluence.ecmwf.int/display/CKB/ERA5-Land%3A+data+documentation)
* [**Download**](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-land?tab=overview)
* [**License**](http://apps.ecmwf.int/datasets/licences/copernicus/)
* **Citation**: Muñoz Sabater, J., (2019): ERA5-Land hourly data from 1981 to present. Copernicus Climate Change Service (C3S) Climate Data Store (CDS). (<date of access>), 10.24381/cds.e2161bac

## Notes
* **Type**: assimilated
* **Temporal Resolution**: hourly
* **Temporal Range**: January 1981 - 3 months before present
* **Spatial Range**: effectively global
* **Spatial Resolution**: 9km x 9km regridded for 0.1&deg; x 0.1&deg;
* **Variables**:
  * 2-meter temperature (`'t2m'`): temperature (K) two meters above the surface 
  * Soil water level 1 (`'swvl1'`): volume water (m<sup>3</sup>) per volume soil (m<sup>3</sup>) at a depth of 0 - 7 cm from surface
  * Soil water level 2 (`'swvl2'`): volume water (m<sup>3</sup>) per volume soil (m<sup>3</sup>) at a depth of 7 - 28 cm from surface
  * Soil water level 3 (`'swvl3'`): volume water (m<sup>3</sup>) per volume soil (m<sup>3</sup>) at a depth of 28 - 100 cm from surface
  * Soil water level 4 (`'swvl4'`): volume water (m<sup>3</sup>) per volume soil (m<sup>3</sup>) at a depth of 100 - 289 cm from surface
  * Soil temperature level 1 (`'stl1'`): temperature of soil (K) at a depth of 0 - 7 cm from surface
  * Soil temperature level 2 (`'stl2'`): temperature of soil (K) at a depth of 7 - 28 cm from surface
  * Soil temperature level 3 (`'stl3'`): temperature of soil (K) at a depth of 28 - 100 cm from surface
  * Soil temperature level 4 (`'stl4'`): temperature of soil (K) at a depth of 100 - 289 cm from surface
  * Leaf area index, low vegetation (`'lai_hv'`): Surface area of low-lying leaves (m<sup>2</sup>) over area land (m<sup>2</sup>). Characterizes the density of low vegetation such as crops, marshes, grasses, bogs.
  * Leaf area index, high vegetation (`'lai_lv'`): Surface area of high-reaching leaves (m^2) over area land (m<sup>2</sup>). Characterizes the density of high vegetation such as forests and trees.
  * Total precipitation (`'tp'`): Total amount of water accumulated over the time unit (month). Given as the depth (m) the water would have if spread evenly over the spatial unit. CAUTION: This variable is an aggregation and not an average, so its value describes a very specific space and time.
  * East-ward component of wind (`'u10'`): Positive-x component of speed (m s<sup>-1</sup>) of wind ten-meters above surface
  * North-ward component of wind (`'v10'`): Positive-y component of speed (m s<sup>-1</sup>) of wind ten-meters above surface