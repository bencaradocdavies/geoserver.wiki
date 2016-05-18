# GeoServer support for RAP native grid GRIB2 files

![states-on-temperature.png](rap-native-grid/states-on-temperature.png)
```topp:states``` overlaid on ```Temperature_surface``` from an RAP native GRIB2 file, rendered in a Lambert conformal conic projection with standard parallels at 33 and 45 degrees North.


## Introduction

[RapidRefresh (RAP)](http://rapidrefresh.noaa.gov/) is a weather forecast model for the continental United States: "The Rapid Refresh is the continental-scale NOAA hourly-updated assimilation/modeling system operational at NCEP."

RAPv3 native grid output is a GRIB2 file with [GDS template 32769](http://www.nco.ncep.noaa.gov/pmb/docs/grib2/grib2_temp3-32769.shtml). Despite the title of the GDS page, the file is unstaggered. The grid uses a rotated latitude/longitude (also known as a rotated pole) grid that is not yet supported by NetCDF-Java or by GeoTools.

This page describes modifications to NetCDF-Java and GeoTools to enable the consumption of RAP native grid GRIB2 files as a GeoServer raster data source to permit delivery of this data via GeoServer WMS and WCS.


## Status

* NetCDF-Java changes are complete and have been fully merged on the ```master``` branch (4.6.6-SNAPSHOT). Issues:
    * [Pending THREDDS GitHub branch changes](http://www.unidata.ucar.edu/mailing_lists/archives/netcdf-java/2016/msg00010.html).
* GeoTools changes are complete but have not yet been submitted upstream. Issues:
    * [[GEOT-5395] Build failure in gt-grib with -Dnetcdf.version=4.6.4 or later](https://osgeo-org.atlassian.net/browse/GEOT-5395); workaround is to build GeoTools with ```-DskipTests```.
* GeoServer master recently underwent upgrade to Wicket 7 and Spring 4 and some issues have been encountered.
* WMS is working and tested.
* WCS is working and tested with both NetCDF-3 and NetCDF-4 output.
* ImageMosaic time series has been tested for variables without sigma.


## Build

**Built artifacts (zip files) are available on request.**

Downloading these will remove the need to build from source.


### Requirements

* Java 8 is required for both GeoTools and GeoServer master.
* Maven 3.3.9 was used to build GeoTools and GeoServer.


### NetCDF-Java

NetCDF-Java is a component of THREDDS. Checkout the ```master`` branch:  
https://github.com/Unidata/thredds/tree/master

Build with:
```
./gradlew clean assemble publishToMavenLocal
```

This will yield ```4.6.6-SNAPSHOT``` artifacts in your local directory.

In addition to building the branch, this command also builds the Swing NetCDF-Java Tools UI, which can be started and used to browse NetCDF/GRIB2 files with:
```
java -Xmx1024m -jar build/libs/toolsUI-4.6.6-SNAPSHOT.jar
```

Changes now merged into ```master``` include:
* Support for reading GRIB2 GDS template 32769.
* Fixes for reading the related rotated latitude/longitude GRIB2 GDS template 1.
* Support for presenting rotated latitude/longitude GRIB2 grids as a [CF Conventions compliant rotated pole grid](http://cfconventions.org/Data/cf-conventions/cf-conventions-1.7/build/ch05s06.html).
* More flexible support for GRIB2 FSL and NCEP level codes whose presence in RAP native grid files was not anticipated by the authors of GRIB2 support on NetCDF-Java.


### GeoTools

Check out and build the GeoTools ```rap-native-grid``` branch:  
https://github.com/bencaradocdavies/geotools/tree/rap-native-grid
```
mvn -llr -nsu -DskipTests -Dall clean install
```
Changes in this branch:
* Dependency on NetCDF-Java custom local build ```4.6.6-SNAPSHOT```.
* Support for NetCDF files with rotated pole projections. This includes RAP native grid GRIB2 files, which are read by NetCDF-Java and presented to GeoTools using the NetCDF-Java CDM API.


### GeoWebCache

Check out and build the GeoWebCache ```master``` branch:  
https://github.com/GeoWebCache/geowebcache
```
mvn -llr -nsu -DskipTests clean install
```


### GeoServer

Check out and build the GeoServer ```rap-native-grid``` branch:  
https://github.com/bencaradocdavies/geoserver/tree/rap-native-grid
```
cd src
mvn -llr -nsu -DskipTests -Prelease clean install
mvn -llr -nsu assembly:attached
```
Built artifacts (zip file) can be found in ```src/target/release```.

Changes in this branch:
* Dependency on NetCDF-Java custom local build ```4.6.6-SNAPSHOT```.
* Fix for WCS output dimension handling.


## Install GeoServer

This example uses:

* GeoServer platform-independent binary
* GRIB plugin to read grib files
* NetCDF-out plugin to deliver NetCDF via WCS.

In ```bash``` on Linux:
```
ZIP_DIR=/path/to/geoserver/zip/files
unzip $ZIP_DIR/geoserver-2.10-SNAPSHOT-bin.zip
(
    cd geoserver-2.10-SNAPSHOT/webapps/geoserver/WEB-INF/lib
    unzip -o $ZIP_DIR/geoserver-2.10-SNAPSHOT-grib-plugin.zip
    unzip -o $ZIP_DIR/geoserver-2.10-SNAPSHOT-netcdf-out-plugin.zip
)
cd geoserver-2.10-SNAPSHOT
```

## Start GeoServer

GeoServer ```2.10-SNAPSHOT``` requires Java 8.

In ```bash``` on Linux:
```
JAVA_OPTS="-Xmx1024m" bin/startup.sh
```
(The extra heap may not be necessay.)

## Data

[Latest RAP WRF native grid GRIB2 files from NOAA ESRL THREDDS](http://esrl.noaa.gov/gsd/thredds/catalog/rap/full/wrfnat/catalog.html)

### ```cf-standard-name-table.xml```

To be remove the ```ERROR [netcdf.layer]``` with ```SAXParseException``` on GeoServer startup, install the CF Conventions [cf-standard-name-table.xml](http://cfconventions.org/Data/cf-standard-names/28/src/cf-standard-name-table.xml) by copying it into the the top level of the GeoServer data directory..

## Configuration
Navigate to the [GeoServer web interface on localhost:8080](http://localhost:8080/geoserver/web/).

Login with the default username/password of admin/geoserver


### Workspace

Workspaces / Add new workspace:
* Name: rap  
* Namespace URI: http://rapidrefresh.noaa.gov/ (arbitrary so why not point home)
* (Optional but convenient) Select the Default Workspace checkbox
* Press Submit


## Stores and services

Configuration of stores and services differs for a single data file or an ImageMosaic time series of data files:

* [Single file](RAP-Native-Grid-Single-File)
* [ImageMosaic time series](RAP-Native-Grid-ImageMosaic)
