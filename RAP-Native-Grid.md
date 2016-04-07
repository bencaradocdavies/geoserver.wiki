# GeoServer support for RAP native grid GRIB2 files

## Introduction

[RapidRefresh (RAP)](http://rapidrefresh.noaa.gov/) is a weather forecast model that services the continental United States: "The Rapid Refresh is the continental-scale NOAA hourly-updated assimilation/modeling system operational at NCEP."

RAPv3 native grid output is a GRIB2 file with [GDS template 32769](http://www.nco.ncep.noaa.gov/pmb/docs/grib2/grib2_temp3-32769.shtml). Despite the title, file itself is unstaggered. The grid uses a rotated latitude/longitude (also known as a rotated pole) grid that is not supported by NetCDF-Java or by GeoTools.

This page described modifications to NetCDF-Java and GeoTools that enable the consumption of RAP native grid GRIB2 files as a GeoServer raster data source and delivery of this data via GeoServer WMS and WCS.

## Status

* NetCDF-Java changes are complete but have not yet been submitted upstream. They are currently a modification of NetCDF-Java master (4.6.6-SNAPSHOT). Issues:
    * [Pending THREDDS GitHub branch changes](http://www.unidata.ucar.edu/mailing_lists/archives/netcdf-java/2016/msg00010.html)
* GeoTools changes are complete but have not yet been submitted upstream. Two outstanding issues:
    * [[GEOT-5395] Build failure in gt-grib with -Dnetcdf.version=4.6.4 or later](https://osgeo-org.atlassian.net/browse/GEOT-5395); workaround is to build GeoTools with ```-DskipTests```
    * [[GEOT-5396] Incorrect latitude_of_origin in General Oblique transform](https://osgeo-org.atlassian.net/browse/GEOT-5396); workaround is an adjustment to ```latitude_of_origin``` in code.
* GeoServer master recently underwent upgrade to Wicket 7 and Spring 4 and some issues have been encountered.
* WMS appears to work correctly as detailed below. See the well-known ```topp:states``` overlaid on ```Temperature_surface``` from RAP, rendered on a Lambert conformal conic projection with standard parallels at 33 and 45 degrees North:
![image](states-on-temperature.png)
* Testing of WCS is yet to be completed.

## Source

**Built artifacts (zip files) are available on request.**

### NetCDF-Java

NetCDF-Java is a component of THREDDS.
https://github.com/bencaradocdavies/thredds/tree/rap-native-grid

Modifications in this branch include:
* Support for reading GRIB2 GDS template 32769
* Fixes for reading the related rotated latitude/longitude GRIB2 GDS template 1
* Support for presenting rotated latitude/longitude GRIB2 grids as a [CF Conventions compliant rotated pole grid](http://cfconventions.org/Data/cf-conventions/cf-conventions-1.7/build/ch05s06.html)
* More flexible support for GRIB2 FSL and NCEP level codes whose presence in RAP native grid files was not anticipated by the authors of GRIB2 support on NetCDF-Java

Checkout the ```rap-native-grid``` branch and build with:
```
./gradlew clean assemble publishToMavenLocal -PpublishSources
```

### GeoTools

https://github.com/bencaradocdavies/geotools/tree/rap-native-grid

Build with -Dnetcdf.version=4.6.6-SNAPSHOT -DskipTests

(```-Dnetcdf.version=4.6.6-SNAPSHOT``` is not really required as currently hard coded, but will be removed soon.)

### GeoServer

There are no changes required to GeoServer. The ```rap-native-grid``` branch simply identifies the tested commit, for consistency and repeatability:

https://github.com/bencaradocdavies/geoserver/tree/rap-native-grid

Build with -Dnetcdf.version=4.6.6-SNAPSHOT (essential to get the right artifacts).
```
cd src
mvn -nsu -Dnetcdf.version=4.6.6-SNAPSHOT -Prelease clean install
mvn -nsu -Dnetcdf.version=4.6.6-SNAPSHOT assembly:attached
```
Built artifacts (zip file) can be found in ```src/target/release```.

## Installation

```
unzip /path/to/geoserver-2.9-SNAPSHOT-bin.zip
cd geoserver-2.9-SNAPSHOT/webapps/geoserver/WEB-INF/lib
unzip /path/to/geoserver-2.9-SNAPSHOT-grib-plugin.zip
unzip /path/to//geoserver-2.9-SNAPSHOT-netcdf-out-plugin.zip
# either accept or reject the duplicates
cd ../../../..
```

## Walkthough

Start GeoServer using Jetty
```
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 bin/startup.sh
```

http://localhost:8080/geoserver/web/

Login with the default username/password of admin/geoserver

Workspaces / Add new workspace
Name: rap-native
Namespace URI: http://example.org/rap-native-grid


Stores / Add new store
Raster data sources / GRIB
Workspace: rap-native
Data source name: 1534815000600.grib2
URL: (browse to file)
and Save

Choose Temperature_surface and follow the Publish link

Set the Declared SRS by pressing the Find button and searching for 4326.
Select Reproject native to declared
NAtive bounding box Compute from data

Leave the Lat/Lon Bounding Box as -180/-90/180/90 because Lat/Lon bounding boxes do not work well for rasters over the north pole.

Press Save.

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

Layers / select rap-native:Temperature_surface / select the Publishing tab / change the Default style to temperature and hit Save

Layer Groups / Add new layer group / states-on-temperature
Add layer Temperature_surface
Add layer states

Bounds -4000000/1000000/4000000/8000000

42103=PROJCS["WGS 84 / LCC USA",GEOGCS["WGS 84",DATUM["WGS_1984",SPHEROID["WGS_1978",6378135,298.26]],PRIMEM["Greenwich",0],UNIT["Decimal_Degree",0.0174532925199433]],PROJECTION["Lambert_Conformal_Conic_2SP"],PARAMETER["central_meridian",-100.0],PARAMETER["latitude_of_origin",0],PARAMETER["standard_parallel_1",33.0],PARAMETER["standard_parallel_2",45.0],UNIT["Meter",1]]

### WMS

Layer Preview / states-on-temperature and choose PNG in the dropdown:
http://localhost:8080/geoserver/wms?service=WMS&version=1.1.0&request=GetMap&layers=states-on-temperature&styles=&bbox=-4000000.0,1000000.0,4000000.0,8000000.0&width=768&height=672&srs=EPSG:42103&format=image%2Fpng

![states-on-temperature.png](states-on-temperature.png)

### WCS

http://localhost:8080/geoserver/wcs?service=WCS&version=2.0.1&request=GetCapabilities

Contains:

```
<wcs:CoverageSummary>
<wcs:CoverageId>rap-native__Temperature_surface</wcs:CoverageId>
<wcs:CoverageSubtype>RectifiedGridCoverage</wcs:CoverageSubtype>
<ows:WGS84BoundingBox>
<ows:LowerCorner>-180.0 -90.0</ows:LowerCorner>
<ows:UpperCorner>180.0 90.0</ows:UpperCorner>
</ows:WGS84BoundingBox><ows:BoundingBox crs="http://www.opengis.net/def/crs/EPSG/0/EPSG:4326">
<ows:LowerCorner>-180.0 -90.0</ows:LowerCorner>
<ows:UpperCorner>180.0 90.0</ows:UpperCorner>
</ows:BoundingBox>
</wcs:CoverageSummary>
```

echo '1000002=PROJCS["RAPv3 Native Grid", GEOGCS["RAPv3 Native Grid GEOGCS",DATUM["WGS_1984",SPHEROID["WGS 84",6378137,298.257223563],TOWGS84[0,0,0]],PRIMEM["Greenwich",0,AUTHORITY["EPSG","8901"]],UNIT["degree",0.0174532925199433,AUTHORITY["EPSG","9108"]],AXIS["Longitude", EAST],AXIS["Latitude", NORTH]],PROJECTION["General_Oblique"],PARAMETER["central_meridian", -106],PARAMETER["latitude_of_origin", 36],PARAMETER["scale_factor", 1.0],PARAMETER["false_easting", 0.0],PARAMETER["false_northing", 0.0],UNIT["degree", 1.0],AUTHORITY["EPSG","1000002"]]' >> data_dir/user_projections/epsg.properties

echo '1000002=PROJCS["RAPv3 Native Grid", GEOGCS["RAPv3 Native Grid GEOGCS",DATUM["WGS_1984",SPHEROID["WGS 84",6378137,298.257223563],TOWGS84[0,0,0]],PRIMEM["Greenwich",0,AUTHORITY["EPSG","8901"]],UNIT["degree",0.0174532925199433,AUTHORITY["EPSG","9108"]],AXIS["Longitude", EAST],AXIS["Latitude", NORTH]],PROJECTION["General_Oblique"],PARAMETER["central_meridian", -106],PARAMETER["latitude_of_origin", 36],PARAMETER["scale_factor", 1.0],PARAMETER["false_easting", 0.0],PARAMETER["false_northing", 0.0],UNIT["degree", 1.0],AUTHORITY["EPSG","1000002"]]' >> data_dir/user_projections/epsg.properties


http://localhost:8080/geoserver/wcs?service=WCS&version=2.0.1&request=DescribeCoverage&coverageid=rap-native:Temperature_surface

echo '1000003=PROJCS["rotated_latitude_longitude", GEOGCS["unknown", DATUM["unknown", SPHEROID["unknown", 6371229.0, 0.0]], PRIMEM["Greenwich", 0.0], UNIT["degree", 0.017453292519943295], AXIS["Geodetic longitude", EAST], AXIS["Geodetic latitude", NORTH]], PROJECTION["General_Oblique"], PARAMETER["central_meridian", -106.0], PARAMETER["latitude_of_origin", 36.0], PARAMETER["scale_factor", 1.0], PARAMETER["false_easting", 0.0], PARAMETER["false_northing", 0.0], UNIT["m", 1.0], AXIS["Easting", EAST], AXIS["Northing", NORTH], AUTHORITY["EPSG","1000003"]]' >> data_dir/user_projections/epsg.properties

echo '1000003=PROJCS["rotated_latitude_longitude", GEOGCS["unknown", DATUM["unknown", SPHEROID["unknown", 6371229.0, 0.0]], PRIMEM["Greenwich", 0.0], UNIT["degree", 0.017453292519943295], AXIS["Geodetic longitude", EAST], AXIS["Geodetic latitude", NORTH]], PROJECTION["General_Oblique"], PARAMETER["central_meridian", -106.0], PARAMETER["latitude_of_origin", 36.0], PARAMETER["scale_factor", 1.0], PARAMETER["false_easting", 0.0], PARAMETER["false_northing", 0.0], UNIT["m", 1.0], AXIS["Easting", EAST], AXIS["Northing", NORTH], AUTHORITY["EPSG","1000003"]]' >> data_dir/user_projections/netcdf.projections.properties
