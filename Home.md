# WSF plugin for SmartMet Server

## Table of Contents

* [Introduction](#introduction)
* [WFS Requests](#wfs-requests)
* [Using the WFS Interface](#using-the-wfs-interface)
  * [Showing Available Stored Queries](#showing-available-stored-queries)
  * [Showing Parameters for a Stored Query](#showing-parameters-for-a-stored-query)
  * [Making a HTTP Request](#making-a-http-request)
* [Configuring Stored Queries](#configuring-stored-queries)
  * [Example of a Stored Query File](#example-of-a-stored-query-file)
  * [Configuration File Attributes](#configuration-file-attributes)
    * [parameters](#parameters)
    * [named_params](#named_params)
    * [handler_params](#handler_params)
    * [constructor_name](#constructor_name)
      * [wfs_obs_handler_factory](#wfs_obs_handler_factory)
      * [wfs_flash_handler_factory](#wfs_flash_handler_factory)
      * [wfs_stored_aviation_observation_handler_factory](#wfs_stored_aviation_observation_handler_factory)
      * [wfs_stored_mast_handler_factory](#wfs_stored_mast_handler_factory)
      * [wfs_stored_air_nuclide_handler_factory](#wfs_stored_air_nuclide_handler_factory)
      * [wfs_forecast_handler_factory](#wfs_forecast_handler_factory)
      * [wfs_stored_qe_download_handler_factory](#wfs_stored_qe_download_handler_factory)
      * [wfs_stored_file_handler_factory](#wfs_stored_file_handler_factory)
      * [wfs_stored_grid_handler_factory](#wfs_stored_grid_handler_factory)
      * [wfs_winterweather_probabilities_query_handler_factory](#wfs_winterweather_probabilities_query_handler_factory)
      * [wfs_isoline_query_handler_factory](#wfs_isoline_query_handler_factory)
      * [wfs_coverage_query_handler_factory](#wfs_coverage_query_handler_factory)
      * [wfs_winterweather_coverage_query_handler_factory](#wfs_winterweather_coverage_query_handler_factory)
      * [wfs_stored_geoserver_handler_factory](#wfs_stored_geoserver_handler_factory)
      * [wfs_get_data_set_by_id_handler_factory](#wfs_get_data_set_by_id_handler_factory)
      * [wfs_get_feature_by_id_handler_factory](#wfs_get_feature_by_id_handler_factory)
* [Configuring the WFS plugin](#configuring-the-wfs-plugin)
  * [SmartMet Server's main configuration file](#smartmet-server's-main-configuration-file)
  * [WFS plugin's configuration file](#wfs-plugin's-configuration-file)
    * [CRS](#CRS)
    * [featuresDir](#featuresDir)

## Introduction

The WFS plugin offers a convenient way to fetch the meteorological, climatological and geographical data  over the Web using the HTTP protocol. The WFS plugin fetches this data from the SmartMet Server engines such as  QEngine, ObsEngine, GeoEngine, etc. The data is delivered in the XML format.

The WFS plugin meets the requirements of the <a href="http://inspire.ec.europa.eu/"> INSPIRE (Infrastructure for spatial information in the European Community)</a> compliant interfaces. The following links give the details of the INSPIRE workprogramme, the technical guidance and data specification of INSPIRE.

<a href="http://inspire.ec.europa.eu/index.cfm/pageid/2/list/5">INSPIRE Workprogramme: Data Specifications</a>, <a href="http://inspire.ec.europa.eu/documents/Network_Services/Technical_Guidance_Download_Services_v3.1.pdf"> Technical Guidance for the implementation of INSPIRE Download Services</a> and <a href="http://inspire.ec.europa.eu/documents/Data_Specifications/INSPIRE_DataSpecification_AC-MF_v3.0.pdf"> Data Specification on Atmospheric Conditions and Meteorological Geographical Features–Technical Guidelines</a>

The WFS plugin implements the  <a href="http://docs.geoserver.org/latest/en/user/services/wfs/reference.html">Web Feature Service (WFS)</a>  interface specified by <a href="http://www.opengeospatial.org">Open Geospatial Consortium, Inc. </a>. This interface is described in detail in the  <a href="http://www.opengeospatial.org/standards/wfs">Web Feature Service interface standard</a>.  In this document we describe the basic usage and the configuration of the WFS service.

### WFS Requests

The WFS interface standard defines the various kinds of requests the WFS plugin supports. The requests can be sent to the WFS interface in different ways.

The simplest way to send a WFS request is to use an HTTP GET message so that all necessary parameters can be given in the URL. In the WFS standard this type of request is known  as a "keyword-value pair" or KVP request.

Another way to send a request is to use an HTTP POST message so that the actual WFS request is delivered in XML format in the content part of the HTTP message. In this document we use only KVP requests.
The WFS interface can support the following requests:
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

FMI implementation of WFS plugin  does not support all these requests.  Using the GetCapabilities request we can find out the requests that are supported by the current WFS implementation.
<pre><code>http://data.fmi.fi/wfs?request=GetCapabilities </code></pre>
The GetCapabilities request returns a lot of information about the capabilities of the current WFS implementation. The WFS interface standard document provides  more information about the  response to this request.

## Using the WFS Interface

In this section we explain the basic steps needed to use the WFS interface.
FMI WFS is specially designed for the stored queries so that  large data sets can be treated effectively.

The basic steps needed to use the WFS interface are 1) to find out the available stored queries 2) to find out the parameters the stored query supports and 3) to request the query data. We will discuss in detail about  these steps.

### Showing Available Stored Queries

Using the "ListStoredQueries" request, we can  find out the available stored queries in the current WFS interface.
<pre><code> http://data.fmi.fi/wfs?request=ListStoredQueries </code></pre>

The response contains a list of available queries and links to the XML schemas related to these queries:
````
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

          <StoredQuery id="fmi::forecast::ecmwf::surface::point::multipointcoverage">
                <Title>ECMWF Point Weather Forecast</Title>
                <ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"
                                  xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0
                                  http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:GridSeriesObservation
            </ReturnFeatureType>
              </StoredQuery>

          <StoredQuery id="fmi::forecast::ecmwf::surface::point::timevaluepair">
                <Title>ECMWF Point Weather Forecast</Title>
                <ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"
                                   xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0
                                   http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:PointTimeSeriesObservation
            </ReturnFeatureType>
          </StoredQuery>
    </ListStoredQueriesResponse>
````

### Showing Parameters for a Stored Query

Now we know which stored queries are available and for invoking  these queries we need to find out the parameters that these queries are supporting. Using the request "DescribeStoredQueries", the details of a stored query can be obtained. The example below shows how to find out more information about a specific stored query, fmi::forecast::ecmwf::surface::coverage::temperature.

<pre><code>
    http://data.fmi.fi/wfs?request=DescribeStoredQueriesstoredquery_id=fmi::forecast::ecmwf::surface::coverage::temperature </code></pre>

The response given below contains a list of parameters that can be used with the above  query.

````
<?xml version="1.0" encoding="UTF-8"?>
    <DescribeStoredQueriesResponse xmlns="http://www.opengis.net/wfs/2.0"
         ...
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
````

### Making a HTTP Request

At this point we should know which stored queries are available and which parameters they support. Now we can fetch the actual query data by using the "GetFeature" request:
<pre><code>
http://data.fmi.fi/wfs?request=GetFeature&storedquery_id=fmi::forecast::ecmwf::surface::coverage::temperature	&bbox=21,66,22,6&starttime=2016-05-09T09:00:00Z&endtime=2016-05-09T09:00:00Z
</code></pre>

The response could look like this:
````

    <?xml version="1.0" encoding="UTF-8"?>
    <wfs:FeatureCollection timeStamp="2016-05-12T06:50:57Z" numberMatched="2" numberReturned="2" xmlns:wfs="http://www.opengis.net/wfs/2.0" ... >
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

````

## Configuring Stored Queries

Each stored query requires its own configuration file that contains all the necessary information needed to call and execute the stored query.

### Example of a Stored Query File

```json
disabled = false;
id = "fmi::forecast::ecmwf::surface::coverage::temperature";
constructor_name = "wfs_coverage_query_handler_factory";
template = "coverage_countours.c2t";
expiresSeconds = 21600;

    title :
     {
        eng = "Weather parameter coverage as GML-contours";
        fin = "Sääparametrin peittoalue esitettynä GML-kontuureina";
    };

    abstract :
    {
        eng = "Weather parameter forecast for an area returned in GML-contours. Contours are polygons. Area can be specified as bbox parameter.";
        fin = "Sääparametrin ennuste alueelle palautettuna GML-konttuureina. Haluttu alue voidaan määrittää bounding boxina (bbox). Tuloksena saatavat
         kontuurit ovat polygoneja."
    };

    parameters : (
    {
        name = "starttime";
        title : { eng = "Begin of the time interval"; fin = "Alkuaika"; };
        abstract : {
            eng = "Parameter begin specifies the begin of time interval in ISO-format (for example 2012-02-27T00:00:00Z).";
            fin = "Aikajakson alkuaika ISO-muodossa (esim. 2012-02-27T00:00:00Z).";
        };
        xmlType = "dateTime";
        type = "time";
    },
    {
        name = "origintime";
        title : { eng = "Analysis time"; fin = "Analyysiaika"; };
        abstract : {
            eng = "Analysis time specifies the time of analysis in ISO-format (for example 2012-02-27T00:00:00Z).";
            fin = "Analyysiaika ISO-muodossa (esim. 2012-02-27T00:00:00Z).";
        };
        xmlType = "dateTime";
        type = "time";
    },
    {
        name = "endtime";
        title : { eng = "End of time interval"; fin = "Loppuaika"; };
        abstract : {
            eng = "End of time interval in ISO-format (for example 2012-02-27T00:00:00Z).";
            fin = "Aikajakson loppuaika ISO-muodossa (esim. 2012-02-27T00:00:00Z).";
        };
        xmlType = "dateTime";
        type = "time";
    },
    {
        name = "timestep";
        title : { eng = "The time step of data in minutes";  fin = "Aika-askel minuutteina"; };
        abstract : {
            eng = "The time step of data in minutes. Notice that timestep is calculated from start of the ongoing hour or day. ";
            fin = "Aika-askel minuutteina. Huomaa, että aika-askel lasketaan tasaminuuteille edellisestä tasatunnista tai vuorokaudesta.";
        };
        xmlType = "int";
        type = "uint";
    },
    {
        name = "timesteps";
        title : { eng = "Number of timesteps"; fin = "Aika-askelten lukumäärä"; };
        abstract : {
            eng = "Number of timesteps in result set.";
            fin = "Tulosjoukossa palautettavien aika-askelten lukumäärä.";
        };
        xmlType = "int";
        type = "uint";
    },
    {
                name = "crs";
            title : { eng = "Coordinate projection to use in results"; fin = "Projektio"; };
                abstract : {
            eng = "Coordinate projection to use in results. For example EPSG::3067";
            fin = "Projektiotieto. Esimerkiksi EPSG::3067";
        };
            xmlType = "xsi:string";
            type = "string";
    },
    {
        name = "bbox";
        title : { eng = "Bounding box of area for which to return data."; fin = "Aluerajaus"; };
        abstract : {
            eng = "Bounding box of area for which to return data (lon,lat,lon,lat). For example 21,61,22,62";
            fin = "Aluerajaus (lon,lat,lon,lat). Esimerkiksi 21,61,22,62";
        };
        xmlType = "xsi:string";
        type = "bbox";
        minOccurs = 0;
        maxOccurs = 1;
    },
    {
            name  = "timezone";
            title : { eng = "Time zone"; fin = "Aikavyöhyke"; };
            abstract = {
            eng = "Time zone of the time instant of the data point in the form Area/Location (for example America/Costa_Rica). Default value is UTC.";
                 fin = "Datapisteen aika-arvon aikavyöhyke muodossa Alue/Paikka (esim. Europe/Stockholm). Oletusvyöhyke on UTC.";
        };
            xmlType  = "xsi:string";
                type  = "string";
    });

    returnTypeNames = [ "omso:GridSeriesObservation" ];

    handler_params :
    {
            hours = [];
            times = [];
            timeSteps = "${timesteps}";
            beginTime = "${starttime: now}";
            endTime = "${endtime: after 3 hours}";
            timeStep = "${timestep:180}";
                producer = "ecmwf_maailma_pinta";
                maxDistance = 50000.0;
                places = [];
            latlons = [];
            geoids = [];
                keyword_overwritable = false;
            keyword = "";
            boundingBox = "${bbox:-180,-90,180,90}";
            originTime = "${origintime}";
            startStep="${}";
            crs = "${crs:EPSG::4326}";
            timeZone = "${timezone:UTC}";
        };

        contour_param :
        {
        name = "Temperature";
        unit = "C";
        id = 4;
        limits = [1.0,9.0,9.1,16.0];
        };
```

### Configuration File Attributes

The table shown below contains a list of  common attributes that can be used on the top level in the stored query configuration file. Notice that  different query handlers can define their own top level attributes.

|**Name**|**Type**|**Description**|
|------ |-----|--------------|
|disabled |boolean|This attribute can be used for enabling or disabling the current stored query configuration. The default value is "false".|
|hidden| boolean| This attribute defines whether the stored query is shown in the responses of the "ListStoredQueries" and "DescribeStoredQueries" requests. The default value is "false".|
|demo|boolean|This attribute can be used for specifying that the query is used for demo purposes. The default value is "false".|
|test|boolean|This attribute can be used for specifying that the query is used for testing purposes. The default value is "false".|
|debugLevel|integer|This attribute specifies how much debug information is printed into the output. A bigger value means more. The default value is "0".|
|id|string|The unique identifier (id) of the stored query.|
|constructor_name|string|The symbolic name of the object factory that is used for creating the query handler object.|
|title|string with translations| The title of the stored query. The title can be expressed in several languages.|
|abstract|string with translations|A more detailed description of the stored query. The description can be written in several languages|
|template |string |A <a href="http://ctpp.havoc.ru/en/">CTPP</a>  template used by the stored query handler. |
|defaultLanguage|string| The default language to be used in descriptions. Notice that this attribute is mandatory if string translations are required. The default value is "eng".|
|expiresSeconds |integer| The query expiration time in seconds. The query should return a response within this time. If there are multiple stored queries in the request then the smallest value is used. The default value is "60".|
|[parameters](#parameters)|_Param[]_|An array of the Param structures. These structures are used  to define the WFS request parameters. |
|[named_params](#named_params)|_NamedParam[]_|An array of the NamedParam structures.|
|[handler_params](#handler_params)|_HandlerParam_|The HandlerParam structure. This structure is used for mapping the WFS request parameters and named parameters to the stored query parameters.|
|returnTypeNames|string[]|An array of XML types that stored query may return.|

#### parameters

The WFS request's query string fields are defined with the _parameters_ attribute that contains an array of the _Param_ structure definitions. There should be a _Param_ structure defined for every parameter that can be  given in the WFS request when the stored query is requested.
The following table contains a list of attributes that are supported by the _Param_ structure.

Param structure

<table>
<tr>
<th> Name </th>
<th> Type </th>
<th colspan="2"> Description </th>
</tr>
<tr><td>name</td><td> string</td> <td colspan="2"> The name of the parameter. The name comparison is case insensitive.</td> </tr>
<tr><td>title</td> <td>string with translations </td> <td colspan="2"> The title of the parameter.</td> </tr>
<tr><td>abstract</td> <td> string with translations</td><td colspan="2"> A more detailed description of the parameter.</td> </tr>
<tr><td rowspan="27">xmlType</td><td rowspan="27"> string</td><td colspan="2">The XML type of the parameter used when the request is in the XML format. The "xmlType" attribute can have one of the following values. </td> </tr>
<tr><td><b>Value</b></td><td><b>Description</b></td></tr>
<tr><td>xsi:byte</td><td>-128 .. 127</td></tr>
<tr><td>xsi:short</td><td>-32768 ..32767</td></tr>
<tr><td>xsi:int</td><td> -2147483648 .. 2147483647</td></tr>
<tr><td>xsi:long</td><td>-9223372036854775808 .. 9223372036854775807</td></tr>
<tr><td>xsi:integer</td><td>-9223372036854775808 .. 9223372036854775807</td></tr>
<tr><td>xsi:unsignedByte</td><td>o.. 255</td></tr>
<tr><td>xsi:unsignedShort</td><td> 0 .. 65535</td></tr>
<tr><td>xsi:unsignedInt</td><td>0 .. 4294967295 </td></tr>
<tr><td>xsi:unsignedLong</td><td>0 .. 18446744073709551615 </td></tr>
<tr><td>xsi:unsignedInteger</td><td>0 .. 18446744073709551615</td></tr>
<tr><td>xsi:negativeInteger</td><td>-9223372036854775808 .. -1</td></tr>
<tr><td>xsi:nonNegativeInteger</td><td>0 .. 18446744073709551615</td></tr>
<tr><td>xsi:nonPositiveInteger</td><td>-9223372036854775808 .. 0</td></tr>
<tr><td>xsi:positiveInteger</td><td>0 .. 18446744073709551615</td></tr>
<tr><td>xsi:float</td><td></td></tr>
<tr><td>xsi:double</td><td></td></tr>
<tr><td>xsi:dateTime</td><td>ISO time format</td></tr>
<tr><td>gml:NameList</td><td>A space separated list of names</td></tr>
<tr><td>gml:doubleList</td><td>A space separated list of of floating point values</td></tr>
<tr><td>gml:integerList</td><td>A space separated list of integer values</td></tr>
<tr><td>gml:pos</td><td>gml:DirectPositionType</td></tr>
<tr><td>gml:integerList</td><td>A space separated list of integer values</td></tr>
<tr><td>gml:pos</td><td>gml:DirectPositionType</td></tr>
<tr><td>gml:Envelope</td><td>gml:EnvelopeType</td></tr>
<tr><td>xsi:language</td><td>A language code</td></tr>
<tr><td>type</td><td>string </td> <td colspan="2">The parameter type description. </td> </tr>
<tr><td>minOccurs</td><td>unsigned integer</td> <td colspan="2">The minimum number of the occurrences that are required for the parameter. The default value is "0". </td></tr>
<tr><td>maxOccurs</td><td>unsigned integer</td> <td colspan="2">The maximum number of the occurrences that are required for the parameter. The default value is "1". </td></tr>
<tr><td>lowerLimit</td><td>as specified by type </td> <td colspan="2">The lowest value allowed for the parameter. If the value in the request is lower than the specified value then the parameter value is rejected. </td> </tr>
<tr><td>upperLimit</td><td>as specified by type </td> <td colspan="2">The highest value allowed for the parameter. If the value in the request is higher than the specified value then the parameter value is rejected. </td> </tr>
<tr><td>conflictsWith</td><td>string[]</td> <td colspan="2">The minimum number of the occurrences that are required for the parameter. The default value is "0". </td></tr>
</table>

Notice that the query handlers do not usually use the WFS request parameters directly when executing  a query. The WFS request parameters must be first mapped to the stored query parameters defined in the _HandlerParam_ structure. So, instead of using the WFS request parameters directly the stored query handler uses the parameters defined in the _HandlerParam_ structure.

#### named_params

The named parameters can be seen as internal parameters that can be used in the same way in the configuration file as the WFS request parameters  when the parameters are mapped to the actual stored query parameters. The named parameters are defined with the "named_params"  attribute which contains an array of the _NamedParam_ structures. A typical named parameter definition contains just the name of the parameter and its value definition.

The _NamedParam_ structure contains the following attributes:

NamedParam structure

|Name | Type | Description |
|-----|------|-------------|
|name |string |The name of the parameter.|
|def |scalar config value  or an array of such values |The definition of the value of scalar parameter or of array parameter items. |
|min_size |integer |The lower permitted size of the array. The default value is "0".|
|max_size |integer |The upper permitted size of the array.|
|allow_optional |boolean |This attribute specifies whether the parameter is optional.|
|register |boolean |This attribute specifies whether the parameter is registered as a query handler parameter that  are usually defined in the _HandlerParam_ structure). Current implementation registers it as a string parameter and it is required to map to query string parameters if such mapping is being used. No other types are currently supported. The default value is "false".|

#### handler_params

As mentioned earlier, usually the query handlers do not directly use the query string values coming in the WFS requests. In practice, the request parameters and the named parameters are mapped to the stored query parameters defined by the "handler_params" attribute, which is defined as the _HandlerParam_ structure. This structure defines all the parameters needed by the query handler in order to execute the requested query.

The main idea of the _HandlerParam_ structure is that it  can contain information that was received in the WFS request as well as some additional information. This additional information can be delivered to the query handler in the same way as the other query parameters. The parameters defined in the _HandlerParam_ structure depends on the query handler used  as  different query handlers use different parameters.

The _HandlerParam_ structure supports two basic parameter types: 1) scalar and 2) array. If the parameter type is "scalar" then the parameter has only one value. If the parameter type is "array" then the parameter value is actually an array of values. Notice that the length of this array might be zero i.e. in this case there are no values in the array. The array index starts from 0. So, the second value has index 1, the third value has index 2, and so on.

The value of a query parameter can be defined as 1) a constant value 2) a value mapped from a WFS request parameter or 3) a value mapped from a named parameter

##### Query parameters with constant values

The simplest way to define the parameters for the query handler is to use constant values. The example below demonstrates how to define query parameters with constant values.
<pre><code>
    handler_params:
    {
        beginValue = 100;				// Integer constant (scalar)
        title = "My string title";		// String constant (scalar)
        sum = 123.45;				    // Float constant (scalar)
        myIntArray = [1,2,3,4];			// Array of integers
        myStringArray = ["Mon","Tue","Wed"];	// Array of strings
        myFloatArray = [1.00,1.25,2.00,2.13];	// Array of floats
    };
</code></pre>

##### Query parameters mapped from the WFS request parameters

Technically it is possible to define queries which do not need any parameters delivered in the WFS request. For example, we could have a query that returns all the city names in Finland. In this kind of query we can define all required query parameters in the configuration file and no parameters need to be delivered in the request.

The query parameters can be added to the stored query request. For example, we could have a query that returns all the city names in a given country. In this case, the country name / identifier needs to be delivered as a request parameter. In practice, the request parameters are mapped to the query parameters, which are delivered to the correct query handler. The query handler uses these query parameters for executing the query.

The example below demonstrates how the WFS request parameters are mapped to the query parameters by the query handler.

```json
    handler_params:
    {
        // The request parameter ("begin") is mapped to the query parameter ("myBegin").
        myBegin = "${begin }";

        // The request parameter ("end") is mapped to the query parameter ("myEnd") and its default value is "now".
        myEnd = "${end:now }";

        // The request parameter ("width") is mapped to the query parameter ("myWidth") and its default value "100".
        myWidth = "${width:100}";

        // The request parameter ("height") is mapped to the query parameter ("myHeight")
        myHeight = "${height}";

        // The array element (index = 2) in the request parameter ("val") is mapped to the query parameter ("myVal") and its default value is "222".
        myVal = "${val[2]:222}";

        //The array elements (indexes = 2, 4, 7) in the request parameter ("val") is mapped to the query parameter ("myArray") as a value array.
        myArray = "[${val[2]}, ${val [4]}, ${val[7]}]";

        //The request parameter ("debug") is mapped to the query parameter ("myDebug") without the request parameter name checking.
        myDebug = "%{debug}";
    };
````

It is also possible to define a default value for the query parameter. This value is  used if the request does not contain the parameter that was used in the mapping.

Notice that the last parameter mapping uses '%' character instead of '$' character. This means that the name of the mapped request parameter does not need to be defined as a request parameter in the configuration file (See parameter's "attribute"). This makes it possible to use undefined parameters in the WFS request, which might be useful  when the stored queries are developed or debugged.

On the other hand, when using '$' character then the request parameter must be defined in the configuration file as a request parameter. If the parameter cannot be found then the situation is seen as a fatal configuration error.

##### Query parameters mapped from the named parameters

The parameter definitions in the _HandlerParam_ structure can also contain references to the named parameters that are defined in the _NamedParam_ structures. This is demonstrated in the example below.

```json
    named_params :
    (
           { name = "n_name"; def ="My name"; },
        { name = "n_origBoundary"; def = ["%{origEnvelope}"]; },
        { name = "n_width"; def = "200"; },
        { name = "n_height"; def = "%{height:300}"; },
        { name = "n_defaultBoundingBox"; def = "20.0, 60.0, 30.0, 70.0, EPSG::4326"; }
    );

    handler_params :
    {
            myBBox = "${bbox > n_defaultBoundingBox}";	// The request parameter ("bbox") is mapped to the query parameter ("myBBox").
                                                        // If the request parameter is missing then the value of the named parameter "n_defaultBoundingBox" is used.
    };
```

#### constructor_name

The WFS plugin contains several query handlers that are used to fetch data. Use the appropriate query handler based on the data to be fetched. For example, the query handler that is used for _observation data_ cannot be used for querying _forecast data_. Query handlers are used for different purposes and each query handlers can use different query parameters.

The **constructor_name** attribute is used to define the query handler object used.

The WFS plugin contains the following query handler factories.

|Factory name | Query data |
|-------------|------------|
|[wfs_obs_handler_factory](#wfs_obs_handler_factory)|Observation data.|
|[wfs_flash_handler_factory](#wfs_flash_handler_factory)|Lightning observation data.|
|[wfs_stored_aviation_observation_handler_factory](#wfs_stored_aviation_observation_handler_factory)|Aviation observation data.|
|[wfs_stored_mast_handler_factory](#wfs_stored_mast_handler_factory) |Multi-sensor observation data.|
|[wfs_stored_air_nuclide_handler_factory](#wfs_stored_air_nuclide_handler_factory)|Air radionuclide activity concentration data.|
|[wfs_forecast_handler_factory](#wfs_forecast_handler_factory)|Forecast data.|
|[wfs_stored_qe_download_handler_factory](#wfs_stored_qe_download_handler_factory)|Forecast data downloading (the data source is QEngine).|
|[wfs_stored_file_handler_factory](#wfs_stored_file_handler_factory)|Forecast data downloading (the data source is query files).|
|[wfs_stored_grid_handler_factory](#wfs_stored_grid_handler_factory)|Forecast data in grid format.|
|[wfs_winterweather_probabilities_query_handler_factory](#wfs_winterweather_probabilities_query_handler_factory)|Forecast data for different winter weather conditions.|
|[wfs_isoline_query_handler_factory](#wfs_isoline_query_handler_factory)|Forecast parameter values of the given geographical area returned as GML isolines.|
|[wfs_coverage_query_handler_factory](#wfs_coverage_query_handler_factory)|Forecast parameter values of the given geographical area returned as GML isobars.|
|[wfs_winterweather_coverage_query_handler_factory](#wfs_winterweather_coverage_query_handler_factory)|Forecast for winter weather conditions of the given geographical area returned as GML isobars.|
|[wfs_stored_geoserver_handler_factory](#wfs_stored_geoserver_handler_factory)|Geographical data downloading.|
|[wfs_get_data_set_by_id_handler_factory](#wfs_get_data_set_by_id_handler_factory)|Predefined data sets.|
|[wfs_get_feature_by_id_handler_factory](#wfs_get_feature_by_id_handler_factory)|The mandatory implementation of the "GetFeatureById" stored query defined in the WFS 2.0 standard.|

##### wfs_obs_handler_factory

Query handler: Observation data

This query handler is responsible for queries that are used to fetch the meteorological observation data from the ObsEngine module. The observation data is usually fetched over the given time interval from the given geographical area or from the given observation stations.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The value of this attribute must be "wfs_obs_handler_factory".|
|maxHours|double|The maximum allowed length of the requested time interval expressed in hours. The default value is "168" (7 days). This parameter is not valid, if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|
|maxStationCount|integer|The maximum allowed number of the requested observation stations. This number is currently checked for bounding boxes only. The "ProcessingError" exception report is returned if the actual count exceeds the given limit. The default value "0" means unlimited. The default value is also used, if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|
|separateGroups|boolean|The parameter defines whether the returned observation records should be grouped (in the XML response) by the observation stations. The default value is "false".|
|supportQCParameters|boolean|The parameters defines whether the query handler should allow "qc_" prefixed name in the "meteoParameters" array.|

The following table contains the attributes used inside the  _HandlerParam_ structure.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime| time|The start time of the requested time period.|
|endTime| time|The end time of the requested time period.|
|timeStep| integer|The time interval between the requested observations expressed in minutes.|
|hours| integer[]|The requested times expressed in the list of hours (for example “12,13,18,19”).|
|weekDays| integer[]|The requested times expressed in the list of weekdays.|
|**Requested geographical location / area**|||
|places| string[]|The geographical location(s) expressed by an array of location names.|
|latlons| double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids| integer[]|The geographical location(s) expressed by an array of geoids. |
|wmos| integer[]|An array of observation station WMO identifiers.|
|fmisids| integer[]|An array of observation station FMISID identifiers.|
|keyword| string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable| boolean|The default values listed in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|boundingBox| double[]|The geographical location / area expressed by the bounding box coordinates. |
|maxDistance| double|The maximum search distance of the observation stations from the given geographical  location(s).|
|lpnns| integer[]|An array of observation station LPNN identifiers.|
|stationType| string|The type of the observation station (defined in the ObsEngine configuration).|
|numOfStations| integer|The maximum number of the observation stations returned around the given geographical location (inside the radius of "maxDistance"). |
|**Requested data**|||
|meteoParameters| string[]|An array of fields whose values should be returned in the response.|
|crs| string|The coordinate projection used in the response.|
|timeZone| string|The time zone used in the response.|
|locale| string|The value of the "Locale" (for example fi_FI.utf8). |
|precision| integer|The precision (= number of decimals) of the requested numeric fields.|
|missingValue| double|The value that is returned when the value of the requested numeric field is missing.|
|missingText| string|The value that is returned when the value of the requested field is missing.|
|maxEpochs| integer|The maximum number of time epochs that can be returned. If the estimated number before query is larger than the specified one then the query is aborted. This parameter is not valid if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|
|qualityInfo| string|The quality code information of the measured values will be included in the response if the parameter value is "on".|

##### wfs_flash_handler_factory

This query handler is used to  fetch the  lightning observation data.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used to create the stored query handler  object. The expected value is "wfs_flash_handler_factory".|
|stationType| string|The observation station type. The default value is "flash".|
|maxHours| integer|The maximum allowed length of the requested time interval expressed in hours. The default value is "168" (7 days). This parameter is not valid, if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|
|missingText| string|The value that is returned when the value of the requested field is missing.|
|timeBlockSize| integer|The length of a time step used for counting the lightning observations. The length is expressed in seconds. Only time steps with full length are supported. This parameter is not valid, if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|

The following table contains the attributes used inside the  _HandlerParam_ structure.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime| time|The start time of the requested time period.|
|endTime| time|The end time of the requested time period.|
|**Requested geographical location/ area**|||
|boundingBox| double[]|The geographical location / area expressed by the bounding box coordinates.|
|**Requested data** |||
|meteoParameters| string[]|An array of fields whose values should be returned in the response.|
|crs| string|Specifies the coordinate projection. For example crs = "${crs:EPSG::4326}" maps to request parameter crs with the default value EPSG::4326.|
|timeZone| string|The time zone used in the response.|

##### wfs_stored_aviation_observation_handler_factory

This query handler is used for fetching the _aviation observation data_. The  data is returned in the IWXXM (ICAO Meteorological Information Exchange Model) format.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used to create the stored query handler  object. The expected value is "wfs_stored_aviation_observation_handler_factory".|

The following table contains the  attributes used inside the  _HandlerParam_ structure.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime| time|The start time of the requested time period.|
|endTime| time|The end time of the requested time period.|
|maxHours| integer|The maximum permitted time interval expressed in hours. The default value is 168 hours (7 days). This attribute is not valid, if the "storedQueryRestrictions" attribute is set to "false" in the WFS Plugin configuration file.|
|**Requested geographical location/ area**|||
|places|string[]|The geographical location(s) expressed by an array of location names.|
|latlons|double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids|integer[]|The geographical location(s) expressed by an array of geoids. |
|wmos|integer[]|An array of observation station WMO identifiers.|
|fmisids|integer[]|An array of observation station FMISID identifiers.|
|icaoCode|string[]|An array of ICAO identifiers. The ICAO identifier is a four-character alphanumeric code designating each airport around the world.|
|keyword|string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable|boolean|The default values listed in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates. |
|maxDistance|double|The maximum search distance of the observation stations from the given geographical  location(s).|
|**Requested data** |||
|returnOnlyLatest|boolean|The attribute indicates whether to return only the latest values from the stations or all.|

##### wfs_stored_mast_handler_factory

This query handler is used for fetching the _multi-sensor observation data_.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used to create the stored query handler  object. The expected value is " wfs_stored_mast_handler_factory ".|
|supportQCParameters|boolean|The parameters defines whether the query handler should allow "qc_" prefixed name in the "meteoParameters" array.|

The following table contains the attributes used inside the  _HandlerParam_ structure.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period.|
|endTime|time|The end time of the requested time period.|
|timeStep|integer|The time interval between the requested data (observations).|
|maxEpochs|integer|The maximum number of time epochs to return.|
|maxHours|time|The maximum permitted time interval expressed in hours. The default value is 168 hours (7 days). This attribute is not valid, if the "storedQueryRestrictions" attribute is set to "false" in the WFS Plugin configuration file.|
|**Requested geographical location/ area**|||
|places|string[]|The geographical location(s) expressed by an array of location names.|
|latlons|double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids|integer[]|The geographical location(s) expressed by an array of geoids.|
|wmos|integer[]|An array of observation station WMO identifiers.|
|fmisids|integer[]|An array of observation station FMISID identifiers.|
|keyword|string|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable|boolean|The default values listed in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates.|
|maxDistance|integer|The maximum search distance of the observation stations from the given geographical location(s).|
|stationType|string|The type of the observation station (defined in the ObsEngine configuration).|
|numOfStations|integer|The maximum number of the observation stations returned around the given geographical location (inside the radius of "maxDistance"). |
|**Requested data** |||
|producerId|integer[]|Producer id values are found for example from PRODUCERS_V1 Oracle database view.|
|meteoParameters|string[]|An array of fields whose  values should be returned in the response. Available data fields depend on the value of the "stationType" attribute.|
|crs|string|The coordinate projection used in the response. |
|missingText|string|The value that is returned when the value of the requested field is missing.|

##### wfs_stored_air_nuclide_handler_factory

This query handler is used for fetching the _air radionuclide activity concentration data_.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used  to create the stored query handler  object. The expected value is "wfs_stored_air_nuclide_handler_factory".|
|supportQCParameters|boolean|The parameters defines whether the query handler should allow "qc_" prefixed name in the "meteoParameters" array.|

The following table contains the attributes used inside the  _HandlerParam_ structure.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime|time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|timeStep|integer|The time interval between the requested records expressed in minutes.|
|**Requested geographical location/ area**|||
|places|string[]|The geographical location(s) expressed by an array of location names.|
|latlons|double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids|integer[]|The geographical location(s) expressed by an array of geoids.|
|keyword|string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable|boolean|The default values listed in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|wmos|integer[]|An array of observation station WMO identifiers.|
|fmisids|integer[]|An array of observation station FMISID identifiers.|
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates.|
|stationType|string|The observation station type.|
|maxDistance|double|The maximum data search distance from the given geographical location(s).|
|numOfStations|integer|The maximum number of the observation stations returned around the given geographical location (inside the radius of "maxDistance"). |
|**Requested data** |||
nuclideCodes|string[]|An array of nuclide codes. If at least one listed nuclide code match the nuclide code in the analysis, the analysis will be included into the result. |
|crs|string|The coordinate projection used in the response.|
|qualityInfo|string|The quality code information of the measured values will be included into the response if the parameter value is "on".|
|latest|boolean|The attribute indicates whether to return only the latest values from the stations or all.|

##### wfs_forecast_handler_factory

This query handler is responsible for queries that are used  to fetch _meteorological forecast data_ from the _QEngine_ module. The forecast data is usually fetched over a given geographical area and time interval.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_forecast_handler_factory".|
|max_np_distance|  double|The maximum distance (in meters) when looking the nearest valid forecast point. The value of this parameter is used only if the value of the "findNearestValid" parameter is not "0" (zero).|
|separateGroups|  boolean|The parameter defines whether the returned forecast records should be grouped (in the XML response) by the sites. The default value is "false".|

The following table contains the attributes used inside the  _HandlerParam_ structure.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime| time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime| time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|timeStep| integer|The time interval between the requested records expressed in minutes.|
|timeSteps| integer|The number of the requested time steps (= number of data records).|
|startStep| integer|The index number of the first selected time step since the start time.|
|hours| integer[]|The requested times expressed in the list of hours HH (for example “12,13,18,19”).|
|times| integer[]|The requested times expressed in the list of hours and minutes HHMM (for example “1200,1230,1300,1330”).|
|**Requested geographical location / area**|||
|places| string[]|The geographical location(s) expressed by an array of location names.|
|latlons| double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids| integer[]|The geographical location(s) expressed by an array of geoids.|
|wmos| integer[]|An array of observation station WMO identifiers.|
|fmisids| integer[]|An array of observation station FMISID identifiers.|
|keyword | string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable| boolean|The default values listed in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|maxDistance| double|The maximum data search distance from the given geographical location(s).|
|findNearestValid| integer|A non zero value of this parameters causes look-up of the nearest point from the  model.|
|**Requested data** |||
|model| strings[]|An array of weather models (see QEngine configuration) that can be used in the query. An empty array means that all the available weather models can be used.|
|originTime| time|The origin time of the weather models that should be used. This might be omitted in the query. |
|param| string[]|An array of fields which values should be returned in the response.|
|level| integer[]|An array of the model levels that can be used in the query. An empty array means that all the levels can be used.|
|levelHeights|double[]|An array of geometric heights (GeomHeight) above the topography of model. An empty array means that all the levels can be used. The parameter is usable only with hybrid data and interpolated data values will be returned if exact match is not found. The use of parameter also require that the dataset contains e.g. GeomHeight data and it is not allowed to use with the level parameter at the same time.|
|levelType| string|The level type that can be used in the query.|
|crs| string|The coordinate projection used in the response.|
|timeZone| string|The time zone used in the response.|
|locale| string|The value of the "Locale" (for example fi_FI.utf8). This is used for example for formatting time and date information in the response.|
|missingText| string|The value that is returned when the value of the requested field is missing.|

##### wfs_stored_qe_download_handler_factory

Query handler: Forecast data downloading

This query handler is responsible for queries that are used to fetch _download URLs for meteorological forecast data_ from the _QEngine_ module. The query handler does not return the requested data directly. Instead, it stores the data to the file system and returns the URL to this data. This  URL can be used to download the actual data. This makes it  easier to fetch large amounts of data or to fetch data in different formats than XML.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_stored_qe_download_handler_factory".|
|formats|string[]|An array of supported formats. The default value is "grib2,grib1,netcdf"). The "grib2" format is supported even if it is not defined at the array.|
|producers|string[]|An array of supported producers. If the array is empty then all producers used by the  QEngine module are supported.|
|maxHours|double|The maximum allowed length of the requested time interval expressed in hours. The default value is "168" (7 days). This parameter is not valid, if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|
|url_template|_UrlTemplate_|The UrlTemplate structure used for defining the download URL.|

The following table contains the attributes used inside the  _HandlerParam_ structure.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime|time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|fullinterval|integer|If non zero then the full specified time interval must be present in the  model data for the model to be used. Otherwise the overlapping is sufficient.|
|**Requested geographical location / area**|||
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates.|
|**Requested data** |||
|model|strings[]|An array of weather models (see QEngine configuration) that can be used in the query. An empty array means that all the available weather models can be used.|
|originTime|time|The origin time of the weather models that should be used. This might be omitted in the query. |
|metoParam|string[]|An array of fields whose values should be returned in the response.|
|levelType|string[]|An array of level types used in the query.|
|levelValue|double[]|An array of the model levels that can be used in the query. An empty array means that all the levels can be used.|
|format|string|The format used in the response. The default value is "grib2".|
|projection|string|The coordinate projection used in the response.|

The _UrlTemplate_ structure  contains the following attributes:

UrlTemplate structure

|Name  | Type | Description |
|------|------|--------------|
|url| string |Describes the URL to which parameters are appended. Substitutions of stored query handler named parameter values are supported in this string.|
|params |string[] |Describes the URL parameters to be added to the generated URL. |

##### wfs_stored_file_handler_factory

Query handler: Forecast file data downloading

This query handler is used for fetching _download URLs of the data from the query files_ instead of using the QEngine module. The query handler returns a URL that can be used for downloading the actual query data.  This makes it easier to fetch bigger amounts of data or to fetch data in different formats than XML.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_stored_file_handler_factory".|
|dataSets[]|_DataSet_|An array of _DataSet_ structures used for defining the available data sets.|
|url_template|UrlTemplate|The UrlTemplate structure used for defining the download URL. |

The following table contains the attributes used inside the  _HandlerParam_ structure.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime|time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|**Requested geographical location / area**|||
|bbox|double[]|The geographical location / area expressed by the bounding box coordinates.|
|**Requested data** |||
|params| strings[]|An array of the requested data fields. The data fields for the each data set are specified with the "dataSets" attribute. All available data fields are selected if the value of this attribute is empty.|
|levels|integer[]|An array of the requested  levels.|

The _DataSet_ structure can contain the following attributes:

DataSet structure

|Name  | Type | Description |
|------|------|--------------|
|name|string|The name of the file set.|
|dir|string|The name of the directory where the query files can be found.|
|serverDir|string|The directory name of the server (the directory part of the URL).|
|fileRegex|string|Regular expressions used for filtering file names (only the base name).|
|origin_time_extract|string|Specifies regular expressions for extracting the origin time string.|
|origin_time_translate|string[2]|The first element in the array specifies how to extract the time fields from the origin time string. The second element specifies how to translate the origin time to the ISO extended time format. The default value is: ["^(\\d{4})(\\d{2})(\\d{2})(\\d{2})(\\d{2})(\\d{2})", "\\1\\2\\3T\\4\\5\\6T"]|
|params|string[]|The data fields available in the query files.|
|levels|integer[]|The levels available in the query files.|
|bbox|double[4]|The bounding box of the query files.|

The _UrlTemplate_ structure  contains the following attributes:

UrlTemplate structure

|Name  | Type | Description |
|------|------|--------------|
|url| string |Describes the URL to which parameters are appended. Substitutions of stored query handler named parameter values are supported in this string.|
|params |string[] |Describes the URL parameters to be added to the generated URL. |

##### wfs_stored_grid_handler_factory

This query handler is responsible for queries that are used to fetch _download URLs for forecast data in the grid format_.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_stored_grid_handler_factory".|

The  _HandlerParam_ structure contains the following parameters when using this query handler.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime|time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|timeStep|integer|The time interval between the requested records expressed in minutes.|
|timeSteps|integer|The number of the requested time steps (= number of data records).|
|startStep|integer|The index number of the first selected time step since the start time.|
|hours|integer[]|The requested times expressed in the list of hours HH (for example “12,13,18,19”).|
|times|integer[]|The requested times expressed in the list of hours and minutes HHMM (for example “1200,1230,1300,1330”).|
|**Requested geographical location / area**|||
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates. |
|**Requested data** |||
|producer|string[]|An array of the data producer names.|
|originTime|time|The origin time of the weather models that should be used. This might be omitted in the query.|
|param|string[]|An array of fields whose values should be returned in the response.|
|precision|integer|The precision (= number of decimals) of the requested numeric fields.|
|level|integer[]|An array of the model levels that can be used in the query. An empty array means that all the levels can be used.|
|levelType|string|The level type that can be used in the query.|
|scaleFactor|float|The scale factor for the returned data.|
|datastep|integer|The spatial data interval for output.|
|precision|integer|This attribute specifies the precision (= number of decimals) of the response data. |
|missingText|string|The value that is returned when the value of the requested field is missing.|
|dataCRS|string|The coordinate projection used in the response.|

##### wfs_winterweather_probabilities_query_handler_factory

Query handler: Winter weather forecast data

This query handler is responsible for fetching the _forecasts for the probabilities of the different winter weather conditions_.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_winterweather_probabilities_query_handler_factory".|
|probability_params|_ProbabilityParam_|The _ProbabilityParam_ structure.|

The following table contains the attributes used inside the _HandlerParam_ structure of this query handler.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime| time|The start time of the requested time period.|
|endTime| time|The end time of the requested time period.|
|timeStep| integer|The time interval between the requested observations expressed in minutes.|
|hours| integer[]|The requested times expressed in the list of hours (for example “12,13,18,19”).|
|weekDays| integer[]|The requested times expressed in the list of weekdays.|
|**Requested geographical location / area**|||
|places|string[]|The geographical location(s) expressed by an array of location names.|
|latlons|double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids|integer[]|The geographical location(s) expressed by an array of geoids. |
|wmos|integer[]|An array of observation station WMO identifiers.|
|fmisids|integer[]|An array of observation station FMISID identifiers.|
|icaoCode|string[]|An array of ICAO identifiers. The ICAO identifier is a four-character alphanumeric code designating each airport around the world.|
|keyword|string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable|boolean|The default values listed in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates. |
|maxDistance|double|The maximum search distance of the observation stations from the given geographical  location(s).|
|**Requested data** |||
|producer|string[]|An array of the data producer names.|
|originTime|time|The origin time of the weather models that should be used. This might be omitted in the query. |
|crs|string|The coordinate projection used in the response.|
|timeZone|string|The time zone used in the response.|
|locale|string|The value of the "Locale" (for example fi_FI.utf8). |
|missingText|string|The value that is returned when the value of the requested field is missing.|

The following table contains the attributes used inside the  _ProbabilityParam_ structure.

ProbabilityParam structure

|Name  | Type | Description |
|------|------|--------------|
|param_id|string[]|An array of parameter identifiers.|
|probabilityUnit|string|The probability unit (for example "percent")|
|precipitationIntensityLight|string|A symbolic name for the light precipitation intensity.  |
|precipitationIntensityModerate|string|A symbolic name for the moderate precipitation intensity.|
|precipitationIntensityHeavy|string|A symbolic name for the heavy precipitation intensity.|
|&lt;param_id&gt;|_ProbParam_|There is one _ProbParam_ structure for the each parameter listed in the "param_id" attribute.|

The _ProbParam_ structure can contain the following attributes:

ProbParam structure

|Name  | Type | Description |
|------|------|--------------|
|precipitation_type|string|The precipitation type (for example "Rain").|
|idLight|integer|The field identifier used for fetching data for the light precipitation of this type.|
|idModerate|integer|The field identifier used for fetching data for the moderate precipitation of this type.|
|idHeavy|integer|The field identifier used for fetching data for the heavy precipitation of this type.|

##### wfs_isoline_query_handler_factory

Query handler: Forecast isoline data

This query handler is used for fetching the _forecast parameter values of a  given geographical area returned as the GML contours (isolines)_.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_isoline_query_handler_factory".|
|contour_param| _ContourParam_|The _ContourParam_ structure used for defining the contour attributes.|

The following table contains the attributes used inside the _HandlerParam_ structure of this query handler.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime|time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|timeStep|integer|The time interval between the requested records expressed in minutes.|
|timeSteps|integer|The number of the requested time steps (= number of data records).|
|startStep|integer|The index number of the first selected time step since the start time.|
|hours|integer[]|The requested times expressed in the list of hours HH (for example “12,13,18,19”).|
|times|integer[]|The requested times expressed in the list of hours and minutes HHMM (for example “1200,1230,1300,1330”).|
|**Requested geographical location / area**|||
|places|string[]|The geographical location(s) expressed by an array of location names.|
|latlons|double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids|integer[]|The geographical location(s) expressed by an array of geoids.|
|keyword|string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable|boolean|The default values listed in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|wmos| integer[]|An array of observation station WMO identifiers.|
|fmisids| integer[]|An array of observation station FMISID identifiers.|
|boundingBox| double[]|The geographical location / area expressed by the bounding box coordinates.|
|maxDistance|double|The maximum data search distance from the given geographical location(s).|
|**Requested data** |||
|producer|string[]|An array of the data producer names.|
|crs|string|The coordinate projection used in the response.|
|timeZone|string|The time zone used in the response.|

The following table contains the  attributes used inside the  _ContourParam_ structure.

ContourParam structure

|Name  | Type | Description |
|------|------|--------------|
|name|string|The name of the data field used for the contours (for example "Pressure").|
|unit|string|The unit of the contour (for example "hPa")|
|id|integer|The id of the data field used for the contours.|
|isovalues|double[]|An array of values that are used for the isolines. For example, if we want to get an isoline that follows the pressure value P then we add this value to the array. In practice, we usually want multiple isolines that follows the pressure values / steps we define.|

##### wfs_coverage_query_handler_factory

Query handler: Forecast coverage data

This query handler is used for fetching forecast parameter values of the given area returned as GML contours (isobars). This information can be used in order to draw weather forecast maps.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_coverage_query_handler_factory".|
|contour_param| ContourParam|The ContourParam structure used for defining the contour attributes|

The following table contains the attributes used inside the _HandlerParam_ structure of this query handler.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime|time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|timeStep|integer|The time interval between the requested records expressed in minutes.|
|timeSteps|integer|The number of the requested time steps (= number of data records).|
|startStep|integer|The index number of the first selected time step since the start time.|
|hours|integer[]|The requested times expressed in the list of hours HH (for example “12,13,18,19”).|
|times|integer[]|The requested times expressed in the list of hours and minutes HHMM (for example “1200,1230,1300,1330”).|
|**Requested geographical location / area**|||
|places|string[]|The geographical location(s) expressed by an array of location names.|
|latlons|double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids|integer[]|The geographical location(s) expressed by an array of geoids.|
|keyword|string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable|boolean|The default values listed in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|wmos| integer[]|An array of observation station WMO identifiers.|
|fmisids| integer[]|An array of observation station FMISID identifiers.|
|boundingBox| double[]|The geographical location / area expressed by the bounding box coordinates.|
|maxDistance|double|The maximum data search distance from the given geographical location(s).|
|**Requested data** |||
|producer|string[]|An array of the data producer names.|
|originTime|time|The origin time of the weather models that should be used. This might be omitted in the query. |
|crs|string|The coordinate projection used in the response.|
|timeZone|string|The time zone used in the response.|

The following table contains the attributes used inside the  _ContourParam_ structure.

ContourParam structure

|Name  | Type | Description |
|------|------|--------------|
|name|string|The name of the data field used for the contours (e.g. "Pressure").|
|unit|string|The unit of the contour (e.g. "hPa")|
|id|integer|The id of the data field used for the contours.|
|limits|double[]|An array of value ranges which are used in the contours. The value ranges are expressed as value pairs (for example, ranges [1..3] and [4..7] are expressed with the value array "[1,3,4,7]").|

##### wfs_winterweather_coverage_query_handler_factory

Query handler: Winter weather coverage data

This query handler is used for fetching the winter forecast probabilities of a given geographical area returned as GML contours (isobars). This information can be used in order to draw weather forecast maps.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_winterweather_coverage_query_handler_factory".|
|contour_param| _ContourParam_|The _ContourParam_ structure used for defining the contour attributes|

The following table contains the attributes used inside the _HandlerParam_ structure of this query handler.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime|time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|timeStep|integer|The time interval between the requested records expressed in minutes.|
|timeSteps|integer|The number of the requested time steps (= number of data records).|
|startStep|integer|The index number of the first selected time step since the start time.|
|hours|integer[]|The requested times expressed in the list of hours HH (for example “12,13,18,19”).|
|times|integer[]|The requested times expressed in the list of hours and minutes HHMM (for example “1200,1230,1300,1330”).|
|**Requested geographical location / area**|||
|places|string[]|The geographical location(s) expressed by an array of location names.|
|latlons|double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids|integer[]|The geographical location(s) expressed by an array of geoids.|
|keyword|string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable|boolean|The default values listed in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|wmos|integer[]|An array of observation station WMO identifiers.|
|fmisids|integer[]|An array of observation station FMISID identifiers.|
|icaoCode|string[]|An array of ICAO identifiers. The ICAO identifier is a four-character alphanumeric code designating each airport around the world.|
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates.|
|maxDistance|double|The maximum data search distance from the given geographical location(s).|
|findNearestValid| integer|A non zero value of this parameters causes look-up of the nearest point from the model.|
|**Requested data** |||
|producer|string[]|An array of the data producer names.|
|originTime|time|The origin time of the weather models that should be used. This might be omitted in the query. |
|crs|string|The coordinate projection used in the response.|
|timeZone|string|The time zone used in the response.|

The following table contains the attributes used inside the  _ContourParam_ structure

ContourParam structure

|Name  | Type | Description |
|------|------|--------------|
|name|string|The name of the data field used for the contours (for example "TopLinkIndex2").|
|id|integer|The id of the data field used for the contours.|
|limits|double[]|An array of value ranges which are used in the contours. The value ranges are expressed as value pairs (for example, ranges [1..3] and [4..7] are expressed with the value array "[1,3,4,7]").|
|limitNames|string[]|An array of value range names. This defines a name for each value range defined with the "limits" attribute.|

##### wfs_stored_geoserver_handler_factory

Query handler: Geographical data downloading

This query handler is used for fetching the _download URLs for geographical data from the GeoEngine module_. Instead of returning the actual data, the query handler returns a URL that can be used for fetching the actual data.  This makes it easier to fetch bigger amounts of data or fetch data in different formats than XML.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_stored_geoserver_handler_factory".|
|layerDbTableNameFormat|string|Specifies how to generate the PostGIS database table name from the layer name in "boost::format" format string. |
|layerMap|_LayerMapItem[]_|Specifies the mapping of the layers (and their aliases) to actual database tables. Ignored if the "layerDbTableNameFormat" attribute is specified|
|layerParamNameMap|_LayerParamNameItem[]_|Specifies the mapping between the layer names and the data field names.|
|url_template|_UrlTemplate_|The _UrlTemplate_ structure used for defining the download URL. |
|dbSelectParams|string[]|Specifies some extra database parameters which can be used for additional filtering of the queried data. Currently only the filtering by the equal string value is supported|

The following table contains the attributes used inside the _HandlerParam_ structure of this query handler.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime|time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|**Requested geographical location / area**|||
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates.|
|**Requested data** |||
|layers| strings[]|An array of layer names used for the image.|
|width| int|The width of the returned image.|
|height| int|The height of the returned image.|
|crs| string|The coordinate projection used in the response.|

The _LayerMapItem_ structure can contain the following attributes:

LayerMapItem structure

|Name  | Type | Description |
|------|------|--------------|
|layer|string|The layer name.|
|alias|string[]|An array of the alias names for the layer.|
|db_table|string|The PostGIS database table name for the layer.|

The _LayerParamNameItem_ structure can contain the following attributes:

LayerParamNameItem structure

|Name  | Type | Description |
|------|------|--------------|
|layer|string|The layer name.|
|param|string|The data field name used in the layer.|

The _UrlTemplate_ structure can contain the following attributes:

UrlTemplate structure

|Name  | Type | Description |
|------|------|--------------|
|url|string|Describes the URL to which parameters are appended. Substitutions of stored query handler named parameter values are supported in this string.|
|params|string[]|Describes the URL parameters to be added to the generated URL. |

##### wfs_get_data_set_by_id_handler_factory

Query handler: Predefined data sets

This query handler is used to fetch the _predefined data sets by using only the data set identifier_. The idea is that this data set identifier can be mapped to another stored query that will be executed.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_get_data_set_by_id_handler_factory".|
|datasetids|_DataSetDef[]_|An array of _DataSetDef_ structures. These structures are needed for mapping the data set identifiers to the stored queries.|

The following table contains the attributes used inside the _HandlerParam_ structure of this query handler.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested data** |||
|datasetid|string|The identifier of the requested data set. The _DataSetDef_ structure with this identifier is searched from the "datasetids" array. If found then the "stored_query" attribute contains the name of the stored query that will be executed in order to get the data.|

The _DataSetDef_ structure can contain the following attributes:

DataSetDef structure

|Name  | Type | Description |
|------|------|--------------|
|data_set|string|The data set identifier.|
|stored_query|string|The name of the stored query that will be executed when this data set is requested.|
|namespace|string|The namespace value used in the "GetCapabilities" response. The default value is "FI".|

##### wfs_get_feature_by_id_handler_factory

This query handler is used for _implementing the mandatory "GetFeatureById" stored query defined in the WFS 2.0 standard_.  This stored query accepts a single argument named "id" and _returns a single feature_ whose identifier is equal to the specified value of the "id" argument.

When using the SmartMet Server's WFS plugin this query is mostly useless, because most of the features only have temporary IDs that are generated on-the-fly during the response generation, and thus cannot be used as permanent identifiers for those features.

The following table contains the attributes used on the top level of the query configuration file.

Top level configuration parameters

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_get_feature_by_id_handler_factory".|

The following table contains the attributes used inside the _HandlerParam_ structure of this query handler.

HandlerParam structure

|Name  | Type | Description |
|------|------|--------------|
|**Requested data** |||
|feature_id|string|The feature identifier of the requested feature.|

## Configuring the WFS plugin

In order to use the WFS plugin we need to edit two configuration files. These files are the main configuration file of the SmartMet Server environment and the WFS plugin specific configuration file.

### SmartMet Server's main configuration file

The main configuration file is named as "smartmet.conf". The main purpose of this configuration file is to define which plugins and engines need to be loaded when the server is started. In addition, it defines which configuration files these plugins and engines are using.

So, in order to use the WFS plugin we  need to do the following steps:

1. Check that there is the "wfs" entry listed in the "plugins" attribute. If not, add it.
<pre><code>
plugins = ["wfs"]
</code> </pre>

2.  Check that the "engines" attribute contains all the required engines (QEngine, GeoEngine, ObsEngine, GIS,Contour"). Notice that the "geoengine" entry must be before the "obsengine" entry because of some linking reasons such as  ObsEngine uses GeoEngine's functions.
<pre><code>
engines = ["qengine","geoengine","obsengine","gis","contour"]
</code> </pre>

3. Check that there is a dedicated configuration entry for the WFS plugin. In this entry we can disable or enable the usage of the WFS plugin. In addition, we can define the name and path of the configuration file for the WFS plugin.
<pre><code>
wfs
      {
        disabled = false;
        configfile = "/etc/smartmet/plugins/wfs.conf"
    }
</code> </pre>

### WFS plugin's configuration file

As described in the previous section, the filename and the location of the WFS configuration file was defined in the main configuration file.

A typical WFS configuration file looks like this:

<pre><code>
    url = "/wfs";
    languages = [ "eng", "fin" ];
    debugLevel = 0;
    storedQueryRestrictions = true;
    storedQueryConfigDirs = ["/etc/smartmet/plugins/wfs/opendata_stored_queries","/etc/smartmet/plugins/wfs/commercial_stored_queries"];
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
        } );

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
        });
</code> </pre>

The table below describes the configuration attributes that can be  used in the configuration file.

Plugin's configuration file

|Attribute | Type | Description |
|------|------|--------------|
|url|string|The URL (or actually the URL path) of the plugin (for example "/wfs").|
|languages|string[]|An array of the supported languages ("eng", "fin", "swe", etc.). The first language in the array is used as the default language. At least 1 language must be specified.|
|storedQueryConfigDirs|string[]|An array of directories where the stored query configuration files are searched. All "*.conf" files in these directories are read and interpreted as a stored query configuration. If these configuration files contains errors (parsing fails, mandatory parameters are missing, etc.) then the SmartMet server does not start.|
|storedQueryTemplateDir|string|The directory where the <a href="http://ctpp.havoc.ru/en/">CTPP</a> templates are searched. This directory is used for looking up the CTPP template files when the relative path of the template files is specified.|
|storedQueryRestrictions|boolean|This attribute defines whether the stored query restrictions (e.g. check time interval, max stations in result) should be used. The default is true.|
|[featuresDir](#featuresDir)|string|The directory of the features description files.|
|crsDefinitionDir|string|The directory of the CRS files.|
|xmlGrammarPoolDump|string|The directory for the Xerces-C grammar pool dump file. This file can be generated by the helper program included with the WFS plugin. The WFS plugin loads the XML grammar pool in order to validate incoming requests and also outgoing responses (if enabled).|
|serializedXmlSchemas|string|The file containing serialized XML schemas. The schemas read from this file are used when looking up XML shemas according to its location URI. Usually schema data should already be in the grammar pool (see xmlGrammarPoolDump). In RHEL6 (Xerces-C 3.0.0) the grammar pool seems to be sufficient. It looks however that it is not sufficient in case of newer Xerces-C versions (like 3.1.1 in Ubuntu)|
|getFeatureById|string|Specifies the stored query ID for the mandatory stored query "GetFeatureById". The default value is "urn:ogc:def:query:OGC-WFS::GetFeatureById".|
|validateXmlOutput|boolean|Specifies whether to perform validation of generated XML responses. The default is false (do not validate). It is recommended to use this option for testing only to ensure that correct XML responses are generated. Note that XML format WFS requests are validated always and their validation cannot be turned off|
|getCapabilitiesTemplate|string|Specifies the CTPP template for the "GetCapabilities" WFS request.|
|listStoredQueriesTemplate|string|Specifies the CTPP  template for the "ListStoredQueries" WFS request.|
|describeStoredQueriesTemplate|string|Specifies the CTPP  template for the "DescribeStoredQueries" WFS request.|
|featureTypeTemplate|string|Specifies the CTPP  template for the "DescribeFeatureType"  WFS request.|
|exceptionTemplate|string|Specifies the CTPP template for the error response.|
|cttpDumpTemplate|string|Specifies the CTPP  template for the CTPP dump.|
|enableDemoQueries|boolean|Enable stored queries which have configuration parameter demo equal to true. The default value is false: ignore demo queries. Some of possible uses of demo queries are: creating some queries for testing purpose and dumping the entire contents of template preprocessor hash.|
|enableTestQueries|boolean|Enable stored queries which have configuration parameter test equal to true. The default value is false: ignore test queries|
|enableConfigurationPolling|boolean|Enable stored query configuration file polling. If enabled, changes made to a stored query configuration file is taken into production on runtime. The default value is false.|
|geoserverConnString|string|String which describes database connection to Geoserver. Format is the following: "dbname=open_data_gis user=open_data_gis_user password=THE_PASSWORD host=THE_HOST" (note: actual user password and database host name for use)|
|cacheSize|integer|The number of query responses to keep in memory for faster response. The default value is 100.|
|defaultExpiresSeconds|integer|Specifies default expires seconds for the Expires header field of a requests response. This value is override by a value defined in a request configuration e.g. stored query configuration. The value is supposed to use if no other value is available. Some requests use this as a default value, so the value should be select wisely.  Default value is 60 seconds.|
|cacheTimeConstant|integer|The query response cache time constant as seconds. The default value is 60.|
|[CRS](#CRS)|_CRS[]_|An array of supported Coordinate Reference Systems (eg. coordinate projections). The array should have at least one element. The first element is treated as the initial projection.|

The table below describes the configuration attributes for the _CRS_ structure used in the plugin configuration file.

#### CRS

|Attribute | Type | Description |
|------|------|--------------|
|name|string|The name of projection (case insensitive, must be unique)|
|epsg|integer|The EPSG code of projection. For example, "4326" for WGS84 latitude and longitude (2D coordinates)|
|regex|string|PERL style REGEX for matching projection specification. For example the default value if epsg=4326 is (?:urn:ogc:def:crs:|)EPSG::4326. In this way both urn:ogc:def:crs:EPSG::4326 required for WFS and shorter EPSG::4326 match. It is mandatory to provide this parameter if epsg is not specified and projection is defined using proj.4 definition.|
|proj4|string|Specifies Proj.4 specification if coordinate projection|
|swapCoord|boolean|Specifies whether to swap 2 first coordinates. Default value is false. Intended mostly for being able to specify which one of latitude and longitude must be given first|
|showHeight|boolean|Specifies whether to provide sits height in the results for this projection. The default value is false.|
|projUri|string|Provides URL of description of projection. For example the default value for EPSG::4326is *http://www.opengis.net/def/crs/EPSG/0/4326*.|
|projEpochUri|string|Provides URL of description of projection combined with epoch in UNIX time format|

#### featuresDir

Feature description files directory

According to the WFS 2.0 standard, the WFS interface must support the _GetCapabilities_ request. The response for this request tells what kind of capabilities the current WFS interface implementation has. In this case the WFS plugin is the implementation and it should send the response to the caller.

The WFS plugin features are described in the feature descriptions files. The directory of these files  is defined with the __featuresDir__ attribute in the plugin's configuration file.

A typical feature description file looks like this:

<pre><code>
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

</code></pre>

The feature description file can contain the following attributes:

<b>Feature description file</b>

|Attribute | Type | use |Description |
|----------|------|-----|-------------|
|name|string|mandatory|The internal name of the feature. This name is usually referred from the "returnTypeNames" attribute used in stored query configuration files.|
|xmlType|string|mandatory|The XML type (top element name) of the returned element. The type is expressed without the namespace or the namespace prefix.|
|xmlNamespace|string|mandatory|The XML namespace of the returned element type. |
|xmlNamespaceLoc|string|optional|The XML namespace location. |
|title|string with translations|mandatory|The title of the feature.|
|abstract|string with translations|mandatory|A detailed description of the feature|
|defaultCRS|string|mandatory|The default coordinate projection. |
|otherCRS|string[]|optional|An array of available coordinate projections.|
|boundingBox|double[4]|optional|The default coordinate bounding box.|
