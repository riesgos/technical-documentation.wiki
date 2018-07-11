# Standards

The RIESGOS project aims to provide reusable software components, so there is a strong focus on using standarized interfaces to allow these components to be easily integrated into existing systems. This page describes the standards used within this project and explains the reasoning for these decisions.

## Open Geospacial Consortium (OGC)

The [Open Geospatial Consortium (OGC)](http://www.opengeospatial.org/) is a consortium with members from industry, research and academia with the aim to facilitate interoperability in the geospatial technology domain by means of open technical standards. In RIESGOS, we plan to rely on OGC standards in order to ensure interoperability between the different components developed in RIESGOS, but also with external spatial data infrastructures and (geographic) information systems.

A good introduction into Web Services and OGC standards is provided in [a tutorial on OGC's Elearning platform](http://cite.opengeospatial.org/pub/cite/files/edu/index.html "OGC Tutorial").

The core services currently considered in RIESGOS are:
* Web Map Service (WMS): Web Service for providing (rendered) coverage data in image formats, e.g. GeoTIFF.
* Web Feature Service (WFS): Web Service for providing vector data, e.g. streets or points of interest, in common GIS formats, e.g. Geography Markup Language or GeoJSON.
* Web Processing Service (WPS): Web Service for providing geoprocessing functionality in the Web.

### Web processing service (WPS)

The official website containing the standard can be found [here](http://www.opengeospatial.org/standards/wps).

The implementation provided by 52°North is available as Open Source on [GitHub](https://github.com/52North/WPS). More background information is provided at [52°North's WPS website](https://52north.org/software/software-projects/wps/).