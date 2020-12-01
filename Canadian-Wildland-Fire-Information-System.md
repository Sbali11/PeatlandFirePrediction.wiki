[**Natural Resources Canada**](https://cwfis.cfs.nrcan.gc.ca/datamart)

## Description
Shapefiles indicating where fires occurred and their burned areas. Data on fires was collected through survey by Canadian fire management agencies. Data on burned area was calculated through a combination of survey data, aerial photography, and satellite data, such as from through MODIS, VIIRS, Landsat, and Sentinel-2.

# Burned Area Composites

## Reference
* [**Overview/Download**](https://cwfis.cfs.nrcan.gc.ca/datamart/metadata/nbac)
* [**Documentation**](https://cwfis.cfs.nrcan.gc.ca/downloads/nbac/nbac_2019_r9_20200703.shp.pdf)
* [**Updates**](http://cwfis.cfs.nrcan.gc.ca/downloads/nbac/README_updates.txt)
* [**End-User Agreement**](https://cwfis.cfs.nrcan.gc.ca/downloads/EUA/End_User_Agreement_nbac_EN.html.php)
* **Citation**: Canadian Forest Service. National Burned Area Composite (NBAC). Natural Resources Canada, Canadian Forest Service, Northern Forestry Centre, Edmonton, Alberta. http://cwfis.cfs.nrcan.gc.ca.
* **Paper**: Hall, R.J.; Skakun, R.S.; Metsaranta, J.M.; Landry, R.; Fraser, R.H.; Raymond, D.A.; Gartrell, J.M.; Decker, V. and Little, J.M. (2020). Generating annual estimates of forest fire disturbance in Canada: the National Burned Area Composite. International Journal of Wildland Fire. 10.1071/WF19201. DOI: https://doi.org/10.1071/WF19201
* [**License**](http://open.canada.ca/en/open-government-licence-canada)

## Notes
* **Type**: assimilated
* **Time Range**: (1986-2019)
* **Time Resolution**: daily (update frequency is yearly)
* **Spatial Range**: West: -148.024495, East: -40.149327, North: 73.508116, South: 42.887526
* **Spatial Resolution**: Most likely variable
* **Projection**: Canada_Lambert_Conformal_Conic
* **Variables**:
  * `FIRECAUS` - cause of the fire, 0: unknown, 1: known causes not covered by another category, 2: lightning, 3: industry (forestry, oil/gas, rail, agriculture, prescribed burn), 4: human (nonindustrial, recreational, arson)
  * `BURNCLAS` - 1: estimated 25% burned, 2: estimated 50% burned, 3: estimated 75% burned, 4: estimated 100% burned
* **Size**: 2.3GB

### Fire Cause (agg)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/burned_firecaus.png" width="600">

### Burn Class
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/burned_burnclas.png" width="600">

## Related
* [Fire monitoring and reporting tool](https://www.nrcan.gc.ca/our-natural-resources/forests-forestry/wildland-fires-insects-disturban/fire-monitoring-reporting-tool/13159)
* [Disturbance monitoring](https://www.nrcan.gc.ca/climate-change/impacts-adaptations/climate-change-impacts-forests/carbon-accounting/disturbance-monitoring/13109)

# Fire Polygons

### NOTE: We do not use this dataset.

## Reference
* [**Overview/Download**](https://cwfis.cfs.nrcan.gc.ca/datamart/metadata/nfdbpoly)
* [**Documentation**](https://cwfis.cfs.nrcan.gc.ca/downloads/nfdb/fire_poly/current_version/NFDB_poly_shapefile_metadata.pdf)
* [**End-User Agreement**](https://cwfis.cfs.nrcan.gc.ca/downloads/EUA/End_User_Agreement_EN.html.php)
* **Citation**: Canadian Forest Service. Canadian National Fire Database – Agency Fire Data. Natural Resources Canada, Canadian Forest Service, Northern Forestry Centre, Edmonton, Alberta. http://cwfis.cfs.nrcan.gc.ca/en_CA/nfdb.
* [**License**](https://open.canada.ca/en/open-government-licence-canada)

## Notes
* **Type**: observed
* **Time Range**: (XXX-YYY), where XXX can be [1917-1980] and YYY can be [2013-2019] depending on region.
* **Time Resolution**: daily (update frequency is yearly)
* **Spatial Range**: West: -151.475479, East: -31.073202, North: 74.338657, South: 36.018333
* **Spatial Resolution**: Most likely variable
* **Projection**: NAD_1983_Lambert_Conformal_Conic
* **Variables**:
  * `CAUSE`: cause of the fire, U: unknown, L: lightning, H: human, H-Pb: prescribed burn, Re: reburn
  * `SIZE_HA`: fire area in hectares (as reported from agency)
  * `CALC_HA`: fire area in hectares (calculated using GIS with Canada Albers Equal Area projection)
* **Size**: 1.2GB
* not all fires have been mapped
* different mapping techniques were used across dataset
* [**Analysis of Data**](https://cwfis.cfs.nrcan.gc.ca/ha/nfdb)

### Size (Reported)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/fpoly_size_ha.png" width="600">

### Size (Calculated)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/fpoly_calc_ha.png" width="600">

# Fire Points

### NOTE: We do not use this dataset.

## Reference
* [**Overview/Download**](https://cwfis.cfs.nrcan.gc.ca/datamart/metadata/nfdbpnt)
* [**Documentation**](https://cwfis.cfs.nrcan.gc.ca/downloads/nfdb/fire_pnt/current_version/NFDB_point_shapefile_metadata.pdf)
* [**End-User Agreement**](https://cwfis.cfs.nrcan.gc.ca/downloads/EUA/End_User_Agreement_EN.html.php)
* **Citation**: Canadian Forest Service. Canadian National Fire Database – Agency Fire Data. Natural Resources Canada, Canadian Forest Service, Northern Forestry Centre, Edmonton, Alberta. http://cwfis.cfs.nrcan.gc.ca/en_CA/nfdb.
* [**License**](https://open.canada.ca/en/open-government-licence-canada)

## Notes
* **Type**: observed
* **Time Range**: (XXX-2019), where XXX can be [1946-2018] depending on region.
* **Time Resolution**: daily (updated frequency is yearly)
* **Spatial Range**: West: -176.497494, East: 0.000000, North: 83.384154, South: -6.367509
* **Spatial Resolution**: Most likely variable
* **Projection**: NAD_1983_Lambert_Conformal_Conic
* **Variables**:
  * `CAUSE`: cause of the fire, U: unknown, L: lightning, H: human, H-Pb: prescribed burn, Re: reburn
  * `SIZE_HA`: fire area in hectares (as reported from agency)
  * `FIRE_TYPE` (string): type of fire
  * `CFS_ECOZ`: ecozone, refer to pg. 18-19
* **Size**: 380MB
* not all fires have been mapped
* different mapping techniques were used across dataset
* There is a "large fire" version with fires greater than 200 hectares (as reported by agency). Thought they are a small percentage of the fires, they cover more than 97% of the area burned.
* [**Analysis of Data**](https://cwfis.cfs.nrcan.gc.ca/ha/nfdb?type=pnt&year=9999)

### Size (Reported)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/fp_size_ha.png" width="600">

### Ecozones
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/fp_cfs_ecoz.png" width="600">

# Fire Intensity

### NOTE: We do not use this dataset.

## Reference
* **Contact**: Brian Simpson, brian.simpson@canada.ca
* **Download**:
  * [monthly gridded HFI statistics](ftp://ftp.nrcan.gc.ca/cfs/nofc/misc/hfi_stats.zip)
  * [daily HFI grids (look at hfiXXXs.zip)](ftp://ftp.nrcan.gc.ca/cfs/nofc/misc)
* [**Fire Behavior Map**](https://cwfis.cfs.nrcan.gc.ca/maps/fb)

## Notes
* **Size**: 13GB