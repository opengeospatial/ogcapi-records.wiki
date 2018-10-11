# Overview
This page provides a comparative analysis on various query
requirements and capabilities.

# Core Queryables
Previous CSW/CAT specifications provided a set of core
queryables which allows underlying information models
to map to, for a consistent approach to federated
discovery.

# Models

* OGC CSW 2.0.2 record: http://schemas.opengis.net/csw/2.0.2/record.xsd
* OGC CAT 3.0 record: http://schemas.opengis.net/cat/csw/3.0/record.xsd
* DCAT: https://www.w3.org/TR/vocab-dcat/
* GeoDCAT-AP: https://joinup.ec.europa.eu/release/geodcat-ap/v101
* STAC dataset: https://github.com/radiantearth/stac-spec/tree/dev/dataset-spec

# Implementations/Examples
* QGIS generic resource metadata
  * new with QGIS 3.0
  * https://github.com/qgis/QGIS/blob/master/resources/qgis-resource-metadata.xsd
  * https://github.com/qgis/QGIS/blob/master/resources/qgis-resource-metadata.xml
* Harvard Hypermap generic resource model
  * https://github.com/cga-harvard/Hypermap-Registry/blob/master/hypermap/aggregator/models.py#L134
* GeoNode generic resource model
  * https://github.com/GeoNode/geonode/blob/master/geonode/base/models.py#L495