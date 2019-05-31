# WSF plugin for SmartMet Server

## Table of Contents

* [Introduction](#introduction)
  * [WFS Requests](#wfs-requests)
* [Using the WFS Interface](#using-the-wfs-interface)
  * [Showing Available Stored Queries](#showing-available-stored-queries)
  * [Showing Parameters for a Stored Query](#showing-parameters-for-a-stored-query)
  * [Making a HTTP Request](#making-a-http-request)
* [Configuring Stored Queries](#configuring-stored-queries)
* [Configuring the WFS plugin](#configuring-the-wfs-plugin)
  * [SmartMet Server's main configuration file](#smartmet-server's-main-configuration-file)
  * [WFS plugin's configuration file](#wfs-plugin's-configuration-file)
    * [CRS](#CRS)
    * [featuresDir](#featuresDir)

## Introduction

The WFS plugin offers a convenient way to fetch the meteorological, climatological and geographical data  over the Web using the HTTP protocol. The WFS plugin fetches this data from the SmartMet Server engines such as  QEngine, ObsEngine, GeoEngine, etc. The data is delivered in the XML format.

The WFS plugin meets the requirements of the [INSPIRE (Infrastructure for spatial information in the European Community)](http://inspire.ec.europa.eu/) compliant interfaces. The following links give the details of the INSPIRE workprogramme, the technical guidance and data specification of INSPIRE.

* [INSPIRE Workprogramme: Data Specifications](http://inspire.ec.europa.eu/index.cfm/pageid/2/list/5)
* [Technical Guidance for the implementation of INSPIRE Download Services (PDF)](http://inspire.ec.europa.eu/documents/Network_Services/Technical_Guidance_Download_Services_v3.1.pdf)
* [Data Specification on Atmospheric Conditions and Meteorological Geographical Features–Technical Guidelines (PDF)](http://inspire.ec.europa.eu/documents/Data_Specifications/INSPIRE_DataSpecification_AC-MF_v3.0.pdf)

The WFS plugin implements the  [Web Feature Service (WFS) interface](http://docs.geoserver.org/latest/en/user/services/wfs/reference.html) specified by [Open Geospatial Consortium, Inc.](http://www.opengeospatial.org). This interface is described in detail in the [Web Feature Service interface standard](http://www.opengeospatial.org/standards/wfs).  

In this document we describe the basic usage and the configuration of the WFS service with SmartMet Server.

## WFS Request Types

The WFS interface standard defines the various request types. Not all of them are implemented in the SmartMet Server plugin.

The requests can be sent to the WFS interface in different ways. The simplest way to send a WFS request is to use an HTTP GET message so that all necessary parameters can be given in the URL. In the WFS standard this type of request is known as a _keyword-value pair (KVP) request_.

Another way to send a request is to use an HTTP POST message so that the actual WFS request is delivered in XML format in the content part of the HTTP message. In this document we use only KVP requests.

The WFS interface defines the following requests (note that the SmartMet Server's WFS plugin may not support all of them):

* GetCapabilities (discovery operation)
* ListStoredQueries (stored query operation)
* DescribeStoredQueries (stored query operation)
* DescribeFeatureType (discovery operation)
* GetPropertyValue (query operation)
* GetFeature (query operation)
* GetFeatureWithLock (query & locking operation)
* LockFeature (locking operation)
* Transaction (transaction operation)
* CreateStoredQuery (stored query operation)
* DropStoredQuery (stored query operation)

Use the _GetCapabilities_ request to list all of the request types supported by the interface.

```text
http://data.fmi.fi/wfs?request=GetCapabilities
```

The _GetCapabilities_ request returns a lot of information about the capabilities of the current WFS implementation.
The [Web Feature Service interface standard](http://www.opengeospatial.org/standards/wfs) provides more information about the response to this request.

## Using the WFS Interface

The WFS interface is located at url `/wfs` (or as defined in the configuration).

To make a WFS request through the interface define the request in the query string field `request`. For _GetCapabilities_ request the query string would be `?request=GetCapabilities`

The SmartMet Server WFS plugin is specially designed for the _stored queries_ so that large data sets can be treated effectively.

The basic steps needed to use the WFS interface are:

* List stored queries provided by the WFS interface
* List which parameters (eg. query string fileds) the stored query supports
* Fetch data using the stored query and parameters

### Showing Available Stored Queries

Using the _ListStoredQueries_ request, we can find out the available stored queries in the current WFS interface.

```text
http://data.fmi.fi/wfs?request=ListStoredQueries
```

The response contains a list of available queries and links to the XML schemas related to these queries.

In the response a `<StoredQuery>` block is returned for each available stored query. Value for the attribute `id` is then used for retrieving the actual data. In the following example the `fmi::forecast::ecmwf::surface::coverage::temperature` is the id for retrieving something titled `Weather parameter coverage as GML-contours`. What this actually does is up to the configuration of this stored query.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ListStoredQueriesResponse xmlns="http://www.opengis.net/wfs/2.0"
  xmlns:inspire_common="http://inspire.ec.europa.eu/schemas/common/1.0"
  xmlns:ef="http://inspire.ec.europa.eu/schemas/ef/3.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.opengis.net/wfs/2.0 http://schemas.opengis.net/wfs/2.0/wfs.xsd
  http://inspire.ec.europa.eu/schemas/common/1.0 http://inspire.ec.europa.eu/schemas/common/1.0/common.xsd
  http://inspire.ec.europa.eu/schemas/ef/3.0 http://inspire.ec.europa.eu/schemas/ef/3.0/EnvironmentalMonitoringFacilities.xsd">
  <StoredQuery id="fmi::forecast::ecmwf::surface::coverage::temperature">
    <Title>Weather parameter coverage as GML-contours</Title>
    <ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"
    xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0
    http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:GridSeriesObservation
    </ReturnFeatureType>
  </StoredQuery>
  <StoredQuery id="fmi::forecast::ecmwf::surface::coverage::wind">
    <Title>Weather parameter coverage as GML-contours</Title>
    <ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"
          xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0
          http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:GridSeriesObservation
    </ReturnFeatureType>
  </StoredQuery>
  <StoredQuery id="fmi::forecast::ecmwf::surface::isoline::pressure">
    <Title>Pressure isolines as GML-contours</Title>
    <ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"
    xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0
    http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:GridSeriesObservation
    </ReturnFeatureType>
  </StoredQuery>
</ListStoredQueriesResponse>
```

### Showing Parameters for a Stored Query

Using the request _DescribeStoredQueries_, the details of a stored query can be obtained. The example below shows how to find out more information about a stored query with the id `fmi::forecast::ecmwf::surface::coverage::temperature` found in the previous step.

```text
http://data.fmi.fi/wfs?request=DescribeStoredQueries&storedquery_id=fmi::forecast::ecmwf::surface::coverage::temperature
```

The response contains a list of parameters that can be used with the above query when retrieving the actual data. For each parameter there is a `<Parameter>` block that contains the name and data type for the parameter. In this example there is a parameter named `starttime` and it is of type `dateTime`. There _should_ be a description in blocks `<Title>` andhow this parameter affects the results of the query when it's done.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<DescribeStoredQueriesResponse xmlns="http://www.opengis.net/wfs/2.0
http://www.opengis.net/gml/3.2 http://schemas.opengis.net/gml/3.2.1/gml.xsd">
<StoredQueryDescription id="fmi::forecast::ecmwf::surface::coverage::temperature">
  <Title>Weather parameter coverage as GML-contours</Title>
  <Abstract>
    Weather parameter forecast for an area returned in GML-contours. Contours are polygons. Area can be specified as bbox parameter.
  </Abstract>
  <Parameter name="starttime" type="dateTime">
    <Title>Begin of the time interval</Title>
    <Abstract>Parameter begin specifies the begin of time interval in ISO-format (for example 2012-02-27T00:00:00Z).</Abstract>
  </Parameter>
  <Parameter name="origintime" type="dateTime">
    <Title>Analysis time</Title>
    <Abstract>Analysis time specifies the time of analysis in ISO-format (for example 2012-02-27T00:00:00Z).</Abstract>
  </Parameter>
  <Parameter name="endtime" type="dateTime">
    <Title>End of time interval</Title>
    <Abstract>End of time interval in ISO-format (for example 2012-02-27T00:00:00Z).</Abstract>
  </Parameter>
  <Parameter name="timestep" type="int">
    <Title>The time step of data in minutes</Title>
    <Abstract>The time step of data in minutes. Notice that timestep is calculated from start of the ongoing hour or day. </Abstract>
  </Parameter>
  <Parameter name="timesteps" type="int">
    <Title>Number of timesteps</Title>
    <Abstract>Number of timesteps in result set.</Abstract>
  </Parameter>
  <Parameter name="crs" type="xsi:string">
    <Title>Coordinate projection to use in results</Title>
    <Abstract> Coordinate projection to use in results. For example EPSG::3067</Abstract>
  </Parameter>
  <Parameter name="bbox" type="xsi:string">
    <Title>Bounding box of area for which to return data.</Title>
    <Abstract>Bounding box of area for which to return data (lon,lat,lon,lat). For example 21,61,22,62</Abstract>
  </Parameter>
  <Parameter name="timezone" type="xsi:string">
    <Title>Time zone</Title>
    <Abstract>Time zone of the time instant of the data point in the form Area/Location (for example America/Costa_Rica). Default value is UTC.
  </Abstract>
  </Parameter>
  <QueryExpressionText xmlns:wfs_001="http://inspire.ec.europa.eu/schemas/omso/3.0"
  xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd"
  returnFeatureTypes="wfs_001:GridSeriesObservation"
  language="urn:ogc:def:queryLanguage:OGC-WFS::WFS_QueryExpression"
  isPrivate="true"/>
</StoredQueryDescription>
</DescribeStoredQueriesResponse>
```

### Making a HTTP Request

To get data with a stored query use the _GetFeature_ request with a field `storedquery_id` that has the same value as attribute `id` in the _ListStoredQueries_ response. Set rest of the query string fields as necessary with parameters defined in previous step.

Some of the parameters are mandatory, some are not. It should be included in the description if the parameter has some default value, but usually it is not. To fix this, the stored query's configuration file (see [Configuring Stored Queries](Configuring-Stored-Queries)) needs to be updated.

The example here has

* `request` set to `GetFeature` to fetch a certain stored query
* `storedquery_id` defines stored query to use as `fmi::forecast::ecmwf::surface::coverage::temperature`
* `bbox` defines area limited by coordinates `21,66` and `22,6`
* `starttime` set to date and time `2016-05-09T09:00:00Z`
* `endtime` set to date and time `2016-05-09T09:00:00Z`

The endtime here is the same as starttime, so only a single moment in time (timestep) is requested.

```text
http://data.fmi.fi/wfs?request=GetFeature&storedquery_id=fmi::forecast::ecmwf::surface::coverage::temperature	&bbox=21,66,22,6&starttime=2016-05-09T09:00:00Z&endtime=2016-05-09T09:00:00Z
```

The response could look something like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<wfs:FeatureCollection timeStamp="2016-05-12T06:50:57Z" numberMatched="2" numberReturned="2" xmlns:wfs="http://www.opengis.net/wfs/2.0" >
  <!-- One member per time and parameter type -->
  <wfs:member>
    <omso:GridSeriesObservation gml:id="wfs-member-1">
      <om:phenomenonTime>	<gml:TimeInstant gml:id="phenomenon-time-wfs-member-1">
        <gml:timePosition>2016-05-09T09:00:00Z</gml:timePosition> <!-- Data time stamp -->
      </gml:TimeInstant></om:phenomenonTime>
      <om:resultTime> <!-- Model analysis time -->
        <gml:TimeInstant gml:id="result-time-wfs-member-1"><gml:timePosition>2016-05-12T06:50:57Z</gml:timePosition></gml:TimeInstant>
      </om:resultTime>
      <om:procedure xlink:href="http://xml.fmi.fi/inspire/process/hirlam_pressurelevels"/>
      <om:parameter>
        <om:NamedValue>
          <om:name xlink:href="http://inspire.ec.europa.eu/codeList/ProcessParameterValue/value/numericalModel/analysisTime"/>
          <om:value><gml:TimeInstant gml:id="analysis-time-wfs-member-1">
            <gml:timePosition>2016-05-11T12:00:00Z</gml:timePosition>
          </gml:TimeInstant></om:value>
        </om:NamedValue>
      </om:parameter>
      <om:observedProperty xlink:href="http://127.0.0.1:8080/meta?observableProperty=forecast&amp;param=temperature"/>
      <om:featureOfInterest>
        <sams:SF_SpatialSamplingFeature gml:id="spatial-sampling-feature-wfs-member-1">
          <sam:sampledFeature/> <!-- Sampling feature is actually a requested bbox -->
          <sams:shape>
            <gml:Polygon gml:id="spatial-sampling-feature-requested-bounding-box-wfs-member-1">
              <gml:exterior><gml:LinearRing><gml:coordinates>
              61.000000,21.000000 62.000000,21.000000 62.000000,22.000000 61.000000,22.000000 61.000000,21.000000
              </gml:coordinates></gml:LinearRing></gml:exterior>
            </gml:Polygon>
          </sams:shape>
        </sams:SF_SpatialSamplingFeature>
      </om:featureOfInterest>
      <om:result>
        <fmicov:phenomenonArea dateTime="2016-05-09T09:00:00Z" parameter="Temperature" unit="C" low="1" high="9" srsDimension="2"
        gml:id="fmicov-phenomenon-area-wfs-member-1-Temperature" srsName="http://www.opengis.net/def/crs/EPSG/0/4326">
          <gml:surfaceMember>
            <gml:Surface gml:id="fmicov-phenomenon-area-Temperature-wfs-member-1-surface-member-1">
              <gml:patches><gml:PolygonPatch> <!-- exterior ring -->
                <gml:exterior><gml:LinearRing><gml:coordinates>
                61.000000 21.000000,62.000000 21.000000,62.000000 21.224317,62.000000
                21.224317,61.982857 21.238757,61.968421 21.255904,61.927957 21.283869,61.900000
                21.332396,61.885965 21.341893,61.866667 21.355932,61.818391 21.374328,61.800000
                21.413091,61.565714 21.421665,61.500000 21.455960,61.479775 21.376163,61.467857
                21.355932,61.439175 21.316746,61.400000 21.298340,61.363158 21.292757,61.325000
                21.191181,61.146154 21.155877,61.129268 21.126600,61.100000 21.109710,61.000000
                21.110864,61.000000 21.000000
                </gml:coordinates></gml:LinearRing></gml:exterior>
              </gml:PolygonPatch></gml:patches>
            </gml:Surface>
          </gml:surfaceMember>
        </fmicov:phenomenonArea>
      </om:result>
    </omso:GridSeriesObservation>
  </wfs:member>
</wfs:FeatureCollection>
```

## Configuring Stored Queries

For each stored query a separate configuration file is required.
See page [Configuring Stored Queries](Configuring-Stored-Queries) for help.

## Configuring the WFS plugin

In order to use the WFS plugin we need to edit two configuration files. These files are the main configuration file of the SmartMet Server environment and the WFS plugin specific configuration file.

### SmartMet Server's main configuration file

This documentation describes the usage of WFS-plugin and further details of the main configuration file is out of its scope. The main configuration file is by default named as `smartmet.conf`. In this configuration file is defined which plugins and engines are in use and which configuration files these plugins and engines are using.

In order to use the WFS plugin edit SmartMet Servvers main configuration file as follows.

Add `wfs` entry `plugins` attribute

```javascript
plugins = [
  "wfs"
]
```

Add required engines QEngine, GeoEngine, ObsEngine, GIS and Contour in the `engines` attribute. Notice that the `geoengine` entry must be before the `obsengine` entry because of some linking reasons such as ObsEngine uses GeoEngine's functions. These engines must also be installed on the system.

```javascript
engines = [
  "qengine",
  "geoengine",
  "obsengine",
  "gis",
  "contour"
]
```

Add a dedicated configuration entry for the WFS plugin in the main configuration file `smartmet.conf` and define file path of the WFS plugin configuration file.

```javascript
wfs
{
  configfile = "/etc/smartmet/plugins/wfs.conf"
}
```

### WFS plugin's configuration file

The filename and the location of the WFS configuration file is defined in the [main configuration file](#smartmet-server's-main-configuration-file).

A typical WFS configuration file looks like this:

```javascript
url = "/wfs";
languages = [ "eng", "fin" ];
debugLevel = 0;
storedQueryRestrictions = true;
storedQueryConfigDirs = [
  "/etc/smartmet/plugins/wfs/opendata_stored_queries",
  "/etc/smartmet/plugins/wfs/commercial_stored_queries"
];
storedQueryTemplateDir = "/etc/smartmet/plugins/wfs/templates";
xmlGrammarPoolDump = "/etc/smartmet/plugins/wfs/XMLGrammarPool.dump";
cacheSize = 1000;
cacheTimeConstant = 60;
validateXmlOutput = false;
enableDemoQueries = false;
featuresDir = "/etc/smartmet/plugins/wfs/features";
crsDefinitionDir = "/etc/smartmet/plugins/wfs/crs";
geoserverConnStr = "dbname=xxxxxx  user=xxxx password=xxxxxxxxxx host=demohost.fmi.fi";
getCapabilitiesTemplate = "capabilities.c2t";
listStoredQueriesTemplate = "list_stored_queries.c2t";
describeStoredQueriesTemplate = "describe_stored_queries.c2t";
featureTypeTemplate = "feature_type.c2t";
exceptionTemplate = "exception.c2t";
ctppDumpTemplate = "hash_dump_html.c2t";

CRS : (
{
  name  = "WGS84";
  epsg = 4326;
  swapCoord = true;
  projEpochUri = "http://xml.fmi.fi/gml/crs/compoundCRS.php?crs=4326&amp;time=unixtime";
  projUri = "http://www.opengis.net/def/crs/EPSG/0/4326";
},
{
  name = "WGS 84 / Pseudo-Mercator";
  epsg = 3857;
  projEpochUri = "http://xml.fmi.fi/gml/crs/compoundCRS.php?crs=3857&amp;time=unixtime";
  projUri = "http://www.opengis.net/def/crs/EPSG/0/3857";
}
);

typename-storedquery-mapping : (
{
  type_name = "wp:DrizzlePrecipitation";
  stored_queries = "fmi::forecast::ecmwf::winterweather::drizzleprecipitation";
},
{
  type_name = "wp:RainPrecipitation";
  stored_queries = "fmi::forecast::ecmwf::winterweather::rainprecipitation";
},
{
  stored_queries = "fmi::forecast::ecmwf::winterweather::sleetprecipitation";
},
{
  type_name = "wp:SnowPrecipitation";
  stored_queries = "fmi::forecast::ecmwf::winterweather::snowprecipitation";
},
{
  type_name = "wp:WinterWeatherGeneralContours";
  stored_queries = "fmi::forecast::ecmwf::winterweather::general::contours";
}
);
```

The table below describes the configuration attributes that can be  used in the configuration file.

Plugin's configuration file

| Attribute                       | Type     | Description  |
|---------------------------------|----------|--------------|
| `url`                           | string   | The URL (or actually the URL path) of the plugin (for example "/wfs").|
| `languages`                     | string[] | An array of the supported languages ("eng", "fin", "swe", etc.). The first language in the array is used as the default language. At least 1 language must be specified.|
| `storedQueryConfigDirs`         | string[] | An array of directories where the stored query configuration files are searched. All "*.conf" files in these directories are read and interpreted as a stored query configuration. If these configuration files contains errors (parsing fails, mandatory parameters are missing, etc.) then the SmartMet server does not start.|
| `storedQueryTemplateDir`        | string   | The directory where the [CTPP](http://ctpp.havoc.ru/en/) templates are searched. This directory is used for looking up the CTPP template files when the relative path of the template files is specified.|
| `storedQueryRestrictions`       | boolean  | This attribute defines whether the stored query restrictions (e.g. check time interval, max stations in result) should be used. The default is true.|
| [`featuresDir`](#featuresDir)   | string   | The directory of the features description files.|
| `crsDefinitionDir`              | string   | The directory of the CRS files.|
| `xmlGrammarPoolDump`            | string   | The directory for the Xerces-C grammar pool dump file. This file can be generated by the helper program included with the WFS plugin. The WFS plugin loads the XML grammar pool in order to validate incoming requests and also outgoing responses (if enabled).|
| `serializedXmlSchemas`          | string   | The file containing serialized XML schemas. The schemas read from this file are used when looking up XML shemas according to its location URI. Usually schema data should already be in the grammar pool (see xmlGrammarPoolDump). In RHEL6 (Xerces-C 3.0.0) the grammar pool seems to be sufficient. It looks however that it is not sufficient in case of newer Xerces-C versions (like 3.1.1 in Ubuntu)|
| `getFeatureById`                | string   | Specifies the stored query ID for the mandatory stored query "GetFeatureById". The default value is "urn:ogc:def:query:OGC-WFS::GetFeatureById".|
| `validateXmlOutput`             | boolean  | Specifies whether to perform validation of generated XML responses. The default is false (do not validate). It is recommended to use this option for testing only to ensure that correct XML responses are generated. Note that XML format WFS requests are validated always and their validation cannot be turned off|
| `getCapabilitiesTemplate`       | string   | Specifies the CTPP template for the "GetCapabilities" WFS request.|
| `listStoredQueriesTemplate`     | string   | Specifies the CTPP  template for the "ListStoredQueries" WFS request.|
| `describeStoredQueriesTemplate` | string   | Specifies the CTPP  template for the "DescribeStoredQueries" WFS request.|
| `featureTypeTemplate`           | string   | Specifies the CTPP  template for the "DescribeFeatureType"  WFS request.|
| `exceptionTemplate`             | string   | Specifies the CTPP template for the error response.|
| `cttpDumpTemplate`              | string   | Specifies the CTPP  template for the CTPP dump.|
| `enableDemoQueries`             | boolean  | Enable stored queries which have configuration parameter demo equal to true. The default value is false: ignore demo queries. Some of possible uses of demo queries are: creating some queries for testing purpose and dumping the entire contents of template preprocessor hash.|
| `enableTestQueries`             | boolean  | Enable stored queries which have configuration parameter test equal to true. The default value is false: ignore test queries|
| `enableConfigurationPolling`    | boolean  | Enable stored query configuration file polling. If enabled, changes made to a stored query configuration file is taken into production on runtime. The default value is false.|
| `geoserverConnString`           | string   | String which describes database connection to Geoserver. Format is the following: "dbname=open_data_gis user=open_data_gis_user password=THE_PASSWORD host=THE_HOST" (note: actual user password and database host name for use)|
| `cacheSize`                     | integer  | The number of query responses to keep in memory for faster response. The default value is 100.|
| `defaultExpiresSeconds`         | integer  | Specifies default expires seconds for the Expires header field of a requests response. This value is override by a value defined in a request configuration e.g. stored query configuration. The value is supposed to use if no other value is available. Some requests use this as a default value, so the value should be select wisely.  Default value is 60 seconds.|
| `cacheTimeConstant`             | integer  | The query response cache time constant as seconds. The default value is 60.|
| [`CRS`](#CRS)                   | CRS[]    | An array of supported Coordinate Reference Systems (eg. coordinate projections). The array should have at least one element. The first element is treated as the initial projection.|

The table below describes the configuration attributes for the _CRS_ structure used in the plugin configuration file.

#### CRS

| Attribute      | Type    | Description |
|----------------|---------|-------------|
| `name`         | string  | The name of projection (case insensitive, must be unique) |
| `epsg`         | integer | The EPSG code of projection. For example, `4326` for WGS84 latitude and longitude (2D coordinates) |
| `regex`        | string  | PERL style REGEX for matching projection specification. For example the default value for `EPSG:4326` is `(?:urn:ogc:def:crs:|)EPSG::4326`. In this way both `urn:ogc:def:crs:EPSG::4326` required for WFS and shorter `EPSG::4326` are matched. It is mandatory to provide this parameter if epsg is not specified and projection is defined using _proj.4_ definition |
| `proj4`        | string  | Specifies Proj.4 specification if coordinate projection [ed. This sentence seems to end abruptly] |
| `swapCoord`    | boolean | Specifies whether to swap 2 first coordinates. Default value is false. Intended mostly for being able to specify which one of latitude and longitude must be given first|
| `showHeight`   | boolean | Specifies whether to provide sits height in the results for this projection. The default value is `false` |
| `projUri`      | string  | Provides URL of description of projection. For example the default value for EPSG::4326 is http://www.opengis.net/def/crs/EPSG/0/4326 |
| `projEpochUri` | string  | Provides URL of description of projection combined with epoch in UNIX time format|

#### featuresDir

Feature description files directory

According to the WFS 2.0 standard, the WFS interface must support the _GetCapabilities_ request. The response for this request tells what kind of capabilities the current WFS interface implementation has. In this case the WFS plugin is the implementation and it should send the response to the caller.

The WFS plugin features are described in the feature descriptions files. The directory of these files  is defined with the __featuresDir__ attribute in the plugin's configuration file.

A typical feature description file looks like this:

```javascript
name = "wp:RainPrecipitation";
xmlType = "RainPrecipitation";
xmlNamespace = "http://xml.fmi.fi/namespace/aviation-weather/special-products/2015/09/29";
xmlNamespaceLoc = "http://xml.fmi.fi/schema/aviation-weather/special-products/2015/09/29/WinterPrecipitation.xsd";

title:
{
  eng = "Winter weather index probabilities";
  fin = "Talvisäändeksin todennäisyydet";
};

abstract:
{
  eng = "Winter weather index probabilities.";
  fin = "Talvisääindeksin todennäkösyydet.";
};

defaultCRS =  "EPSG:4326";
otherCRS = [];
````

The feature description file can contain the following attributes:

Feature description file

| Attribute         | Type      | Required | Description |
|-------------------|-----------|----------|-------------|
| `name`            | string    | yes      | The internal name of the feature. This name is usually referred from the "returnTypeNames" attribute used in stored query configuration files |
| `xmlType`         | string    | yes      | The XML type (top element name) of the returned element. The type is expressed without the namespace or the namespace prefix |
| `xmlNamespace`    | string    | yes      | The XML namespace of the returned element type |
| `xmlNamespaceLoc` | string    | no       | The XML namespace location |
| `title`           | object    | yes      | The title of the feature with translations |
| `abstract`        | object    | yes      | A detailed description of the feature with translations |
| `defaultCRS`      | string    | yes      | The default coordinate projection |
| `otherCRS`        | string[]  | no       | An array of available coordinate projections |
| `boundingBox`     | double[4] | no       | The default coordinate bounding box |
