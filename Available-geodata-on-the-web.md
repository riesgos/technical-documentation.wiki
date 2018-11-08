This page lists the publicly available geographical data on the web which may be useful in the scope of the RIESGOS project.

# Chile

A general website to check for data would be the [geoportal.cl](http://www.geoportal.cl/geoportal/) which is an online catalog collecting datasets of the country. As it is a collection of data collected by other authorities it may not always be the most current data. There are for example:

* the [tsunami indudation zones](http://www.geoportal.cl/ArcGIS/rest/services/MinisteriodeDefensa/chile_mdef_shoa_inundacion_tsunami/MapServer/)
* the [tsunami evacuation zones](http://www.geoportal.cl/ArcGIS/rest/services/MinisteriodeInterior/chile_minterior_onemi_area_evacuadas/MapServer)
* the [gathering points](http://www.geoportal.cl/ArcGIS/rest/services/MinisteriodeInterior/chile_minterior_onemi_puntos_encuentro/MapServer/)
* the [evacuation roads](http://www.geoportal.cl/ArcGIS/rest/services/MinisteriodeInterior/chile_minterior_onemi_vias_evacuacion/MapServer/)

## Energy

The [Subsecretary of Energy ArcGIS server](http://die.sec.cl/arcgis/rest/services/concesiones_distribucion_electrica_produccion_google_maps/MapServer) contains the data about the electricity distribution network. It contains the location of poles (postes), wire segments of low voltage (tramo_bt) and medium voltage (tramo_mt). It also contains data about transformers (transformador) and substations (subestacion). Consumer ends (punto de consumo) refer to where the residences, commercial centres, etc, connect to the electric service. The website says the data is provided "as is", and it is likely to be a good approximation of reality--I found a few locations where the data is outdated or missing.

More energy data is available from the [Ministry of Energy](http://sig.minenergia.cl/sig-minen/moduloCartografico/composer/). The data includes electric generation (centrales generacion electrica), electricity transmission (sistema de transmision electrica), energy sources (fuentes energeticas), gas-related infrastructure (infraestructura asociada a combustible), wood (lena).

## Census data

Regarding Census data, it is online as well in the form of an [ArcGIS server](https://services5.arcgis.com/hUyD8u3TeZLKPe4T/ArcGIS/rest/services). The layers containing block-by-block data are the "manzanas" layers (manzana, just like cuadra, means block in Chilean Spanish). There are also layers containing historical census information. Therein, the Comunas belong into Provincias, and the Provincias into Regiones. It's a hierarchical aggregation of census data. And the data goes back to 1940; the layers will have the corresponding years in the names.

The [Library of the National Congress of Chile](https://www.bcn.cl/siit/mapas_vectoriales) contains additional vectorial data regarding airports, water reservoirs, railways and (main) roads. These might be useful as well.


# Ecuador

# Peru