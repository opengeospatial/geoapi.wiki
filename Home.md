# GeoAPI roadmap

The current release is GeoAPI 3.0.2, published as an
[Open Geospatial Consortium standard](http://www.opengeospatial.org/standards/geoapi/).
All future versions numbered 3._x_ shall be binary compatible with GeoAPI 3.0.
Future versions numbered 4._x_ may have incompatible changes.
Content of the next planned versions may be:

* **GeoAPI 4.0:** current content of
  [geoapi directory on master branch](https://github.com/opengeospatial/geoapi/tree/master/geoapi/src/main),
  pending completion of the work documented in the status section below.
* **GeoAPI 3.1:** the Java interfaces of GeoAPI 4.0
  with incompatible changes replaced by API strictly compatible with GeoAPI 3.0.2.
  This release does not include Python classes since there is no backward-compatibility to preserve.
  The modified interfaces are in the [3.1 branch](https://github.com/opengeospatial/geoapi/tree/3.1.x).
* **GeoAPI 4.1:** content of GeoAPI 4.0 with addition of [coverages interfaces currently in
  pending directory](https://github.com/opengeospatial/geoapi/tree/master/geoapi-pending/src/main/java/org/opengis/coverage).
* **GeoAPI 3.2:** same content than GeoAPI 4.1 with backward compatibility with GeoAPI 3.1 preserved.

Above roadmap is tentative and may change at any time.
Completion status is given below.
The current state of the work can be browsed at the following locations for convenience:

* [OGC specification](https://opengeospatial.github.io/ogcna-auto-review/23-016.html)
* [Java interfaces](http://www.geoapi.org/snapshot/javadoc/index.html)
* [Python interfaces](http://www.geoapi.org/snapshot/python/index.html)

## Completion status for GeoAPI 3.1 / 4.0

|Functionality            |Java        |Python
|-------------------------|:----------:|:------------:
|Metadata (ISO 19115)     |done        |done
|Data Quality (ISO 19157) |done        |partial
|Referencing (ISO 19111)  |need update |to do
|Java - Python bridge     |done        |in progress
|Feature                  |done        |may not apply
|OGC specification        |in progress |in progress
|Conformance test         |need update |done through bridge

See also the [projects page](https://github.com/opengeospatial/geoapi/projects).
