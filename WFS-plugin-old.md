<h2>WFS Plugin </h2>

The WFS plugin offers a convenient way to fetch the meteorological, climatological and geographical data  over the Web using the HTTP protocol. The WFS plugin fetches this data from the Smartmet Server engines such as  QEngine, ObsEngine, GeoEngine, etc. The data is delivered in the XML format. 

The WFS plugin meets the requirements of the <a href="http://inspire.ec.europa.eu/"> INSPIRE (Infrastructure for spatial information in the European Community)</a> compliant interfaces. The following links give the details of the INSPIRE workprogramme, the technical guidance and data specification of INSPIRE. <a href="http://inspire.ec.europa.eu/index.cfm/pageid/2/list/5">INSPIRE Workprogramme: Data Specifications</a>, <a href="http://inspire.ec.europa.eu/documents/Network_Services/Technical_Guidance_Download_Services_v3.1.pdf"> Technical Guidance for the implementation of INSPIRE Download Services</a> and <a href="http://inspire.ec.europa.eu/documents/Data_Specifications/INSPIRE_DataSpecification_AC-MF_v3.0.pdf"> Data Specification on Atmospheric Conditions and Meteorological Geographical Features–Technical Guidelines</a>

The WFS plugin implements the  <a href="http://docs.geoserver.org/latest/en/user/services/wfs/reference.html">Web Feature Service (WFS)</a>  interface specified by <a href="http://www.opengeospatial.org">Open Geospatial Consortium, Inc. </a>. This interface is described in detail in the  <a href="http://www.opengeospatial.org/standards/wfs">Web Feature Service interface</a>.  In this document we describe the basic usage and the configuration of the WFS service.

<h3> WFS Requests </h3>
The WFS interface standard defines the various kinds of requests the WFS plugin supports. The requests can be sent to the WFS interface in different ways.  

The simplest way to send a WFS request is to use an HTTP GET message so that all necessary parameters can be given in the URL. In the WFS standard this type of request is called as a KVP request (keyword-value pair).

Another way to send a request is to use an HTTP POST message so that the actual WFS request is delivered in XML format in the content part of the HTTP message. In this document we use only KVP requests.
The WFS interface can support the following requests: 
* GetCapabilities (discovery operation)
* ListStoredQueries (stored query operation)
* DescribeStoredQueries (stored query operation)
* DescribeFeatureType (discovery operation)
* GetPropertyValue (query operation)
* GetFeature (query operation)
* yGetFeatureWithLock (query & locking operation)
* LockFeature (locking operation)
* Transaction (transaction operation)
* CreateStoredQuery (stored query operation)
* DropStoredQuery (stored query operation)

FMI implementation of WFS plugin  does not support all these requests.  Using the GetCapabilities request we can find out the requests that are supported by the current WFS implementation.
<pre><code>http://data.fmi.fi/wfs?request=GetCapabilities </code></pre>
The GetCapabilities request returns a lot of information about the capabilities of the current WFS implementation. The WFS interface standard document provides  more information about the  response to this request.

<h3>Usage</h3>
In this section we explain the basic steps needed to use the WFS interface.
FMI WFS is specially designed for the stored queries so that  large data sets can be treated effectively.

The basic steps needed to use the WFS interface are 1) find out the available stored queries 2) find out the parameters the stored query supports and 3) request the query data. We will elaborate these steps below.

<h4> Step 1: Find out the available stored queries :</h4>
Using the "ListStoredQueries" request, we can  find out the available stored queries in the current WFS interface. <pre><code> http://data.fmi.fi/wfs?request=ListStoredQueries </code></pre>

The response contains a list of available queries and links to the XML schemas related to these queries:
<pre> 
<?xml version="1.0" encoding="UTF-8"?>
&lt;ListStoredQueriesResponse xmlns="http://www.opengis.net/wfs/2.0"
&nbsp;&nbsp;xmlns:inspire_common="http://inspire.ec.europa.eu/schemas/common/1.0"
&nbsp;&nbsp;xmlns:ef="http://inspire.ec.europa.eu/schemas/ef/3.0"
&nbsp;&nbsp;xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
&nbsp;&nbsp;xsi:schemaLocation="http://www.opengis.net/wfs/2.0 http://schemas.opengis.net/wfs/2.0/wfs.xsd
&nbsp;&nbsp;http://inspire.ec.europa.eu/schemas/common/1.0 http://inspire.ec.europa.eu/schemas/common/1.0/common.xsd
&nbsp;&nbsp;http://inspire.ec.europa.eu/schemas/ef/3.0 http://inspire.ec.europa.eu/schemas/ef/3.0/EnvironmentalMonitoringFacilities.xsd"&gt;
<br>
&nbsp;&nbsp;&lt;StoredQuery id="fmi::forecast::ecmwf::surface::coverage::temperature"&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Weather parameter coverage as GML-contours&lt;/Title&gt;  

&nbsp;&nbsp;&nbsp;&nbsp;&lt;ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  							
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 								
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:GridSeriesObservation

&nbsp;&nbsp;&nbsp;&nbsp;&lt;/ReturnFeatureType&gt;

&nbsp;&nbsp;&lt;/StoredQuery&gt;
<br>

&nbsp;&nbsp;&lt;StoredQuery id="fmi::forecast::ecmwf::surface::coverage::wind"&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Weather parameter coverage as GML-contours&lt;/Title&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  						
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 							
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd"&gt;wfstype:GridSeriesObservation

&nbsp;&nbsp;&nbsp;&nbsp;&lt;/ReturnFeatureType&gt;

&nbsp;&nbsp;&lt;/StoredQuery&gt;
<br>

&nbsp;&nbsp;&lt;StoredQuery id="fmi::forecast::ecmwf::surface::isoline::pressure">

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Pressure isolines as GML-contours&lt;/Title&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  							
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 								
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd"&gt;wfstype:GridSeriesObservation&nbsp;&nbsp;&nbsp;&nbsp;&lt;/ReturnFeatureType&lt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;/StoredQuery&gt;

<br>

&nbsp;&nbsp;&lt;StoredQuery id="fmi::forecast::ecmwf::surface::point::multipointcoverage"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;ECMWF Point Weather Forecast&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  							
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 								
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd"&gt;wfstype:GridSeriesObservation

&nbsp;&nbsp;&nbsp;&nbsp;&lt;/ReturnFeatureType&gt;

&nbsp;&nbsp;&lt;/StoredQuery&gt;
<br>

&nbsp;&nbsp;&lt;StoredQuery id="fmi::forecast::ecmwf::surface::point::timevaluepair"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;ECMWF Point Weather Forecast&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  							
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:PointTimeSeriesObservation

&nbsp;&nbsp;&nbsp;&nbsp;&lt;/ReturnFeatureType&gt;

&nbsp;&nbsp;&lt;/StoredQuery&gt;

&lt;/ListStoredQueriesResponse&gt;
</pre>

<h4>Step 2: Find out the parameters the stored query supports</h4>
Now we know which stored queries are available. In order to invoke  these queries we need to find out the parameters we can use for requesting the data. Using the request DescribeStoredQueries, the details of the stored query can be obtained. The example below shows how to find out more information about a specific stored query, for example, fmi::forecast::ecmwf::surface::coverage::temperature.
<pre><code>
	http://data.fmi.fi/wfs?request=DescribeStoredQueriesstoredquery_id=fmi::forecast::ecmwf::surface::coverage::temperature </code></pre>

The response given below contains a list of parameters that can be used with the above  query.
<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;

&lt;DescribeStoredQueriesResponse xmlns="http://www.opengis.net/wfs/2.0"

&nbsp;&nbsp;...
		
&nbsp;&nbsp;http://www.opengis.net/gml/3.2 http://schemas.opengis.net/gml/3.2.1/gml.xsd"&gt;

<br>
&nbsp;&nbsp;&lt;StoredQueryDescription id="fmi::forecast::ecmwf::surface::coverage::temperature"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Weather parameter coverage as GML-contours&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;Abstract&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Weather parameter forecast for an area returned in GML-contours. Contours are polygons. Area can be specified as bbox parameter.
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Abstract&gt; 
        		
&nbsp;&nbsp;&nbsp;&nbsp;&lt;Parameter name="starttime" type="dateTime"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Begin of the time interval&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Abstract&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Parameter begin specifies the beginning of the time interval in ISO-format (e.g. 2012-02-27T00:00:00Z).
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Abstract&gt; 
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Parameter&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Parameter name="origintime" type="dateTime"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Analysis time&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Abstract&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Analysis time specifies the time of analysis in ISO-format (e.g. 2012-02-27T00:00:00Z).
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Abstract&gt; 
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Parameter&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Parameter name="endtime" type="dateTime"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;End of time interval&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Abstract&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;End of time interval in ISO-format (e.g. 2012-02-27T00:00:00Z).
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Abstract&gt; 
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Parameter&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Parameter name="timestep" type="int"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;The time step of data in minutes&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Abstract&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The time step of data in minutes. Notice that timestep is calculated from start of the ongoing hour or day.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Abstract&gt; 
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Parameter&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Parameter name="timesteps" type="int"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Number of timesteps&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Abstract&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The number of timesteps in the result set.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Abstract&gt; 
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Parameter&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Parameter name="crs" type="xsi:string"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Coordinate projection to use in results&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Abstract&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The coordinate projection to use in results. (e.g. EPSG::3067).
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Abstract&gt; 
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Parameter&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Parameter name="bbox" type="xsi:string"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Bounding box of area for which to return data.&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Abstract&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bounding box of area for which to return data (lon,lat,lon,lat). (e.g., 21,61,22,62).
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Abstract&gt; 
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Parameter&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;Parameter name="timezone" type="xsi:string"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Title&gt;Time zone&lt;/Title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Abstract&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Time zone of the time instant of the data point in the form Area/Location (e.g. America/Costa_Rica). Default value is UTC. 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Abstract&gt; 
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Parameter&gt;

&nbsp;&nbsp;&nbsp;&nbsp;&lt;QueryExpressionText xmlns:wfs_001="http://inspire.ec.europa.eu/schemas/omso/3.0"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;returnFeatureTypes="wfs_001:GridSeriesObservation"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;language="urn:ogc:def:queryLanguage:OGC-WFS::WFS_QueryExpression"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isPrivate="true"/&gt;
  		
&nbsp;&nbsp;&lt;/StoredQueryDescription&gt;
&lt;/DescribeStoredQueriesResponse&gt;
</pre>

<h4>Step 3: Request the query data </h4>
At this point we should know which stored queries are available and which parameters they support. Now we can fetch the actual query data by using the "GetFeature" request:
<pre><code>
http://data.fmi.fi/wfs?request=GetFeature&storedquery_id=fmi::forecast::ecmwf::surface::coverage::temperature	&bbox=21,66,22,6&starttime=2016-05-09T09:00:00Z&endtime=2016-05-09T09:00:00Z
</code></pre>
A typical response could be like the following:
<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;wfs:FeatureCollection timeStamp="2016-05-12T06:50:57Z" numberMatched="2" numberReturned="2" xmlns:wfs="http://www.opengis.net/wfs/2.0" ... &gt;
&nbsp;&nbsp;&lt;!--One member per time and parameter type--&gt;
&nbsp;&nbsp;&lt;wfs:member&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;omso:GridSeriesObservation gml:id="wfs-member-1"&gt;				
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:phenomenonTime&gt;&lt;gml:TimeInstant gml:id="phenomenon-time-wfs-member-1"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:timePosition&gt;2016-05-09T09:00:00Z&lt;/gml:timePosition&gt; &lt;!--Data time stamp--&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:TimeInstant&gt;&lt;om:phenomenonTime&gt; 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:resultTime&gt;&lt;!--Model analysis time--&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:TimeInstant gml:id="result-time-wfs-member-1"&gt;&lt;gml:timePosition&gt;2016-05-12T06:50:57Z&lt;/gml:timePosition&gt;&lt;/gml:TimeInstant&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/om:resultTime&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:procedure xlink:href="http://xml.fmi.fi/inspire/process/hirlam_painepinta"/&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:parameter&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:NamedValue&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:name xlink:href="http://inspire.ec.europa.eu/codeList/ProcessParameterValue/value/numericalModel/analysisTime"/&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:value&gt;&ltgml:TimeInstant gml:id="analysis-time-wfs-member-1"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:timePosition&gt;2016-05-11T12:00:00Z&lt;/gml:timePosition&gt;&lt;/gml:exterior&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:PolygonPatch&gt;&lt;/gml:patches&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:Surface&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:surfaceMember&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/fmicov:phenomenonArea&gt;				
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/om:result&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/omso:GridSeriesObservation&gt;
&nbsp;&nbsp;&lt;/wfs:member&gt;
</wfs:FeatureCollection>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:TimeInstant></om:value&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/om:NamedValue&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/om:parameter&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:observedProperty xlink:href="http://127.0.0.1:8080/meta?observableProperty=forecast&amp;param=temperature"/&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:featureOfInterest&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;sams:SF_SpatialSamplingFeature gml:id="spatial-sampling-feature-wfs-member-1"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;sam:sampledFeature/&gt;&lt;!--Sampling feature is actually a requested bbox--&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;sams:shape&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:Polygon gml:id="spatial-sampling-feature-requested-bounding-box-wfs-member-1"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:exterior&gt;&lt;gml:LinearRing&gt;&lt;gml:coordinates&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61.000000,21.000000 62.000000,21.000000 62.000000,22.000000 61.000000,22.000000 61.000000,21.000000
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:coordinates&gt;&lt;/gml:LinearRing&gt;&lt;/gml:exterior&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:Polygon&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/sams:shape&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/sams:SF_SpatialSamplingFeature&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/om:featureOfInterest&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:result&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;fmicov:phenomenonArea dateTime="2016-05-09T09:00:00Z" parameter="Temperature" unit="C" low="1" high="9" srsDimension="2"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;gml:id="fmicov-phenomenon-area-wfs-member-1-Temperature" srsName="http://www.opengis.net/def/crs/EPSG/0/4326"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:surfaceMember&gt;	
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:Surface gml:id="fmicov-phenomenon-area-Temperature-wfs-member-1-surface-member-1"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:patches&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:PolygonPatch&lt; &gt;!--exterior ring--&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:exterior&lt;&gt;gml:LinearRing&lt;&gt;gml:coordinates&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61.000000 21.000000,62.000000 21.000000,62.000000 21.224317,62.000000 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21.224317,61.982857 21.238757,61.968421 21.255904,61.927957 21.283869,61.900000 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21.332396,61.885965 21.341893,61.866667 21.355932,61.818391 21.374328,61.800000 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21.413091,61.565714 21.421665,61.500000 21.455960,61.479775 21.376163,61.467857 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21.355932,61.439175 21.316746,61.400000 21.298340,61.363158 21.292757,61.325000 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21.191181,61.146154 21.155877,61.129268 21.126600,61.100000 21.109710,61.000000 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21.110864,61.000000 21.000000
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:coordinates&lt;&gt;/gml:LinearRing&lt;&gt;/gml:exterior&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:PolygonPatch&lt;&gt;/gml:patches&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:Surface&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:surfaceMember&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/fmicov:phenomenonArea&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/om:result&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/omso:GridSeriesObservation&gt;
&nbsp;&nbsp;&lt;/wfs:member&gt;
&lt;/wfs:FeatureCollection&gt;
</pre>

<h3>Stored queries </h3>
<h4> Configuration file </h4>
Each stored query has its own configuration file that contains all the necessary information needed to call and execute the stored query. So, in order to  implement a new stored query, the first thing to do is to create a configuration file for the query.

A typical stored query configuration file looks like this:
<pre><code>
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
</code></pre>
The table below contains a list of  common attributes that can be used on the top level in the stored query configuration file. Notice that also different query handlers can define their own top level attributes.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>Top level configuration attributes</b>

|*Name*|*Type*|*Description*|
|------ |-----|--------------|
|disabled |boolean|This attribute can be used for enabling or disabling the current stored query configuration. The default value is "false".|
|hidden| boolean| This attribute defines weather the stored query is shown in the responses of the "ListStoredQueries" and "DescribeStoredQueries" requests. The default value is "false".|
|demo|boolean|This attribute can be used for specifying that the query is used for demo purposes. The default value is "false".|
|test|boolean|This attribute can be used for specifying that the query is used for testing purposes. The default value is "false".|
|debugLevel|integer|This attribute specifies how much debug information is printed into the output. A bigger value means more. The default value is "0".|
|id|string|The unique identifier (id) of the stored query.|
|constructor_name|string|The symbolic name of the object factory that is used for creating the query handler object.|
|title|string with translations| The title of the stored query. The title can be expressed in several languages.|
|abstract|string with translations|A more detailed description of the stored query. The description can be written in several languages|
|template |string |A CTPP  template used by the stored query handler. |
|defaultLanguage|string| |
|expiresSeconds |integer| |
|parameters|_Param[]_|name|
|named_params|_NamedParam[]_|title|
|handler_params|_HandlerParam_|abstract|
|returnTypeNames|string[]|xmlType|
| | | type |
| | |minOccurs|
| | |maxOccurs|
| | |lowerLimit|
| | |upperLimit|
| | |conflictsWith|
| | |abstract|
| | |xmlType|
| | |type|
| | |minOccurs|
| | |maxOccurs |
| | |lowerLimit|
| | |upperLimit|
| | |conflictsWith|
The table below provides the param structure.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>Parameter Structure</b>
<table>
<tr>
<th> Name </th>
<th> Type </th>
<th colspan="2"> Description </th> 
</tr>
<tr><td>name</td><td> string</td> <td colspan="2"> The name of the parameter. The name comparison is case insensitive.</td> </tr>
<tr><td>title</td> <td>string with translations </td> <td colspan="2"> The title of the parameter.</td> </tr>
<tr><td>abstract</td> <td> string with translations</td> <td colspan="2"> </td> </tr>
<tr><td></td> <td> </td> <td colspan="2"> A more detailed description of the parameter.</td> </tr>
<tr><td rowspan="15">xmlType</td><td rowspan="15"> string</td><td colspan="2">The XML type of the parameter used when the request is in the XML format. The "xmlType" attribute can have one of the following values. </td> </tr>
<tr><td>*Value*</td><td>*Description*</td></tr> 
<tr><td>xsi:byte</td><td>-128 .. 127</td></tr> 
<tr><td>xsi:short</td><td>-32768 ..32767</td></tr> 

</table>

