# GeoServer support for RAP native grid GRIB2 files: WCS from an ImageMosaic over time

## Configuration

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
