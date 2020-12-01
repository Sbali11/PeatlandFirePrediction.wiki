## Description
A set of shapefiles capturing where the peatlands are, what type (bog, fen, swamp marsh) they are, and how much carbon they store. The data was gathered through survey and published by National Resources Canada.

## Reference
* [**Overview/Download**](https://geoscan.nrcan.gc.ca/starweb/geoscan/servlet.starweb?path=geoscan/fulle.web&search1=R=288786)
* [**Documentation**](https://geoscan.nrcan.gc.ca/text/geoscan/metadata/of6561-e.pdf)
* **Citations**: 
  * Tarnocai, C., I.M. Kettles and B. Lacelle. 2011.  Peatlands of Canada; Geological Survey of Canada, Open File 6561 (digital database); CD-ROM. 
  * Tarnocai, C., I.M. Kettles and B. Lacelle. 2011. Peatlands of Canada. Geological Survey of Canada, Open File 6561 (map, scale 1:6 500 000); CD-ROM 
  * Tarnocai, C., Kettles, I. M. and Lacelle, B. 2011. Soil Organic Carbon Content of Canadian Peatlands. Geological Survey of Canada 6561 (map, scale 1: 7 500 000); CD-ROM
  * Tarnocai, C., Kettles, I. M. and Lacelle, B. 2011. Soil Organic Carbon Mass of Canadian Peatlands. Geological Survey of Canada 6561 (scale 1: 7 500 000); CD-ROM


## Notes
* **Type**: observed
* **Temporal Range**: static from 2011
* **Spatial Range**: West: -141.0000, East: -50.0000, North: 90.0000, South: 41.7500
* **Projection**: Lambert Conformal Projection
* **Variables**:
  * `PEATLAND_P` (shapefile): total peatland (%)
  * `BOG_PCT` (shapefile): Bog (%)
  * `FEN_PCT` (shapefile): Fen (%)
  * `SWAMP_PCT` (shapefile): Swamp (%)
  * `MARSH_PCT` (shapefile): Marsh (%)
  * `PEATLANDFR` (shapefile): Perennially frozen peatland (%)
  * `PEATLANDUN` (shapefile): Unfrozen peatland (%)
  * `TOCC` (shapefile): Layer 3, mineral-rich peat. Total organic carbon content (kg/m^2) - "the average amount of soil organic carbon of the total depth of the soil found in the land area of a soil landscape polygon"
  * `MOCC` (shapefile): Layer 2, basal peat. One meter organic carbon content (kg/m^2) - "the average amount of soil organic carbon of the top 100 cm ofsoil found in the land area of a soil landscape polygon"
  * `SOCC` (shapefile): Layer 1, surface peat. Surface organic carbon content (kg/m^2) - "the average amount of soil organic carbon of the active layer of the soil(0-30 cm) found in the land area of a soil landscape polygon"
  * The `TOCC`, `MOCC`, and `SOCC` variables were computed according to the following:
    * `PEATCLASS` (table): Peat class
    * `THICK` (table): Peat depth
    * `BDENS` (table): Bulk density (gm/cm^3) - the density of the soil
    *  `OCARB` (table): Organic carbon (%) - how much of the soil is organic carbon

### Peatland (%)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai.png" width="600">

### Bog (%)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_bog.png" width="600">

### Fen (%)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_fen.png" width="600">

### Marsh (%)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_marsh.png" width="600">

### Swamp (%)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_swamp.png" width="600">

### Frozen Peatland
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_frozen.png" width="600">

### Unfrozen Peatland
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_unfrozen.png" width="600">

### Average Organic Carbon Density (Layers 1-3)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_tocc.png" width="600">

### Average Organic Carbon Density (Layers 1-2)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_mocc.png" width="600">

### Average Organic Carbon Density (Layer 1)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_socc.png" width="600">

### Peat Class
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_peatclass.png" width="600">

### Peat Depth
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_thick.png" width="600">

### Bulk Density
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_bdens.png" width="600">

### Organic Carbon (%)
<img src="https://github.com/chenblair/Peat-Fire-Prediction/blob/master/visualizations/tarnocai_ocarb.png" width="600">