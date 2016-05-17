# GeoServer support for RAP native grid GRIB2 files: WCS from an ImageMosaic over time

## Configuration

First complete the configuration describe in [GeoServer support for RAP native grid GRIB2 files](RAP-Native-Grid).

## Projection

Place [netcdf.projections.properties](rap-native-grid/netcdf.projections.properties) in the ```user_projections``` subdirectory of the GeoServer data directory:
```
1000003=PROJCS["rotated_latitude_longitude", GEOGCS["unknown", DATUM["unknown", SPHEROID["unknown", 6371229.0, 0.0]], PRIMEM["Greenwich", 0.0], UNIT["degree", 0.017453292519943295], AXIS["Geodetic longitude", EAST], AXIS["Geodetic latitude", NORTH]], PROJECTION["Rotated_Pole"], PARAMETER["central_meridian", -106.0], PARAMETER["latitude_of_origin", 54.0], PARAMETER["scale_factor", 1.0], PARAMETER["false_easting", 0.0], PARAMETER["false_northing", 0.0], UNIT["m", 1.0], AXIS["Easting", EAST], AXIS["Northing", NORTH],AUTHORITY["EPSG","1000003"]]
```
* Th units are incorrect but to not matter.

## Data

[datastore.properties](rap-native-grid/datastore.properties)
```
SPI = org.geotools.data.h2.H2DataStoreFactory
database = rap
user = rap
passwd = rap
```

[indexer.xml](rap-native-grid/indexer.xml)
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

[rap.xml](rap-native-grid/rap.xml)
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

## Panoply

![rap__Pressure_surface.gif](rap-native-grid/rap__Pressure_surface.gif)

![rap__Temperature_surface.gif](rap-native-grid/rap__Temperature_surface.gif)
