# GeoServer support for RAP native grid GRIB2 files

![image](states-on-temperature.png)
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
* Imagemosaic has not yet been tested.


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
mvn -nsu -DskipTests -Dall clean install
```
Changes in this branch:
* Dependency on NetCDF-Java custom local build ```4.6.6-SNAPSHOT```.
* Support for NetCDF files with rotated pole projections. This includes RAP native grid GRIB2 files, which are read by NetCDF-Java and presented to GeoTools using the NetCDF-Java CDM API.


### GeoWebCache

Check out and build the GeoWebCache ```master``` branch:  
https://github.com/GeoWebCache/geowebcache
```
mvn -nsu -DskipTests clean install
```


### GeoServer

Check out and build the GeoServer ```rap-native-grid``` branch:  
https://github.com/bencaradocdavies/geoserver/tree/rap-native-grid
```
cd src
mvn -nsu -DskipTests -Prelease clean install
mvn -nsu assembly:attached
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

### Store

The GeoServer web interface requires GRIB2 files to have a recognised GRIB2 file extension such as ```.grib2```. A symbolic link will work and the link target will be used for all operations.

Stores / Add new store then Raster data sources / GRIB: 
* Workspace: rap  
* Data source name: rap00 (could be anything)  
* URL: (browse to file)  
* Press Save.

Wait for coverage indices to be created. This took six minutes and 40 seconds on a low-power desktop computer.


### Layer

Choose ```Temperature_surface``` and follow the Publish link

Minimal required SRS setup (does not matter but must be set):

* Set the Declared SRS by pressing the Find button and searching for 4326.  

* Select Reproject native to declared  .

* Leave the Lat/Lon Bounding Box as -180/-90/180/90 because Lat/Lon bounding boxes do not work well for rasters over the north pole.

* Press Save.


### Style

Styles / New  style and add one called "temperature" with this content (everything else as default) and press Submit:

```
<?xml version="1.0" encoding="ISO-8859-1"?>
<StyledLayerDescriptor version="1.0.0" 
    xsi:schemaLocation="http://www.opengis.net/sld StyledLayerDescriptor.xsd" 
    xmlns="http://www.opengis.net/sld" 
    xmlns:ogc="http://www.opengis.net/ogc" 
    xmlns:xlink="http://www.w3.org/1999/xlink" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <NamedLayer>
    <Name>temperature</Name>
    <UserStyle>
      <Title>Temperature (K)</Title>
      <FeatureTypeStyle>
        <Rule>
          <RasterSymbolizer>
            <ColorMap>
              <ColorMapEntry color="#000000" quantity="212" opacity="0" />
              <ColorMapEntry color="#000000" quantity="213" />
              <ColorMapEntry color="#000000" quantity="243" />
              <ColorMapEntry color="#FF0000" quantity="273" />
              <ColorMapEntry color="#FFFF00" quantity="303" />
              <ColorMapEntry color="#FFFFFF" quantity="333" />
              <ColorMapEntry color="#FFFFFF" quantity="363" />
              <ColorMapEntry color="#FFFFFF" quantity="364" opacity="0" />
            </ColorMap>
          </RasterSymbolizer>
        </Rule>
      </FeatureTypeStyle>
    </UserStyle>
  </NamedLayer>
</StyledLayerDescriptor>
```

Note that this is a naïve ColorMap and production should use perceptually uniform colormaps. See the [discussion and examples in the Matplotlib user manual](http://matplotlib.org/users/colormaps.html).

In Layers:
* Select ```rap:Temperature_surface```
* Select the Publishing tab
* Change the Default style to ```temperature```
* Press Save


### Layer group

A layer group is an easy way of layering the well-known ```topp:states``` layer on the RAP native grid ```Temperature_surface``` to see if they line up.

Layer Groups / Add new layer group:
* Name: ```states-on-temperature``` 
* Add layer ```Temperature_surface``` 
* Add layer ```states```  
* Set Bounds to -4000000 / 1000000 / 4000000 / 8000000
* Set the CRS to ```EPSG:42103```, a Lambert conformal conic projection with standard parallels at 33 and 45 degrees North. GeoServer is shipped with this unofficial definition:
```
42103=PROJCS["WGS 84 / LCC USA",GEOGCS["WGS 84",DATUM["WGS_1984",SPHEROID["WGS_1978",6378135,298.26]],PRIMEM["Greenwich",0],UNIT["Decimal_Degree",0.0174532925199433]],PROJECTION["Lambert_Conformal_Conic_2SP"],PARAMETER["central_meridian",-100.0],PARAMETER["latitude_of_origin",0],PARAMETER["standard_parallel_1",33.0],PARAMETER["standard_parallel_2",45.0],UNIT["Meter",1]]
```
* Press Save.

## WMS from single file

Now view the ```states-on-temperature``` layer group.

Layer Preview / states-on-temperature and choose PNG in the dropdown:  
[WMS 1.1.0 GetMap on localhost:8080](http://localhost:8080/geoserver/wms?service=WMS&version=1.1.0&request=GetMap&layers=states-on-temperature&styles=&bbox=-4000000.0,1000000.0,4000000.0,8000000.0&width=768&height=672&srs=EPSG:42103&format=image%2Fpng)

![states-on-temperature.png](states-on-temperature.png)

## WCS from single file


### Capabilities

Request: [```localhost:8080``` WCS 2.0.1 GetCapabilities](http://localhost:8080/geoserver/wcs?service=WCS&version=2.0.1&request=GetCapabilities)

Contains:

```
<wcs:CoverageSummary>
<wcs:CoverageId>rap__Temperature_surface</wcs:CoverageId><wcs:CoverageSubtype>RectifiedGridCoverage</wcs:CoverageSubtype>
<ows:WGS84BoundingBox>
<ows:LowerCorner>-180.0 -90.0</ows:LowerCorner>
<ows:UpperCorner>180.0 90.0</ows:UpperCorner>
</ows:WGS84BoundingBox>
<ows:BoundingBox crs="http://www.opengis.net/def/crs/EPSG/0/EPSG:4326">
<ows:LowerCorner>-180.0 -90.0</ows:LowerCorner>
<ows:UpperCorner>180.0 90.0</ows:UpperCorner>
</ows:BoundingBox>
</wcs:CoverageSummary>
```

### NetCDF-3 output

Request: [```localhost:8080``` WCS 2.0.1 GetCoverage for```rap__Temperature_surface``` in NetCDF-3 (```EPSG:42103```)](http://localhost:8080/geoserver/wcs?service=WCS&version=2.0.1&request=GetCoverage&coverageid=rap__Temperature_surface&format=application/x-netcdf&outputcrs=http://www.opengis.net/def/crs/EPSG/0/42103)

Output: [rap__Temperature_surface.nc](rap__Temperature_surface.nc)

Output of ```ncdump -h rap__Temperature_surface.nc```:
```
netcdf rap__Temperature_surface {
dimensions:
	y = 834 ;
	x = 953 ;
variables:
	float y(y) ;
		y:long_name = "y coordinate of projection" ;
		y:units = "m" ;
		y:standard_name = "projection_y_coordinate" ;
	float x(x) ;
		x:long_name = "x coordinate of projection" ;
		x:units = "m" ;
		x:standard_name = "projection_x_coordinate" ;
	float Temperature_surface(y, x) ;
		Temperature_surface:units = "K" ;
		Temperature_surface:_FillValue = NaNf ;
		Temperature_surface:grid_mapping = "lambert_conformal_conic" ;
	char lambert_conformal_conic ;
		lambert_conformal_conic:latitude_of_projection_origin = 0. ;
		lambert_conformal_conic:false_northing = 0. ;
		lambert_conformal_conic:false_easting = 0. ;
		lambert_conformal_conic:longitude_of_central_meridian = -100. ;
		lambert_conformal_conic:standard_parallel = 45., 33. ;
		lambert_conformal_conic:grid_mapping_name = "lambert_conformal_conic" ;
		lambert_conformal_conic:spatial_ref = "PROJCS[\"WGS 84 / LCC USA\", \n",
			" GEOGCS[\"WGS 84\", \n",
			" DATUM[\"WGS_1984\", \n",
			"  SPHEROID[\"WGS_1978\", 6378135.0, 298.26]], \n",
			" PRIMEM[\"Greenwich\", 0.0], \n",
			" UNIT[\"degree\", 0.017453292519943295], \n",
			" AXIS[\"Longitude\", EAST], \n",
			" AXIS[\"Latitude\", NORTH]], \n",
			" PROJECTION[\"Lambert_Conformal_Conic_2SP\"], \n",
			" PARAMETER[\"central_meridian\", -100.0], \n",
			" PARAMETER[\"latitude_of_origin\", 0.0], \n",
			" PARAMETER[\"standard_parallel_1\", 45.0], \n",
			" PARAMETER[\"false_easting\", 0.0], \n",
			" PARAMETER[\"false_northing\", 0.0], \n",
			" PARAMETER[\"scale_factor\", 1.0], \n",
			" PARAMETER[\"standard_parallel_2\", 33.0], \n",
			" UNIT[\"m\", 1.0], \n",
			" AXIS[\"x\", EAST], \n",
			" AXIS[\"y\", NORTH], \n",
			" AUTHORITY[\"EPSG\",\"42103\"]]" ;
		lambert_conformal_conic:GeoTransform = "-6910592.926608178 13588.405047763214 0.0 9671782.893228794 0.0 -12734.590890487716" ;
}
```


### NetCDF-4 output

Requires [installation of NetCDF-4 native libraries](http://docs.geoserver.org/latest/en/user/extensions/netcdf-out/nc4.html) and changing request to use```format=application/x-netcdf4```.

Request: [```localhost:8080``` WCS 2.0.1 GetCoverage ```rap__Temperature_surface``` in NetCDF-4 (```EPSG:42103```)](http://localhost:8080/geoserver/wcs?service=WCS&version=2.0.1&request=GetCoverage&coverageid=rap__Temperature_surface&format=application/x-netcdf4&outputcrs=http://www.opengis.net/def/crs/EPSG/0/42103)

Output: [rap__Temperature_surface.nc4](rap__Temperature_surface.nc4)


### Panoply

Screenshot of [rap__Temperature_surface.nc](rap__Temperature_surface.nc) viewed in [NASA Panoply](http://www.giss.nasa.gov/tools/panoply/) ([rap__Temperature_surface.nc4](rap__Temperature_surface.nc4) looks just the same but Panoply displays HDF5 metadata):

![rap__Temperature_surface.nc.panoply.png](rap__Temperature_surface.nc.panoply.png)


## WCS from ImageMosaic over time

### Configuration

[datastore.properties](datastore.properties)
```
SPI = org.geotools.data.h2.H2DataStoreFactory
database = rap
user = rap
passwd = rap
```

[indexer.xml](indexer.xml)
```
<?xml version="1.0" encoding="UTF-8"?>
<Indexer>
    <domains>
        <domain name="time">
            <attributes>
                <attribute>time</attribute>
            </attributes>
        </domain>
    </domains>
    <schemas>
        <schema name="default">
            <attributes>the_geom:Polygon,location:String,imageindex:Integer,time:java.util.Date</attributes>
        </schema>
    </schemas>
    <coverages>
        <coverage>
            <name>Pressure_surface</name>
            <schema ref="default"/>
            <domains>
                <domain ref="time"/>
            </domains>
        </coverage>
        <coverage>
            <name>Temperature_surface</name>
            <schema ref="default"/>
            <domains>
                <domain ref="time"/>
            </domains>
        </coverage>
    </coverages>
    <parameters>
        <parameter name="AuxiliaryFile" value="rap.xml"/>
        <parameter name="AbsolutePath" value="true"/>
    </parameters>
</Indexer>
```

[rap.xml](rap.xml)
```
<?xml version="1.0" encoding="UTF-8"?>
<Indexer>
    <coverages>
        <coverage>
            <name>Pressure_surface</name>
        </coverage>
        <coverage>
            <name>Temperature_surface</name>
        </coverage>
    </coverages>
    <parameters>
        <parameter name="uniqueTimeAttribute" value="true"/>
    </parameters>
</Indexer>
```

### Panoply

![rap__Pressure_surface.gif](rap__Pressure_surface.gif)

![rap__Temperature_surface.gif](rap__Temperature_surface.gif)
